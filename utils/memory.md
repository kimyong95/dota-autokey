# Updating the memory offsets after a Dota update

`utils/memory.py` reads Dota's memory at offsets worked out from `client.dll` on disk. They are saved to
`data/memory-offsets.json` and recomputed by themselves whenever `client.dll` changes (its link timestamp), so
most Dota updates need nothing. This is what to do when the recompute fails, and how the `hovered-entity`
offset was found again for build 7037 (2026-12-16).

## When you need this

`MemoryReader()` (or `Offsets.update()`) raises one of:

- `<name>: pattern points at 0 places, not 1; Dota changed that code` — a **PATTERN** no longer matches
  (0 places), or matches code for more than one variable (2+ places). Fix the pattern: see below.
- `<name>: not in client.dll's schema tables; Valve renamed or removed it` — a **SCHEMA** name is gone. Find
  its new name: search `client.dll` for a part of it, e.g. `image.find(b"m_vecAbs")`.

Neither raises for a **CONSTANT** (see the last section): a wrong one only reads the wrong place.

To see which offset fails, from the repo root:

```powershell
uv run python -c "from utils.memory import Offsets; Offsets.update()"
```

It stops at the first failing one; run it again after each fix until it prints nothing.

## How a pattern works

Each entry of `Offsets.PATTERN` is a short run of machine code that uses the variable, as bytes, with `None`
where any byte may be. The **first four `None` are the variable's address**, written in the code as a rel32:
a distance from the end of those four bytes. `find_pattern` finds every match in the code sections and
computes `end of the four bytes + rel32` for each. It must come out as exactly one address (several matches
are fine if they all point at it).

So a pattern breaks when the compiler emits that code differently after an update: another register,
another instruction order, or inlining.

Two rules when writing one:

- No `None` before the address: `find_pattern` takes the first `None` as the start of the address.
- Keep the opcodes; make the bytes that only name registers (the REX prefix `4x` and the ModRM byte) `None`.
  That way it survives the next register change.

## Worked example: `hovered-entity`, build 7037

The hovered entity is a field of Dota's input object, a static `CDOTAInput` in `client.dll`'s data. Build
7037 compiled the code around it with another register, so the old pattern matched 0 places.

### 1. Find the object and every code that addresses the field

The script below finds the object from its class name, with no Dota running:

1. **RTTI.** MSVC keeps the class name `.?AVCDOTAInput@@` in a type descriptor (the name is at +0x10).
   A complete object locator (COL) points at that type descriptor; the class's vtable comes right after a
   pointer to the COL.
2. **The static object.** The static initializer loads the vtable and stores it into the object
   (`lea rax, [vtable]` … `mov [object], rax`). That store gives the object's address.
3. **The constructor.** The other code that loads the vtable is the constructor. It sets the handle fields to
   -1 (no entity), which confirms the field is still where it was: `+0x450` is among them.
4. **The field's users.** Every place in the code whose rel32 points at `object + 0x450`, with the bytes around
   it.

Save it as, for example, `claude_workspace/find_field_refs.py`, set `CLASS` and `FIELD`, and run it from the
repo root (about 3 seconds):

```powershell
$env:PYTHONPATH = "."; uv run python claude_workspace/find_field_refs.py
```

```python
"""Where a field of a static C++ object in client.dll is used: finds the object from its class name (RTTI), then
prints every piece of code that addresses the field directly, with the bytes around it. Run from the repo root."""
import re
import struct

import numpy as np

from utils.memory import Offsets

CLASS = "CDOTAInput"        # the object's class, as in its RTTI name .?AV<CLASS>@@
FIELD = 0x450               # the field's offset in the object

image, base, code = Offsets.load_image(Offsets.installed_dll())


def rip_refs(target):
    """Code positions p whose 4 bytes, read as a rel32, point at target (p + 4 + rel32). Some are not instructions."""
    found = []
    for start, end in code:
        data = np.frombuffer(bytes(image[start:end + 4]), np.uint8)
        for k in range(4):                  # every alignment
            n = (len(data) - k) // 4
            pos = start + k + 4 * np.arange(n, dtype=np.int64)
            found += pos[pos + 4 + data[k:k + 4 * n].view("<i4") == target].tolist()
    return sorted(found)


# 1. RTTI: the type descriptor has the class name at +0x10; the complete object locator (COL) has signature 1 at
#    +0x00, the object offset at +0x04 (0: the main vtable), the type descriptor at +0x0C and itself at +0x14,
#    all as module offsets; the vtable is right after a pointer to the COL.
td = image.find(b".?AV" + CLASS.encode() + b"@@\0") - 0x10
cols = [m.start() - 0x0C for m in re.finditer(re.escape(struct.pack("<I", td)), image)
        if struct.unpack_from("<III", image, m.start() - 0x0C)[:2] == (1, 0)
        and struct.unpack_from("<I", image, m.start() + 8)[0] == m.start() - 0x0C]
vtables = [m.start() + 8 for col in cols for m in re.finditer(re.escape(struct.pack("<Q", base + col)), image)]

# 2. Code that loads the vtable: the static initializer stores it into the object (lea reg, [vtable] ... then
#    mov [object], reg: same REX and ModRM bytes, opcode 89); the constructor sets fields, many to -1 (no entity).
objects = set()
for vtable in vtables:
    print(f"{CLASS} vtable: client+{vtable:#x}")
    for p in rip_refs(vtable):
        rex, opcode, modrm = image[p - 3:p]
        if opcode != 0x8D:
            continue
        at = bytes(image[p + 4:p + 36]).find(bytes((rex, 0x89, modrm)))
        if at >= 0:
            q = p + 4 + at + 3
            objects.add(obj := q + 4 + struct.unpack_from("<i", image, q)[0])
            print(f"  code {p - 3:#x} stores it into the static object: client+{obj:#x}")
        near = bytes(image[p - 0x100:p + 0x200])
        minus_one = sorted({struct.unpack_from("<i", near, m.start() + 2)[0]
                            for m in re.finditer(rb"\xC7[\x80-\x83\x85-\x87].{4}\xFF\xFF\xFF\xFF", near, re.S)})
        if minus_one:
            print(f"  code {p - 3:#x} (constructor?) sets these fields to -1: {', '.join(map(hex, minus_one))}")

# 3. Code that addresses the field directly: rel32 = field - (end of the 4 bytes)
for obj in objects:
    print(f"code that addresses client+{obj + FIELD:#x} (+{FIELD:#x} in the object):")
    for p in rip_refs(obj + FIELD):
        print(f"  {p:#x}: {image[p - 12:p].hex(' ')} [rel32] {image[p + 4:p + 16].hex(' ')}")
```

Its output for build 7037:

```
CDOTAInput vtable: client+0x53a2418
  code 0x21078af (constructor?) sets these fields to -1: 0x3c0, 0x3d8, 0x450, 0x458
  code 0x419b084 stores it into the static object: client+0x6f071c8
code that addresses client+0x6f07618 (+0x450 in the object):
  0x21522e2: c8 01 00 00 41 5d 5f 5e 5d c3 8b 3d [rel32] 33 d2 48 8b cb e8 10 79 e9 ff 4c 8b
```

If no static object shows up, the initializer may be shaped differently; look for its getter instead,
`lea rax, [object]; ret` (`48 8D 05 rel32 C3`), with `rip_refs` on candidate addresses.

### 2. Read the bytes and write the pattern

Around the one reference:

| Bytes | Instruction | Note |
|---|---|---|
| `8B 3D` rel32 | `mov edi, [hovered entity]` | ModRM `3D`: register edi, RIP-relative address |
| `33 D2` | `xor edx, edx` | |
| `48 8B CB` | `mov rcx, rbx` | was `49 8B CD`, `mov rcx, r13`, until build 7037: the reason it broke |
| `E8` rel32 | `call …` | |

So the pattern keeps the opcodes and leaves the register bytes open:

```python
"hovered-entity": (0x8B, 0x3D, None, None, None, None, 0x33, 0xD2, None, 0x8B, None, 0xE8),
```

### 3. Check it

Put the new pattern in `Offsets.PATTERN` in `utils/memory.py`, then:

```powershell
uv run python -c "from utils.memory import Offsets; Offsets.update()"
```

No error means it matched exactly one address; `data/memory-offsets.json` now has it. With Dota running and in
a game, check the live values:

```powershell
uv run python -c "from utils.memory import MemoryReader; m = MemoryReader(); print(m.offsets.build, hex(m.read('hovered-entity')), m.get_hero_position(), m.get_hover_enemy_hero())"
```

`hovered-entity` reads `0xffffffff` with nothing under the cursor and another value over a unit;
`get_hover_enemy_hero()` gives an address while the cursor is on an enemy hero.

### Known values

| Build | `hovered-entity` | `CDOTAInput` | Register in `mov rcx, …` |
|---|---|---|---|
| 6951 | client+0x6253158 | client+0x6252d08 | r13 |
| 6998 | client+0x642ab38 | | r13 |
| 7037 | client+0x6f07618 | client+0x6f071c8 | rbx |

## The other offsets

The same idea works for the other patterns: find the variable, list the code that addresses it with
`rip_refs`, write a pattern from the bytes around one reference.

- **`view-render`** (PATTERN): a global pointer to the static `CDOTAViewRender` object, from the code that
  calls its view setup: `mov rcx, [view render]; mov edx, -1; mov rax, [rcx]; call [rax + 0x30]`. The class
  is in RTTI too, so step 1's script finds the object with `CLASS = "CDOTAViewRender"` (build 7037:
  client+0x7077640, and its getter `lea rax, [object]; ret`). No code stores that address straight into the
  pointer, so check a candidate pointer live: `MemoryReader().read("view-render")` minus `client` must be the
  object's offset (it is, in 7037).
- **`entity-system`** (PATTERN): from dota2-dumper by Anroshka (see the top of `utils/memory.py`); compare
  with its current pattern if it breaks.
- **`local-controller`** (PATTERN): found by scanning Dota's memory, while playing, for pointers to your own
  player controller entity; the pattern is its getter. The pattern has the offset of `m_hPawn` written in it
  (`A4 06 00 00` = 0x6A4), so if that field moves in the schema, change those bytes too.
- **SCHEMA** offsets: read by themselves from Valve's schema tables in `client.dll`; nothing to do unless a
  name is gone.
- **`render-view-matrix`** (CONSTANT, 0x298 in the view render): no code addresses it directly, so there is no
  pattern. It was found by scanning Dota's live memory for a 4 x 4 matrix whose fourth row starts
  (0, 0.5, -0.866) (the camera's 60° pitch), and confirmed by projecting the cursor's world point onto the
  real cursor. If casts aim at the wrong screen spot after an update, suspect this one.
- **`entry-handle`** and the other CONSTANTS: fixed parts of Source 2's entity list, seen live; they have not
  changed so far.
