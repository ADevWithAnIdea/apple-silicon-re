<!-- SPDX-License-Identifier: GPL-2.0-or-later -->
# Tainted-side response: native mesh and RT on M5 (G17G), functional specification

Date: 2026-11-30 (revision 2: all items, open points closed at encoding level where possible). Answers `TAINTED-HANDOFF-mesh-rt.md` (2026-11-29). Written by the tainted side.

**What this is.** A functional specification: instruction encodings as bit-field tables, field
meanings, record layouts, register meanings and protocols. It contains no code, byte sequences or
disassembly listings. Mesa encoders and kernel changes are to be written from it.

**Evidence used.** Only these:
- compiled GPU programs in the handoff archives;
- the handoff's GPU helper metallibs, which turned out to be LLVM bitcode, not machine code;
- the G17G macOS 27.3 HV captures (`k1-*` mesh, `r1-*` RT);
- the clean side's notes, dumps and WIP trees;
- our own MSL samples compiled on the M5 Pro host:
  - `b5-samples`;
  - `r2-samples`: a 39-variant mesh sweep, RT S1–S4 and B5 E-B5-1..8, IFT captures, and rtprobe
    AS images.

No Apple CPU-side binary (compiler, driver, dyld cache) was used.

**Device note.** Compiled samples come from the M5 Pro (the host reports its driver as G17X); the
captures come from the M5 Air (G17G). Where the two disagree, the section says so.

**Confidence labels:**
- **[C]** confirmed by several independent samples or variants;
- **[P]** probable;
- **[U]** unknown or guess.

Every claim cites its evidence.

## Status by item

| Item | Status |
|---|---|
| A1 `_agc.mesh.write_uvb` | Answered. Output-family layout; control and submit encodings with operands (B = vertex-count register [C]; R = layout-dependent 8-bit field, reading [P]); protocol; vertex-count derivation; return |
| A2 `_agc.object.write_childcount` | Answered. Grid-export form, cr0 publication, payload fence, termination |
| A3 fixed epilogue, CALL bit 29 | Encodings given. epi.b / epi.c = waits [P]; epi.a meaning [U]. Bits 29–31 of CALL and the stack ops = wait-slot index [P] |
| A4 TASK/MESH launch records | Answered. Control-field rule corrected: payload ≥ 1024 B gives 3 |
| A5 render command (kernel) | Out of scope (kernel side) |
| B1 RT instruction semantics | Every R1/R2/sync bit tabled (fixed, field or flag, with Metal defaults). Result mirror at 64–127; step-loop control encoding |
| B2 RT dispatch setup | Answered. Tables constant across chips; RT block formula; U/R by feature |
| B3 RT compute state (userspace part) | Answered. Callback table incl. per-pipeline intersection-function rows; IFT slot encoding |
| B4 AS format, remaining bits | Closed except the 18-bit primitive overflow. H7 bit-7 rule; MinimizeMemory both layouts; box bits; single-triangle A-node format 2 |
| B5 RT pipelines | Answered. VFT/IFT/launch-record formats; calling convention with overflow slots; every involved instruction at bit level |

## Findings that span several items

1. **The output block is threadgroup memory [C]** (A1–A3, A4). `ISA-G17.md` calls the u0:u1
   stores device stores.
2. **One RT callback table [C]** (B3, B5).
   - 0x1a059 points to 16-byte records {launch-program address, 0, launch word}, grouped 8 per
     128-byte row.
   - Each linked custom intersection function gets its own rows: 6 programs for a triangle
     function, 2 for a box function.
   - An IFT slot word is bit 31 plus the function's row index.
   - The fixed library part is at identical addresses on the M5 Pro (27.0) and the Air (27.3).
3. **Scoreboard wait index in control-flow forms [P]** (A3, B5). Bits 29–31 of the 4-byte stack
   operations and of the 10-byte CALL hold a wait-slot index, as in the Apple9 4-byte forms.
   CALL bit 29 = wait on slot 1.
4. **Per-thread RT memory** (B1, B2).
   - No base is visible to userspace; it comes from the kernel scratch pool.
   - B1's prologue state record is the candidate descriptor **[U]**.
5. **The RT runtime helper library is LLVM bitcode** (B1, B4). It is the source of the ray
   record, flag and leaf-field layouts.
6. **Bugs in the clean side's WIP AS encoder** (B4).
   - The 64-bit instance matrix offset is truncated to 32 bits.
   - Non-opaque AABB geometry is marked opaque.

## Remaining open points

All are semantic, not encoding. Each section lists its follow-up runs:
- **A1–A3:** R's exact reading in control (16-bit primitive count vs layout immediate); bit 47;
  epi.a; SR 0x85.
- **A4:** units of the frame extents; inline vs branch rule; the return-link instruction.
- **B1:** the per-thread state record; R2 meaning; flag-bit meanings, with Metal defaults given.
- **B2/B3:** first-row choice; 0x1a061; column roles.
- **B4:** the 18-bit primitive overflow; hardware effect of H7 bits 6/7.
- **B5:** when each intersection-program variant runs; thread model; overflow-slot storage.

Most need device runs on the Air with our own encodings. The tainted side can compile and
capture more of its own MSL on the M5 host on request.

---

## A1–A3. Mesh/object helpers and the body epilogue (functional specification)

**Evidence:**
- All 75 corpus archives plus `mesh_with_object` and `mesh_taskless`. Each pipeline's
  `_agc.mesh.write_uvb`, `_agc.object.write_childcount` and (in `lay_v256p512` only)
  `_agc.mesh.write_varyings` were decoded.
- Helper versions were grouped by content and compared differentially.
  - `write_uvb`: about 21 versions. One version serves 54 pipelines: the base V3/P1 triangle with
    position only.
  - `write_childcount`: 3 versions (base, payload, object-reads-its-grid).
- Operand roles were tied to the register setup immediately before each instruction, decoded
  with AGX4.xml forms.
- M4 comparison: Mesa's Apple9 mesh lowering (`agx_nir_apple9_mesh.c`, M4 MESH_CONTROL /
  MESH_SUBMIT_CHANNEL / MESH_SUBMIT_SCALAR / OBJECT_GRID_EXPORT).
- Bit numbering as in AGX4.xml (bit n = bit n%8 of byte n/8). Registers are 32-bit unless stated.

### A1.0 Summary

1. **The G17 counterparts of MESH_CONTROL, SUBMIT and GRID_EXPORT form one 8-byte "output
   family".** It is the same family as Mesa's G17 vertex-output store (`st_var`,
   `VARY_STORE_G17G`). Byte 6 is the operation; byte 2 is a sub-operation. **[C]** for family
   membership; field roles are **[P]**.

   | Byte 6 | Byte 2 | Operation |
   |---|---|---|
   | 0xa0 | 0x33 | vertex-output store (Mesa's existing form) |
   | 0xa2 | 0x0f | mesh **control** (allocate: primitive and vertex counts) |
   | 0xa2 | 0x0b | mesh **submit**: one vertex channel when B names the vertex-count register; index words or primitive record when B names a zero register (A1.3/A1.4) |
   | 0xa8 | 0x33 | object **grid export** |

2. **Protocol (same order as M4 [C]):**
   1. The control instruction runs once per threadgroup, in the lane where a 16-bit special
      register (SR 0x85) is 0.
   2. One channel submit per vertex-output channel (position x, y, z, w first).
   3. Scalar submits for the index words and per-primitive data.
   4. Pop, then the 8-byte Apple10 return (AGX4 `ret`).
3. **Metal derives the vertex count from the index buffer.** The helper loads the index words
   from the output block, reduces them with a SIMD-group unsigned max (AGX4
   `simd_reduce_int`/umax) and adds 1. That count, not the value the shader passed to
   SetMeshOutputs, is what goes to control and the submits. **[C]**: present in every non-empty
   `write_uvb` version.
4. **Each channel submit names a register pair `{channel index, address of that channel's plane}`.**
   The address is the u0:u1 output-block base plus the plane offset, in threadgroup memory. It
   is not M4's offset relative to the output root. **[C]** for the pair contents (shown below);
   the semantics follow M4.
5. **The output block is threadgroup memory [C].** The helpers read it with threadgroup-space
   loads, and the bodies write it with threadgroup-space stores. `ISA-G17.md` calls these device
   stores. A4 reached the same conclusion independently from the captures.

### A1.1 Output-family instruction layout (8 bytes)

Derived from Mesa's `pack_vary_store` layout (the a0 form) plus the a2/a8 differences seen in
the helpers:

| Bits | Field | Notes |
|---|---|---|
| 0–3 | 0x5 | class **[C]** |
| 4 | **B0**, bit 0 of operand B | Fixed 1 in the vertex-output store (Mesa). In the a2 forms it is bit 0 of the register operand B, not a separate flag **[C]**: every control with B = 0 has it clear, every control with B = 5 has it set (round 2, 75 pipelines) |
| 5 | 1 | fixed **[C]** |
| 6–7 | 0 | in all observed forms |
| 8, 9, 27, 28, 25, 24, 31, 29 | **R**: 8-bit half-register index (listed LSB first) | In Mesa's a0 form the same bits hold the UVS slot. In the a2/a8 forms they name a **source register (pair)** **[C]** for the channel submits (A1.3) |
| 10–15 | wait mask, scoreboard slots 1–6 | as in Mesa's a0 form **[C]**. Grid export waits on slot 1 |
| 16–23 | sub-operation | 0x33 store / grid export, 0x0b submit, 0x0f control **[C]**. 0x27 in the empty-mesh control, which is 10 bytes (A1.2) **[P]** |
| 26, 30 | 0 | in all observed forms |
| 32–39 | 0x20 in the a2 forms | 0x24 (bit 34 set) in the a0 store and the a8 grid export **[C]** |
| 40–46 | 0 | Mesa's a0 form uses bits 35, 36, 39, 40 for publication bits 4–7 |
| 47 | flag L | Set in control exactly for layouts with 64 or more vertices and no extra vertex or primitive attributes: `sw_v64p32`, `sw_v128p64`, `sw_v256p128`, `mv64`, `lay_v64p64`, `big_v64_idx3`, `lay_v256p512`. Clear for all ≤ 32-vertex layouts, and for `lay_v64p64va` / `lay_v64p64pa` **[C]** values. Meaning **[U]**: probably an output-ring / multi-round mode, cf. M4's U0_B ring rules |
| 48–55 | operation | 0xa0 / 0xa2 / 0xa8 **[C]** |
| 56 | 0 | |
| 57 | 1 | fixed **[C]** |
| 58 | 0 | |
| 59–62 | **B**, second operand | In the a0 form, publication bits 0–3 (Mesa). In the a2 forms, B is a **32-bit register number** with bit 4 = B0, bit 60 = B1, bit 59 = B2, bits 61/62 = B3/B4 **[P]** (B3/B4 never set in the samples). Its value is the register holding the **vertex count** in control and the channel submits **[C]** (A1.2) |
| 63 | 0 | |

### A1.2 Mesh control (a2, sub-operation 0x0f)

**Two shapes [C]**, from round 2: 39 new variants plus the corpus, 75 pipelines with helpers.

| Shape | Where | R | B (register) | Bit 47 |
|---|---|---|---|---|
| Small | every layout up to 32 vertices / 16 primitives, including runtime primitive counts (`dyn_*`), declared vertices > used (`big_v8_idx3`), constant indices, lines, points, varyings, point size, CullPrimitive | 1 | r5 | 0 |
| Large | ≥ 64 vertices (`sw_v64p32`, `sw_v128p64`, `sw_v256p128`, `mv64`, `lay_v256p512`) | 6 | r0 | 1 |
| Large, V64/P64 | `lay_v64p64` | 12 | r0 | 1 |
| Large, V64/P1 | `big_v64_idx3` | 10 | r0 | 1 |
| Large, with attributes | `lay_v64p64va` / `lay_v64p64pa` | 7 / 10 | r0 | 0 |
| Per-primitive attributes or Layer | `pa*`, `layer` (any size) | 11 | r0 | 0 |
| Empty mesh | `e_mnothing` | 0 | r2 | 0 |

**Operands:**
- **B = vertex count [C].** In the base version, B names r5, which the instruction just before
  sets to (SIMD-group max of the index values) + 1. In `lay_v64p64`, B names r0, set the same
  way. Every small-shape variant uses r5, and every large-shape variant r0.
- **R:** an 8-bit field in the R bit positions.
  - **Encoding [C].**
  - **Value is layout-dependent, not count-dependent [C].** R is identical across all
    runtime-count and all ≤ 32-vertex variants, and changes only with layout class
    (≥ 64 vertices, primitive attributes, Layer).
  - **Most probable reading [P]:** a half-register index naming the 16-bit primitive count
    (M4's control takes the primitive count and the auxiliary vertex count U0_B as 16-bit
    halves).
  - **Alternative [U]:** a small immediate that selects the output-ring layout class.
  - The primitive count is loaded as a 16-bit value from block offset 16 into a register whose
    low half is half-index 0, while R reads 1 in that variant. A device run varying R decides
    between the two readings.
- **Lane:** a SIMD-group lane runs it under a mask with exactly one active lane: the lane where
  SR 0x85 = 0, selected by an extended predicate compare `ieq #0` **[C]**.
  - SR 0x85 is not the thread index in the threadgroup (that is SR 0xa7).
  - The corpus derives lane and SIMD-group indices from SR 0xa7 arithmetically, so SR 0x85
    can't be identified from it **[U]**. The most likely candidate is the SIMD-group index.
- **Empty mesh** (`e_mnothing`): sub-operation 0x27 instead of 0x0f (bits 18 and 21 set, bit 19
  clear) and B = r2.
  - It is followed by 2 bytes carrying a wait on slot 1.
  - Either a 10-byte form, or an 8-byte form plus a 2-byte wait. Both parse **[U]**.
  - The end-of-workgroup path, even for zero output, is **exactly one control instruction**
    **[C]**. This is the instruction a G17G Mesa mesh body must issue; the M4 0x54-family bytes
    are not G17 forms.

### A1.3 Submit, vertex channels (a2, sub-operation 0x0b, B = vertex-count register)

**Register setup** (base version; identical structure in all 21 versions) **[C]**:

| Register pair (from R) | First word | Second word |
|---|---|---|
| r11:r12 (R = 22) | 0 (channel) | u0 + 32 (x plane) |
| r9:r10 (R = 18) | 1 | u0 + 48 (y plane) |
| r7:r8 (R = 14) | 2 | u0 + 64 (z plane) |
| r5:r6 (R = 10) | 3 | u0 + 80 (w plane) |

- **R:** the pair base. The first word is the **channel index**, the second the **threadgroup
  address of the channel's plane** (the output-block base plus the plane offset).
- **B:** decodes to the vertex-count register (r5 in the base version) **[P]**.
- **Channel numbering** follows M4 **[C]** (counts track outputs, see the table below):
  - 0–3 position x, y, z, w;
  - then user varyings;
  - then the primitive link (when per-primitive data exists);
  - then point size, packed layer/viewport, clip distances.
- **Lanes:** the submits run inside a mask of lanes below the vertex count. Each lane supplies
  one vertex's entry **[P]**, as on M4.
- **No per-submit fences:** M4 Mesa put a device fence after every submit. Metal's G17 helpers
  issue the submits back to back **[C]**.

**Submit count tracks outputs [C]:**

| Version | Channel submits |
|---|---|
| base / `mv4` / `mv8` / `line` | 4 |
| `point` | 5 (point size) |
| `va1` | +2 then 6 |
| `va2` | +6 |
| `pa1` | 5 |
| `layer` / `vp` | 5 |
| large layouts | repeated in a second loop per extra vertex round |

### A1.4 Submit, index words and per-primitive data (a2, sub-operation 0x0b, B = r4)

There is **one submit encoding [C]**. The "channel" and "scalar" forms of round 1 differ only in
B:
- vertex channels name the vertex-count register (r5 / r0);
- the index and per-primitive submits name **r4**.

Every object/mesh body sets r4 to 0 immediately before the call, so B = a register holding 0
selects the index/primitive-record mode, M4's SUBMIT_SCALAR **[P]**. This also explains the
otherwise unused `r4 = 0` in every body **[P]**.

- **One instance per pipeline** submits the index words: R names a pair holding (count, index
  address) in the base version (R = 12, pair r6:r7) **[P]**, matching M4's
  `SUBMIT_SCALAR(vertices | first << 16, index offset)`.
- **CullPrimitive or Layer** (`cull`, `layer`): **a second scalar submit** (R = 14) appears. It
  carries the per-primitive record **[P]**.
- **Viewport** (`vp`) shares the `layer` helper exactly: the packed layer/viewport word **[C]**.
- **Per-primitive user attributes** (`pa1`, `pa2`, `pa1np2`, `pa2p2`):
  - The control changes form (R = 11, B = r0).
  - One more channel submit appears: the primitive link channel **[P]**.
  - The data come from the separate per-primitive record. Its base is SR 0xe2 plus the high word
    from the long system-value read, as the clean side found; the body writes it with device
    stores.
- **Very large outputs** (`lay_v256p512`): the varying submits move to a separate
  `_agc.mesh.write_varyings` routine called from `write_uvb` **[C]**.

### A1.5 Input contract and return

On entry (from the body's epilogue) **[C]** unless marked:
- u0:u1 = output-block base (threadgroup memory).
- r4 = 0, set in every body before the call **[C]**. It is the B operand of the index and per-primitive submits (A1.4) **[P]**.
- The execution mask is pushed to level 2 with source "true" by the caller.

The helper reads the block at fixed offsets:
- primitive count, a 16-bit value at +16;
- index bytes from +0;
- position planes from +32 in 16-byte steps per component.

This matches the layout Mesa's M4 completion consumes **[C]**.

**Return:** the AGX4 `ret` form (8 bytes), waiting on scoreboard slot 1 in `write_childcount`
and on none in `write_uvb` **[C]**. The caller then pops level 2 and runs epi.c and halt (A3).

### A2. `_agc.object.write_childcount`

| Step | Detail |
|---|---|
| Lane select | Read the thread index in the threadgroup (SR 0xa7). Push the mask for **thread < 3**; one thread per grid component **[C]** |
| Load | Each such thread loads one 32-bit word: the child grid component, from threadgroup memory at u0 + 4·tid **[C]**. When the object stage reads its own `threadgroups_per_grid` (`o_threadgroups_per_grid`, `o_threads_per_grid`), the base uniform changes to u7 **[C]** |
| Publish | An 8-byte logic-family move writes the component to **publication register cr0** in that lane. It is the Apple10 logic form with bit 36 clear (publication destination) and truth table "A" **[P]**: the 8-byte variant's source field placement is not fully decoded |
| Grid export | The a8 instruction, sub-operation 0x33, R = 0, B = 1, wait on slot 1 **[P]**. It reads cr0 of lanes 0–2 as X, Y, Z **[P]**: by analogy with M4, where GRID_EXPORT is the vertex-store family with a different byte-6 value. The helper performs no other export |
| Payload | The payload version differs only by **one fence before the export** **[C]**. It is the device-fence form with bit 11 clear (AGX4 `device_fence` has bit 11 set). The payload itself is written by the object body to device memory; the fence publishes it before the children launch **[P]** |
| Zero grid | No separate path. The exported value is whatever the body stored; if the body never stores, the threadgroup record's prior contents are exported **[U]**. A zero component in a lane means no children **[P]** |
| Termination | Pop, then AGX4 `ret` (waits on slot 1) **[C]** |

### A3. Fixed epilogue of object/mesh bodies

Barrier, epi.a, epi.b, push level 2, CALL, pop level 2, epi.c, halt.

- **epi.a and epi.b** are class 7 forms with byte 2 ≠ 0x03, so not memory forms. They are not
  matched by any Mesa G17 form **[U]**.
  - Their position (after the threadgroup barrier, before the call) suggests synchronisation
    of the threadgroup output block before the helper reads it. A threadgroup memory
    fence/flush is the probable role **[U]**.
  - The 4-byte `r4 = 0` that Metal sometimes schedules between them confirms they are separate
    instructions.
- **epi.c** follows the pop. Its role is **[U]**. A4 found the same undecoded instruction family
  in the "return-link" sequence of every Metal launch record: a code address at the USC base
  + 0x100 / + 0x200. epi.c may hand the threadgroup back to that trampoline **[U]**.
- **Fixed encodings** (the set bit positions; every other bit is 0) **[C]**: identical in all
  157 + 75 bodies.

  | Form | Length | Set bits | Reading |
  |---|---|---|---|
  | epi.a | 8 | 0–2, 8–10, 16, 18, 32, 33, 48, 49, 51 | class 7 head. Byte 6 = operation, as in the Apple10 ALU/memory families. Bits 8–10 sit where memory forms keep register bits **[U]** |
  | epi.b | 8 | 0–2, 10 | class 7 with only bit 10, the slot-1 bit of the Apple10 wait field. A wait-on-slot-1 / no-op **[P]** |
  | epi.c | 8 | 0–2, 10–15, 28–31, 52–55 | class 7 with all wait bits for slots 1–6, plus a 4-bit field at 28–31 and another at 52–55, both all-ones. A full drain before halt **[P]** |
  | push, level 2 (caller) | 4 | 1–4, 7, 13, 14, 25–27 | Mesa stack-op push: source "true", count 2 **[C]** |
  | pop, level 2 | 4 | 1–5, 7–9, 22, 25–27 | Mesa stack-op pop, count 2 **[C]** |

- **CALL bit 29, and bits 29–31 of the stack operations [P]:**
  - In the 4-byte stack forms, bits 29–31 are clear in Mesa's encoder and in all object/mesh
    bodies. Inside the mesh helper they hold the values 1 (146 pushes), 2 (142) and 3 (9).
  - In the Apple9 4-byte forms Apple10 still runs (AGX4 `mov4`), bits 29–31 are the **scoreboard
    wait-slot index**.
  - So bits 29–31 of the stack ops and of CALL are a wait-slot index: CALL bit 29 = "wait for
    scoreboard slot 1 before calling". Slot 1 is the slot the preceding barrier and epilogue
    forms complete on, and the slot the helpers' return also waits on.
  - In the helper, a push after the control instruction waits on slot 1. A push before the
    submit loop waits on slot 2.
  - This replaces the round-1 "collective call" hypothesis.
  - Plain branches leave bits 29–31 clear: nothing to wait for.

### Open points

1. R in mesh control: exact content and the 16-bit split of primitive count and U0_B.
2. Bit 47 (L flag) meaning; whether B = 0 is the index-mode selector (test: submit an index word with B naming a non-zero register).
3. The 10-byte empty-mesh control versus 8 + 2.
4. The 8-byte logic move's source field.
5. epi.a semantics. Confirmation that epi.b and epi.c are waits/drains, and that bits 29–31 of CALL and the stack ops are a wait-slot index.
6. SR 0x85 identity: probably simdgroup index or thread-in-SIMD-group.
7. Whether B (vertex count) is required on submits or only on control.

**What would settle them** (tainted side, own work):
- **(a)** Device runs on the Air of Mesa-encoded bodies using these forms. Vary R/B one at a time
  in the simplest pipeline: empty mesh, then one triangle.
- **(b)** New own-MSL corpus variants on the M5 host:
  - SetMeshOutputs with a runtime primitive count and no index writes (isolates R in control);
  - vertex count larger than max index + 1 (tests whether control/submit use the declared or
    derived count);
  - two SIMD-groups of mesh threads (identifies SR 0x85);
  - an object stage writing a zero grid component.

---

## A4. TASK/MESH launch records on G17G (Metal, macOS 27.3): functional specification

Labels: **[C]** confirmed by several independent captures or variants, **[P]** probable (consistent
evidence from one source, or one inference step), **[U]** unknown or guessed.

### Evidence base

- HV captures `g17g-27.3/k1-*` (post snapshot of the first render kick, with pre for comparison).
  The variants are: `vs-control`, `taskless-v3p1`, `taskless-g64`, `obj-pl0`, `obj-pl4-g1024`,
  `obj-pl1024-g64`, `obj-pl1024-kids64`, `obj-pl4096`, `obj-pl16384` and `obj-pl16384-g16`.
- As a cross-check, the Metal compute records in `r1-plain` and `r1-scratch`.
- The archive symbol layout of `samples/mesh/mesh_with_object.bin` and `mesh_taskless.bin`.
- The clean side's ISA-G17.md field maps, AGX4.xml, and Mesa `agx_apple9_launch.c` / `agx_apple9_encoding.h`
  (for comparison only).
- **How records are found [C]:** VDM mesh-state word 6 (object) and word 8 (mesh) hold
  (record address − USC aperture base) / 64, with the USC aperture at 0x100_0000_0000 in the user VM.
  The vertex record is referenced the same way by the vertex-state launch word. Every capture
  places the records at aperture offset 0x120000 and in the 64-byte slots after it.
- **Records are built at pipeline creation [C]:** pre and post snapshots are identical, and the
  records do not change with grid size or child count.

### A4.0 One record model for every Metal stage

All Metal launch records on G17G (vertex, compute, object, mesh, generated object) are one
straight-line USC program. It is built from the parts below, always in this order. **[C]**: the
same order holds in all 10 k1 captures (object, mesh, vertex) and in both r1 compute captures.

| # | Part | Form | Present in |
|---|---|---|---|
| 1 | Table pointers: 64-bit addresses of 1 or 2 driver-written uniform-source tables, as literal low/high words into GPR pairs | mov_imm32 (AGX4), or the 2-byte small-immediate move for a high word below 128 | all |
| 2 | Uniform loads: compact device loads from those tables into staging GPRs | 8-byte compact load (A4.5) | all with uniforms |
| 3 | Allocation word | `launch_alloc` (AGX4) | all |
| 4 | Target word | `launch_target` (AGX4), direct 48-bit address | all |
| 5 | Frame word | `launch_frame` (AGX4), control 0x0d | all (also with zero values) |
| 6 | Return-link sequence | 5 instructions, A4.9 | all |
| 7 | Argument words: staging GPR → uniform | mov4 to the uniform bank, source discarded; the first waits on scoreboard slot 2 | all with uniforms |
| 8 | Termination: halt, or an inlined copy of the stage's setup program, or an absolute branch to it | A4.6 | all |

Records are padded to a multiple of 64 bytes. The object record is placed first and the mesh record
directly after it, so mesh handle = object handle + ceil(object record bytes / 64) **[C]**. This
explains the clean side's "3/4/5 × 64 B" observation:
- 3 × 64 B: the generated object's record is 150 B.
- 4 × 64 B: the app object's record is 250 B (124 B program plus the inlined region, A4.6).
- 5 × 64 B: with a payload the inlined object helper is 6 B longer, which gives 258 B.

The payload is **not** encoded anywhere in the record (A4.4).

#### Per-stage values (all observed captures)

| Field | Vertex | App object, no payload | App object, payload > 0 | Mesh | Generated (taskless) object | Compute (no spill / spilling) |
|---|---|---|---|---|---|---|
| Target address | its `_agc.main` | object `_agc.main` | object `_agc.main` | mesh `_agc.main` | generated main, in the **render window** (A4.8) | its main |
| Target control halfword | 0x0e50 | 0x0e50 | 0x0e58 | 0x0e58 | 0x0e40 | 0x0e40 / 0x0e58 |
| Alloc: shared flag, 64-byte units | 0, 0 | 1, 1 | 1, 1 | 1, 2 | 0, 0 | 0, 0 |
| Frame: publication count (bits 5–15) | 4 | 1 | 1 | 0 | 1 | 0 |
| Frame bytes 6, 7, 8, 9 | 0, 0, 0, 0 | 4, 0, 4, 0 | 4, 0, 4, 0 | 4, 0, 4, 0 | 0, 0, 0, 0 | 0 / 4, 4, 4, 4 |
| Uniform words written | u0–u11 | u0–u3 | u0–u3 | u0–u11 | u0–u3 | u0–u3 / u0–u7 |
| Highest GPR written | r21 | r13 | r13 | r22 | r13 | r13 / r17 |
| Return-link base constant (A4.9) | +0x200 | +0x100 | +0x100 | +0x100 | +0x100 | +0x100 |
| Termination | halt | inlined setup region | inlined setup region | absolute branch to setup program | inlined setup program | halt |

### A4.1 Layout, and how TASK/MESH records differ from vertex and compute records

- **Same layout family [C].** Metal's object and mesh records use exactly the vertex and compute
  record layout of A4.0. There is no TASK/MESH-specific instruction, prefix or extra word. Only
  the values differ (table above).
- **Compared with the G16G native form (Mesa variant 0):** there is no trampoline target, no stage
  byte, no frame control 0xf7, no allocation template 0x77, no pointer loads in the M4 form and no
  relative preamble branch.
  - Use the G17G compact allocation, the absolute target and the 0x0d frame (all three already in
    AGX4.xml).
  - Use the compact 8-byte load for uniforms, or literals (A4.5).
  - Use the absolute branch (A4.6).
- **Compared with Mesa's own G17G vertex and compute records:**
  - Metal loads the uniform words from memory tables. Mesa uses one literal per word. Both put the
    words into uniforms through mov4 argument words.
  - Metal always writes the frame word. It writes it even when every value in it is zero.
  - Metal adds the return-link sequence (A4.9).
  - Metal's vertex target control is 0x0e50, where Mesa uses 0x0e40.
  - Metal branches to a setup program with an **absolute** jump. Mesa's compute preamble branch is
    PC-relative.

### A4.2 The frame word and its units

Bit-field layout (10 bytes, bit n = bit n mod 8 of byte n/8). This is AGX4 `launch_frame`.

| Bits | Field | Observed |
|---|---|---|
| 0–4 | fixed, value 7 | all |
| 5–15 | P: publication count | vertex 4, object 1, generated object 1, mesh 0, compute 0 |
| 16–31 | control, value 0x0d00 | all |
| 32–47 | zero | all |
| 48–63 | extent A (bytes 6–7) | object and mesh 4; vertex, generated object and plain compute 0; spilling compute 0x0404 |
| 64–79 | extent B (bytes 8–9) | object and mesh 4; others as for A |

- **P is a count of single 32-bit publications** (graphics form, `count << 5`), not compute
  pairs. **[P]**
  - P = 1 sets bit 5. That cannot occur in the compute form (`pairs << 7`).
  - P equals the number of output-publication instructions (the st_var family) in the stage:
    - The vertex main ends in four such writes (P = 4).
    - `_agc.object.write_childcount` contains exactly one, and so does the generated object
      main (P = 1).
    - The mesh body and `write_uvb` contain none (P = 0).
  - P does not change with payload size, grid size or child count. **[C]**
- **Object and mesh carry A = 4 and B = 4 in every variant. [C]**
  - The vertex record, the generated object and a call-free, spill-free compute kernel carry 0.
  - A compute kernel that spills carries 0x0404 in both.
  - So the extents describe a per-thread frame (stack or scratch) request. **[P]**
  - Object and mesh request a fixed minimum. That is consistent with each body making one helper
    CALL (`write_childcount` / `write_uvb`). **[P]**
  - The units cannot be settled from these captures. **[U]**
    - Mesa's existing reading (A in 32-bit words, B in 16-byte units) is not contradicted.
    - The spilling kernel's value is 4 in each byte (bytes 6, 7, 8 and 9 all equal 4). This
      suggests each extent may be two byte-wide sub-fields, not one 16-bit count. **[U]**
- **Recommendation:** for object and mesh, write P = 1 (object) / 0 (mesh), plus the
  number of 32-bit publications your own body makes, with A = 4 and B = 4 (Metal's values).

### A4.3 Target word and the control halfword, object versus mesh

Layout (10 bytes; AGX4 `launch_target`). The address is a **full 48-bit VA**, not an
aperture-relative offset:
- The generated object's target lies in the render window at 0x10_0000_0100.
- Every other target lies in the USC aperture at 0x100_0000_xxxx. **[C]**

| Bits | Field |
|---|---|
| 0–5 | fixed, value 7 |
| 6–15 | address bits 6–15 (64-byte aligned) |
| 16–18 | zero |
| 19–20 | F: stage/control field |
| 21–31 | fixed; the halfword at bits 16–31 is 0x0e40 + F × 8 |
| 32–47 | zero |
| 48–79 | address bits 16–47 |

| Record | F | Halfword | Evidence |
|---|---|---|---|
| Mesh | 3 | 0x0e58 | all 10 captures [C] |
| App object, payload ≥ 1024 B | 3 | 0x0e58 | pl1024 (×2), pl4096, pl16384 (×2) [C] |
| App object, payload 4 B or none | 2 | 0x0e50 | obj-pl4-g1024, obj-pl0 [C] |
| Generated (taskless) object | 0 | 0x0e40 | taskless-v3p1, taskless-g64 [C] |
| Vertex (Metal) | 2 | 0x0e50 | vs-control |
| Compute, plain / spilling | 0 / 3 | 0x0e40 / 0x0e58 | r1-plain / r1-scratch |

- **Object versus mesh:** F distinguishes them only for objects with no payload or a small one.
  The object's F is 2 with no payload and with a 4-byte payload (obj-pl4-g1024), and 3 with
  payloads of 1024 B and up. Nothing else in the object record changes apart from the inlined
  helper copy. **[C]** for the observed points. The threshold between 4 and 1024 B, and whether
  it depends on payload size alone (obj-pl4-g1024 also differs in grid size), is **[U]**.
- **Meaning of F [U].** Two hypotheses fit every data point:
  - (a) Bit 19 = "the stage writes device or private memory". Device stores happen for the
    payload, the mesh output path and spills. Bit 20 = a second, unidentified property that
    vertex, object, mesh and spilling compute have, but the trivial generated object and the
    trivial compute kernel lack.
  - (b) F is a register-file or occupancy class that grows with register pressure (spilling
    kernel = 3, trivial kernels = 0).
  - Mesa's G17G vertex and compute records work with F = 0, and its fragment records with F = 3.
    So F is not a stage identifier in the strict sense.
- **Recommendation:** emit F = 3 for mesh. For an object stage, emit F = 3 for payloads of 1024 B
  and up and F = 2 for no payload or a 4-byte payload. For sizes in between, F = 3 is the safer
  guess until the threshold is captured. For the generated taskless object, emit F = 0.

### A4.4 The allocation word: threadgroup memory and the payload

Layout (8 bytes; AGX4 `launch_alloc`, the compact compute form):

| Bits | Field |
|---|---|
| 0–2 | fixed, value 7 |
| 3 | S: threadgroup storage present |
| 4–10, 16–18 | zero |
| 11–15 | units bits 0–4 |
| 19–23 | units bits 5–9 |
| 24–31 | fixed, value 0x0c |
| 32–63 | zero |

- **Observed values [C]:** object S = 1 with 1 unit; mesh S = 1 with 2 units; the generated object,
  vertex and compute records have S = 0 with 0 units.
  - These values are identical for payloads of 0, 4, 1024, 4096 and 16384 B.
  - They are identical for grids of 1, 16, 64 and 1024, and for kids 1 and 64.
- **The payload is not in the record. [C]**
  - Its size travels only in VDM word 9 (KiB).
  - Its storage is the hardware-managed 512 KiB region (TA register 0x1ca48).
  - The only payload-dependent change in the object record is target F 2 → 3 (A4.3).
- **What the units cover [P]:** the stage's **implicit** threadgroup storage. The k1 shaders
  declare none.
  - Object: the body stores the child-grid record {x, y, z, –} (16 B) to **threadgroup** space
    offset 0, and `write_childcount` loads it from there. That needs 1 unit.
  - Mesh: the body builds the local output block in **threadgroup** space. Indices are at +0, the
    primitive count at +16, and the position planes at +32/+48/+64/+80 with 4 B per vertex.
    `write_uvb` reads it from there.
  - For V3/P1 the block is ≤ 96 B. That needs 2 units.
  - The memory-space bit of these stores is "threadgroup", not "device". The clean side's
    ISA-G17 §2/§6 describe them as device stores to u0:u1. Please recheck there; this matters
    for A1/A2.
- **Unit size [P]:** 64 B. A 96-byte block needs 2 units and a 16-byte block needs 1, so the unit
  must lie between 48 and 95 B. This agrees with Mesa's compact compute rule.
- **Rule to use [P/U]:** units = ceil((implicit stage block + application threadgroup bytes) / 64).
  - The implicit block is 16 B for an object (child grid).
  - For a mesh it is the local output block, as in ISA-G17 §4.1.
  - Whether the application's threadgroup memory is added on top, and where it is placed, is not
    covered by the k1 variants. **[U]**

### A4.5 Order of the root/uniform setup

Protocol **[C]**: the same structure holds in vertex, object, mesh, generated object and both
compute captures.

1. **Table pointers.** Each source table's 64-bit address goes into a GPR pair, low word first.
   - Table A, when present, is a 1–2 word per-draw or per-pipeline argument table; it uses r2:r3.
   - Table B is the stage's uniform block (compiler constants and argument values). It uses
     r12:r13, or r10:r11 when it is the only table.
   - Tables live in the USC aperture. The generated object's second table lives in the render
     window.
2. **Loads**, all issued before the launch words:
   - Table A first.
   - Then table B in chunks of up to 4 words, **highest offset first**.
   - The final chunk (offset 0) overwrites the table-B pointer pair.
   - Every load publishes on scoreboard slot 2.
   - Uniform u maps to staging GPR r(10 + u), with each table's block starting at an even
     register. For example, the mesh puts u0 in r10 and u1–u11 in r12–r22.
3. `launch_alloc`, `launch_target` and `launch_frame` follow, while the loads are in flight.
4. The return-link sequence follows (A4.9; it uses r0 and r1 only).
5. **Argument words.** One mov4 per uniform: staging GPR → u-register, with the source discarded.
   - Only the first argument word waits on slot 2.
   - They are emitted in the same order as the loads: table A's words, then table B's chunks from
     the highest offset down. For example, the mesh writes u0, then u9–u11, then u5–u8, then
     u1–u4.

Per-stage maps:
- **Mesh:** u0 = 1 word from table A; u1–u11 = 11 words of the mesh uniform block.
- **Object (app):** u0–u3 = 4 words of the object uniform block.
- **Vertex:** u0–u11 = its block.
- **Generated object:** see A4.8.

Compact device load (8 bytes). It is the first 8 bytes of AGX4's 14-byte `load`, with the
extension bit clear. **[P]**: the field positions match the 14-byte form, and the destination,
base, count and offset values agree with the following mov4 sources in every record.

| Bits | Field | Value in records |
|---|---|---|
| 0–2 | fixed, value 7 | |
| 3 | 32-bit element format | 1 |
| 4–7, 22–23 | destination GPR (r0–r63) | first staging register |
| 9–15 | base GPR (even, pair) | table pointer pair |
| 16–17 | fixed, value 3 (memory family) | |
| 25–31, 41–42 | index operand | only bit 42 set: "no index" **[P]** |
| 32 | 0 = load (1 = store) | 0 |
| 33, 49 | memory space (0 = device, 1 = threadgroup) | 0 |
| 35–36, 52 | producer scoreboard slot − 1 | 1, which is slot 2 |
| 37–38, 43 | element count: 0 = ×1, 5 = ×2, 6 = ×3, 7 = ×4 | per chunk |
| 39 | base is a 64-bit GPR pair | 1 |
| 53–60 | byte offset | 0, 16, 32 |
| 61–62 | index scale | 2 |
| 63 | 0 = 8-byte form (1 = 14-byte form; the remaining fields are in bytes 8–13) | 0 |
| all other bits | zero | |

The argument word is AGX4 `mov4`: destination in the uniform bank (bit 26 = 1, bit 21 = 0), source
GPR with discard (bit 19), wait slot in bits 29–31.

Literal roots (Mesa's form) are an equivalent way to fill the same uniforms. Nothing in the
captures shows the hardware requiring table loads. **[P]**

### A4.6 Setup (preamble) program: branched to or inlined?

Both. The stage decides, from what follows the setup program in its binary. **[C]**: the
copy is inlined in all 9 object records (7 app, 2 generated) and branched to in all 9 mesh records.

- **Inlined (object, generated object):**
  - The record ends with a **verbatim copy** of the stage binary's bytes from
    `_agc.main.constant_program` (offset 0) up to the start of `_agc.main`. Trailing padding is
    trimmed.
  - The copy starts with the setup program, which ends in halt. Execution falls through into it,
    and its halt completes the launch.
  - For the app object, the copy also contains `_agc.object.write_childcount`, the helper that lies
    between the setup program and main. That copy is dead (never executed). It is the reason the
    object record grows by one slot with a payload.
  - In the k1 binaries, the object's setup program is a single halt. The generated object's setup
    program is one 8-byte instruction plus halt.
- **Branched (mesh):**
  - The record ends with an **absolute** jump to the mesh's `_agc.main.constant_program`
    (aperture +0x440 in k1; it is a single halt).
  - The 512-byte `write_uvb` lies between the setup program and main, so the inline copy would
    be 576 B.
  - The jump bytes are identical in mesh records at three different addresses, so the jump is not
    PC-relative. **[C]**
- **Vertex:** the binary has no setup program, and the record ends in its own halt.
- **Selection rule [U]:**
  - Inline when the region is small (≤ 192 B seen), else branch (576 B seen).
  - The threshold, or a stage-based rule, is not determined.
  - Either form is valid on G17G (Metal uses both for graphics stages). A record may always use
    the absolute branch.

Absolute branch encoding (10 bytes):

| Bits | Field |
|---|---|
| 0–3 | fixed, value 0xe |
| 4–6 | opcode: 5 = jump-if-any-lane (as observed; 3 = if-none) |
| 16, 20 | fixed 1 |
| 24–27 | fixed, value 0xe |
| 61 | **1 = absolute target** (0 = PC-relative displacement) |
| displacement positions (Mesa's `agx_apple10_encode_rel_target` table: bits 7, 12–14, 17, 19, 21–23, 8–11, 28, 32–36, 48–58, 62–78) | target **address** bits 1–47 (instead of the displacement) |
| all other bits | zero |

Bit 61 is outside Mesa's displacement map (byte 7 mask 0xc7). The trampoline jumps in the driver's
global block (A4.9) use the same opcode with bit 61 = 0, and they are PC-relative. **[C]**

### A4.7 Register limits for the argument context

**Observed bounds [C]**, across 7 distinct record shapes:
- The argument context is delivered in **uniform registers** u0…u(N−1), with N ≤ 12 (vertex and
  mesh).
- Records write only r0–r3 (the return link and the table-A pointer) and the staging range
  r10–r(10 + N + alignment).
- The highest GPR any Metal record writes is **r22** (mesh). No record touches r23 or above.

| Record | GPRs written | Uniforms |
|---|---|---|
| Mesh | r0–r3, r10, r12–r22 | u0–u11 |
| App object | r0, r1, r10–r13 | u0–u3 |
| Generated object | r0–r3, r10–r13 | u0–u3 |
| Vertex | r0, r1, r10–r21 | u0–u11 |
| Compute (spilling) | r0–r3, r10–r17 | u0–u7 |

Recommendation **[P]**:
- Stage at r10 upward (not r18), and keep every record write ≤ r27. This is consistent with the
  clean side's r28–r31 corruption observation.
- Mesa's 20 root words staged at r18–r37 exceed this.
- For more than about 16 words, reuse the staging registers in a second load/mov4 round (mov4
  discards its source).
- The hardware ceiling itself is not observable here. **[U]**

### A4.8 The taskless (generated object) record

- **Program placement [C]:** Metal's generated 3-thread object program lives in the **render
  window**, not in the USC aperture:
  - its setup program at 0x10_0000_00c0;
  - its main at 0x10_0000_0100.
  - The target word carries this full VA.
- **Record:**
  - Table A (USC aperture) → u0:u1 = a 64-bit pointer to the draw's **dispatch record**.
  - Dispatch record: 6 words {threadgroups x, y, z, threads per threadgroup x, y, z}. g1 gives
    {1, 1, 1, 32, 1, 1}; g64 changes only word 0, to 64.
  - A second table in the render window → u2:u3 (2 words). Their meaning is not determined. **[U]**
  - Alloc 0; target F = 0; frame P = 1 (the generated main makes one publication, consistent with
    the grid export), A = B = 0.
  - Return-link sequence with base +0x100.
  - The record ends with the inlined setup program (one 8-byte instruction of unknown meaning,
    then halt).
  - The record is identical for g1 and g64. **[C]**
- **The high word of the render-window table pointer** is set with the 2-byte small-immediate
  move (value 0x10 → the 0x10_xxxx_xxxx window). **[P]**: the low word is a mov_imm32, and the
  2-byte form is the same class as the small-immediate moves in the object body.

### A4.9 Return-link sequence (present in every Metal record)

These five instructions are identical in every Metal record, apart from the constant K.

1. r1 ← 0.
2. r1 ← long system-value read, selector 0, component 1. This uses the clean side's ISA-G17
   §5.2 form, with bit 35 = 0 (§5.2 lists it as always 1; it may be a width bit). **[P]**
3. r0 ← K, where K is 0x100 for object, mesh, generated object and compute, and 0x200 for vertex.
4. r0 ← r1 + r0 (32-bit integer add).
5. r1 ← 0x100, so r0:r1 = USC aperture base + K + the step-2 value.
6. An unknown 8-byte class-7 instruction that consumes r0:r1. **[U]**
   - Fixed bits 0, 1, 2, 5, 10, 18, 36, 37, 50, 53, 55, 57 and 60 are 1; all other bits are 0.
   - It shares its fixed bits with the helper-return instruction that ends `write_childcount`.
     The return differs in bits 36, 48 and 60.
   - Hypothesis: it installs the bottom-of-stack return link. **[U]**

USC aperture +K holds a **driver-global trampoline table** (two copies, at +0x100 and +0x200).
**[P]**
- Each copy has 10 entries of 16 B.
- Each entry is a PC-relative jump to a common tail at table +0xa0.
- The tail is a 6-byte instruction followed by the helper-return family instruction.

Mesa's working vertex and compute records omit this sequence, so it is not needed for call-free
stages. Object and mesh bodies CALL helpers and end with the return family. **Whether a
mesh/object body without this link hangs is untested.** This is a candidate cause of the
"zero-output mesh hangs" result in NOTES §9. **[U]**

### Open points (not determinable from the available evidence)

1. Meaning of target F (bits 19–20). Two hypotheses fit (A4.3).
2. Units and sub-structure of frame extents A and B. The object and mesh value 4 never varies.
3. How application threadgroup memory adds to the implicit object and mesh blocks in the
   allocation units, and whether the mesh units follow the output-block size (V, P, attributes).
4. The rule for choosing inline versus branch for the setup program.
5. Semantics of the return-link instruction (step 6), of the system value read in step 2, and of
   the generated object's setup instruction. Their necessity is also untested.
6. Contents and meaning of table A for the mesh (u0, which is 0 in every capture) and of the
   generated object's u2:u3.

### Captures that would settle them (k1 harness, same 64×64 target)

- **Allocation (A4.4):**
  - Object with `threadgroup float x[256]` (1 KiB), payload 0.
  - Mesh with `threadgroup float y[256]`, V3/P1.
  - Mesh V64/P64 and V256/P512, with no threadgroup memory.
  - Expected: units change, and the A/B/P fields show whether they track these.
- **Target F (A4.3):**
  - Object payload sweep at a fixed grid: 16, 64, 256 and 512 B (obj-pl4 has F = 2,
    obj-pl1024 has F = 3), plus obj-pl4 with grid 64 to separate payload size from grid size.
  - Object with payload declared (16 B) but never written.
  - Object with no payload but one device-buffer store.
  - Mesh with `SetMeshOutputs(0,0)` and no stores.
  - A heavy-register-pressure object (about 100 live floats) without stores.
  - Compute kernel with only a device store, without spills.
- **Frame extents (A4.2):**
  - Object whose body spills (large private array).
  - Compute with private arrays of 64, 512 and 2048 words and no calls.
- **Inline versus branch (A4.6):**
  - Object stage whose helper region grows (payload plus a large child-count code path), or a mesh
    with `SetMeshOutputs(0,0)` (smaller `write_uvb`, if Metal shrinks it).
  - Watch where the record switches to a branch.
- **Return link (A4.9):** a Linux experiment, not a capture. Run the same native mesh record
  with and without the link, using a trampoline table that ends in halt.

---

## B1. Metal GPU compiler: RT instruction semantics (functional specification)

Tainted-side answer, agent B1, 2026-11-30. Custom intersection functions and intersection
function tables are excluded; agent B5 covers them.

Confidence labels:
- **[C]** confirmed by several independent samples or variants, or by two independent methods;
- **[P]** probable: consistent evidence, but a single source or one inference step;
- **[U]** unknown or a guess.

Bit numbering follows RT-ISA.md: bit n is bit n%8 of byte n/8, and fields are written LSB first.

Evidence names:
- **samples/rt** are the handoff kernels (k_isect, c1..c4, s_*, i_*, q_*, v_*, p*).
- **b5/iq_box, b5/iq_box_abort** are our own compiled samples.
- **ria3** is the helper library `raytracing_runtime_ria3.metallib`, decoded as described in B1.1.
- "IR" means the LLVM IR of the ria3 modules. Module names such as `agx.intersection_query.next`
  are symbol names from the library's index.

---

### B1.0 Summary of what changed

1. **The RT helper libraries contain no GPU machine code.** They are libraries of LLVM IR modules
   (AIR). `raytracing_runtime_ria3` holds the complete Metal RT runtime in readable IR:
   - the ray-record ("payload") layout;
   - every flag-word bit;
   - the committed-hit and candidate encodings;
   - the whole `intersection_query` state machine.

   The backend lowers its handful of RT intrinsics into the R1/R2/sync instructions. **[C]**
2. **R1 is a load/store family on per-ray RT memory.** Bytes 8-11 hold a word offset, an
   address-space code and a width code. They are not opaque "selectors". **[C]** for offset and
   space, **[P]** for width.
3. **The full ray-record layout is now known.** This covers origin, direction, tmin, tmax, flags,
   cull mask, and the result fields: t, primitive, geometry, type, front face and barycentrics.
   It also covers the candidate-buffer protocol behind `next()`, commit and abort. Section B1.4
   has the bit-level tables. **[C]** for most fields.
4. **Round 2 (samples S1-S4):** B1.10 is a complete bit-level encoding reference for every RT
   form (R1, R2, syncs, and the ALU forms in the step loop), with per-context default values.
   Results:
   - The step-loop edit decodes as "clear control bit 6"; the loop condition tests bit 6.
   - The t-at-88 puzzle is a second copy of the result fields at record +64.
   - Bit 80 is shown not to affect width or address.

   B1.9 lists what is still open.

---

### B1.1 Helper metallib container format (all three files)

| part | layout | conf |
|---|---|---|
| header | u32 little-endian entry count N | [C] |
| index | N entries, each a NUL-terminated symbol name followed by a u32 LE file offset | [C] |
| blob at offset | u32 LE blob size, then a standard LLVM bitcode wrapper header (wrapper magic, version 0, payload offset 20, payload size, cpu type), then a raw LLVM bitcode module | [C] |

The modules have target triple `air64_v29-apple-macosx27.0.0`. A stock LLVM 19 disassembler
reads all 131 ria3 modules without error.

| library | modules | content | relevance |
|---|---|---|---|
| raytracing_runtime_ria3 | 131 | Metal RT runtime: intersector entry and result getters, `intersection_query` allocate / reset / next / commit / abort and all getters, software triangle / box / curve tests, commit helpers, motion-blur helpers, AS handle helpers | B1, all sections below |
| ei_rt_hal300 | 68 | indirect-command-buffer encoders (`air.set_*_render_command`, `draw_*`, `dispatch_*`, ...) | none for B1 |
| runtime.gen15 | 721 | math built-ins (sinpi, hadd, popcount, ...) | none for B1 |

Because these libraries are IR, nothing in them disassembles to R1/R2. They call these backend
intrinsics, which the backend lowers to the RT instruction forms:

| intrinsic | what it means | lowered to (from correlation with samples/rt) | conf |
|---|---|---|---|
| ray-pointer query | 32-bit per-thread RT slot handle | get_sr 0xea | [P] |
| `intersect.ray` | start a traversal using the ray record already written | sync 0x11, launch read (class 8c), step loop (class 08) | [C] |
| `continue.ray` | resume a traversal that yielded candidates | the same launch + step-loop sequence | [C] |
| stores to the payload address space | write ray-record words | R1 writes (a9) | [C] |
| loads from the payload address space | read ray-record words | R1 reads (a8) | [C] |
| query allocate / deallocate | reserve per-query RT memory (168-byte query object, candidate area) | X-base arithmetic plus R2 epilogue | [P] |
| `rtu_disabled` / `rtt_disabled` | compile-time switches: no RT unit / no hardware triangle test (software-fallback paths in the IR) | constant false on G17 (no software traversal in the samples) | [P] |

Evidence for the correlation: `intersection_query::next()` contains exactly 2 `intersect.ray`
calls and 3 `continue.ray` calls. That is 5 launch + loop sequences, which matches the clean
side's "5 loops" in every q_* kernel. b5/iq_box_abort contains only 2 sequences, because abort
ends the query before any continue path is reachable.

---

### B1.2 Execution model

A per-thread **RT slot** is identified by sr 0xea. The kernel computes a record base register X
from the slot and a driver uniform, then issues these steps:

1. **Config writes**, once per kernel: class 22, spaces A and B, from root words and the RT block.
   These describe the RT memory and the driver tables to the unit (section B1.8).
2. **State-record writes**, once per kernel: a second X base, written in the prologue.
3. **Ray-record writes**, per trace: origin, direction, tmax, flags, tmin, cleared result words.
4. **sync 0x11.** It makes the record visible to the unit and issues the request.
5. A vote, then the **launch read** (class 8c): the unit accepts the request and returns a
   control word.
6. **Step loop.** It repeats until no lane of the SIMD-group needs the unit any more:
   - step read (88);
   - ALU edit of the control word;
   - control write (a9);
   - sync 0x09 (join);
   - vote;
   - control read (a8);
   - compare and branch.
7. **Result reads** from the ray record: committed hit, and for queries the candidate count and
   candidate entries.
8. A query that wants more calls **continue**: steps 3-7 again with a shrunken tmax and a cleared
   candidate count.
9. **Epilogue**: sync 0x11, then R2 chains over slot-derived addresses, then sync 0x09.

Traversal and the triangle/box tests run in hardware. **Opaque hits are committed by the unit
itself.** Non-opaque triangles and procedural boxes come back as **candidates** in a buffer of up
to 32 entries, and the shader handles them one at a time. **[C]** for the structure, **[P]** for
the meaning of each sync.

---

### B1.3 R1 family encoding (class 7, byte 2 = family 1)

#### B1.3.1 Field table (supersedes RT-ISA.md section 2 where it differs)

| field | bits (LSB first) | meaning | conf / evidence |
|---|---|---|---|
| class | 0-2 | 7 | [C] (clean side) |
| w3 | 3 | slot-7 scoreboard wait (Mesa ALU layout); set on reads after a join | [P] (clean E13) |
| D | 4, 59, 60, 7, 61, 23, 19 | first data register: source of writes, destination of reads; consecutive registers D, D+1, ... for wider accesses | [C] (clean E11; c1/k_isect dataflow below) |
| op5 | 5 | 1 for a8/a9, 0 for 88 | [C] |
| wait | 10-14, 63 | scoreboard wait mask (Mesa ALU layout) | [C] (clean E11) |
| family | 16-18, 20 | family code 1 | [C] |
| class byte | 24-31 | operation class plus flags, see B1.3.2 | [P] |
| opcode | 48-55 | a9 = write (14 B form), a8 = read (16 B form), 88 = "step" read (16 B form), see B1.3.3 | [C] for direction |
| X-relative | 65 | 1: address = X register + offset. 0: absolute offset in a unit-internal space (config, step control) | [C] |
| offset | word index = bits 78, 79, 68, 69, 70, 71 (LSB first) | **byte offset = 4 x word index** = 16 x (byte-8 high nibble) + 4 x (byte-9 bits 6-7). The clean side's "k" is the 16-byte line and "b9 bits 6-7" is the word within it. | [C] (every record field in B1.4 lands at the IR-predicted offset) |
| space | bits 74-77 (byte-9 bits 2-5) | address space, table B1.3.4 | [C] for the classification; names [P] |
| bits 72-73, 64, 66, 67 | | always 0 in the corpus | [C] |
| width / format | bits 80-83 (byte-10 low nibble, "sub") together with bit 94 | number of consecutive registers moved, table B1.3.5 | [P] |
| X | 85, 87, 88, 89, 90, 91 | base register of X-relative accesses | [C] (clean E11) |
| secondary-record flag | 86 | set on every access to the candidate space and to the per-thread state record; clear on config and on primary ray-record accesses | [P] |
| bit 92 | 92 | set on every read of a candidate *entry* (space 3 offsets 0 with the 6-byte width, 8, 16, 80, and all space-11 reads); clear on control-word reads and everywhere else | [P] (census) |
| bit 94 | 94 | writes: set exactly when 3 or 4 registers are written (part of the width); reads: always 0 | [C] (census below) |
| bit 95 | 95 | set only on single-word writes to the candidate-space control word | [P] |
| trailer | 96-111 | three values, one per class: config, record, step-loop. Bit 111 varies inside query classes, meaning unknown | [U] |
| ext | 112-127 | 16-byte forms only. Bit 113 is set on candidate-space accesses, bit 117 on config readback | [P] (census) |

#### B1.3.2 Byte 3: operation class

| class value(s) | role | conf |
|---|---|---|
| 22 | **configuration** writes to spaces A and B (unit-global, not X-relative), plus one readback | [C] |
| 86, 02, 06, 82 | **record access**, writes and reads, X-relative, in the ray record, state record or candidate space. In this compiler output, 02 vs 06 is a whole-kernel choice: q_next uses 02 everywhere, while q_cdist, q_cgeom, q_rorg, q_abort, q_commit and q_reset use 06 everywhere, with identical offsets | [C] for the role, [U] for bit 2 |
| 00, 01, 80 | **record reads** in the candidate spaces | [C] for the role |
| 8c, 8d, 88 | **launch read**: hand the written ray record to the unit and fetch the initial control word | [P] |
| 08, 09, 0c | **step loop** (control-word exchange) | [C] for the placement |

Notes on the class byte:
- Bit 3 (value 8) marks the launch and step classes. Bit 5 (value 32) marks config.
- Bit 0 flips together on the launch read and the step loop (8c to 8d, 08 to 09) in k_iq, q_rdir
  and q_rtmin: a per-trace mode bit. [P] for "per-trace mode", [U] for its meaning.
- Bit 7 is set on most ray-record ops and on the launch read, but not on the loop. Meaning [U].

#### B1.3.3 Byte 6: opcode

| opcode | length | operation | conf |
|---|---|---|---|
| a9 | 14 B | write D.. to (X +) offset in the selected space | [C] |
| a8 | 16 B | read from (X +) offset into D.. | [C] |
| 88 | 16 B | read, but with step / acquire semantics. Two uses: the first op of each step-loop iteration (it reads the control word, which ALU then edits and writes back), and once per continue path on the candidate control word, between two writes of that word (the IR does a read-modify-write there: clear count and done bit) | [C] that it reads into D; [P] for "acquire/step" |

#### B1.3.4 Address spaces (bits 74-77)

| code (byte-9 bits 2-5 shifted down) | use | X-relative | conf |
|---|---|---|---|
| 0 | config space A: four 16-byte entries at 0, 16, 32, 48 (group-22 "b9 00") | no | [C] |
| 1 | config space B: entries at 0, 16, 24, 40, 56 (group-22 "b9 04/84") | no | [C] |
| 2 | **ray record** and **per-thread state record** (two different X bases; see B1.4) | yes | [C] |
| 3 | **candidate space**: candidate control word and candidate entries | yes | [C] |
| 10 | read-only view used by instanced kernels (offsets 4 and 68) | yes | [U] |
| 11 | candidate space, upper-half view: every read here is at entry offset 4, where the IR reads the 16-bit info halfword at entry offset 6, i.e. the upper half of word 4 | yes | [P] |
| 12 | step-loop control word, offset 4 | no | [C] |
| 14 | launch word: offset 48 X-relative in the ray record; offset 4 absolute in instanced kernels | mixed | [P] |

Bit 77 (byte-9 value 32) on top of codes 2 and 3 matches "access the upper 16 bits". Its use in
codes 12 and 14 is unexplained. [U]

#### B1.3.5 Width (bits 80-83 "sub", plus bit 94)

| sub | bit 94 | registers moved | evidence | conf |
|---|---|---|---|---|
| 0 or 1 | 0 | 1 word | config B offset 16 carries only u28: the next register holds an unrelated value | [C] |
| 8 or 9 | 0 | 2 words | flags i64 at record offset 28 (IR store of an i64); config B two-word pointers (clean E13) | [C] |
| 8 or 9 | 1 | 3 words | c1: oz, dz, tmax in three consecutive registers set by literals right before the write at offset 16. k_isect: in.z, 1.0, 100.0. Memset tail at offset 52 (12 bytes) | [C] |
| 2 or 3 | 1 | 4 words | c1: ox, dx, oy, dy from four literals at offset 0. Config A entries (clean E13). Tmin plus cleared result words at offset 36 | [C] |
| 6 | 0 | three 16-bit halves (6 bytes) | candidate-entry offset 0: the IR reads a 48-bit compressed leaf pointer as three 16-bit loads (q_kprim, q_kgeom) | [P] |

| 12 (bits 82 and 83) | 0 | two 16-bit elements by the rule below. Seen only in s2_query_all candidate reads at entry offsets 8 and 72 | round-2 census | [U] |

Consistent rule: registers = 1 + sub bit 3 + 2 x sub bit 1 + bit 94. Sub bit 2 selects 16-bit
elements. **[P]**

**Sub bit 0 (bit 80) is not part of the width.** The same site carries sub 2 or 3, or sub 8 or 9,
in different kernels with identical producers (q_* versus q_next, v_dir versus v_base). Meaning
[U]. Mesa can probably emit either value; verify on hardware.

#### B1.3.6 Status of the clean side's "undecoded" bits

| bits | status |
|---|---|
| 65-83 | **decoded**: 65 X-relative; 68-71 and 78-79 word offset; 74-77 address space; 80-83 width/format; 72-73 zero |
| 86 | probable secondary-record / candidate-space flag (B1.3.1) |
| 92-95 | 94 is part of the width (writes); 92 marks candidate-entry reads; 95 marks writes of the candidate control word; 93 is always 0 |
| 34-47 (bytes 4-5) | **not determinable statically.** Bits 37-38 (config) and 45 (loop) follow register allocation (clean E11). Byte-5 bits 0-2 are 7 on most reads and 0 on writes, which looks like a read-component or "result valid" mask [U]. No correlation with offset, space or width was found. |
| 62 | kernel- and site-dependent flag. In q_next it is set on the prologue record writes and the candidate-space ops, and clear on per-trace ray-record ops. [U] |
| 111, 121 | vary only inside query kernels. [U] |

---

### B1.4 Ray record layout

#### B1.4.1 Primary ray record (space 2, X = slot-derived base)

Offsets are relative to X. "seg" is the IR payload-segment number. These fields are the
`intersect.ray` IR stores, placed at the offsets the compiled kernels use.

| offset | size | content | IR source | compiled evidence | conf |
|---|---|---|---|---|---|
| 0 | 4 | origin.x | seg0 [0][0] | c1 (1.5), k_isect (in.x) | [C] |
| 4 | 4 | direction.x | seg0 [0][1] | c1 (0.25), k_isect (0) | [C] |
| 8 | 4 | origin.y | seg0 [1][0] | c1 | [C] |
| 12 | 4 | direction.y | seg0 [1][1] | c1 | [C] |
| 16 | 4 | origin.z | seg0 [2][0] | c1, k_isect | [C] |
| 20 | 4 | direction.z | seg0 [2][1] | c1 (4.0), k_isect (1.0) | [C] |
| 24 | 4 | **tmax** on input. Afterwards it holds the current closest committed t: the unit shrinks it, and the shader writes the committed t back here before a continue | seg0 float | c1 (1000), c2 (2000), k_isect (100). q_loop writes the committed t here. Query kernels read it as committed distance | [C] |
| 28 | 8 | **ray flags word** (64 bits, B1.4.2) | seg0 i64 | read-modify-write at offset 28 in every kernel | [C] |
| 36 | 4 | **flags word 2** (B1.4.3) | seg6 word 0 | c1 / k_isect: uniform from the preamble | [P] |
| 40 | 4 | **tmin** | seg6 float | c1 (0.125), k_isect (0) | [C] |
| 44 | 4 | result word 0: committed primitive and type (B1.5). Cleared to 0 before every launch and continue | seg7 word 0 | always read after a traversal round; zeroed with the tmin write or by a 2-word write before continue | [C] |
| 48 | 4 | result word 1: committed geometry and front face. Cleared before launch | seg7 word 1 | read only in q_cfront and q_cgeom | [C] |
| 52 | 8 | committed barycentrics u, v | seg8 | read (2 words) only in q_cbary | [C] |
| 52-63 | 12 | also cleared at ray setup (the IR's memset of seg0's alternate-layout union, 28 bytes from 36; later writes overwrite 36-51) | seg0 union | 16-byte zero write at 36 plus 12-byte zero write at 52 | [C] |
| 64 | 8 | written once (8 bytes) in every kernel prologue; source not identified | ? | | [U] |
| 88 | 4 | **result t, second copy** (offset 24 + 64). Round 2: the choice between 24 and 88 is per kernel and not tied to the kernel kind. s1_base, s1_inf and s1_tmin1 (intersectors) read t at 24 and barycentrics at 116; s1_dyn and s1_dyn_half (same MSL shape, operands from memory) read t at 88 and barycentrics at 52. B5 box kernels read both 48 and 112 | seg0+24 / seg8 via the core-selected result view | S1 set, k_isect, c1..c4, s_*, b5 ift_* | [C] that both copies are read; [P] that bytes 64-127 mirror the result fields of bytes 0-63 |
| 112 | 4 | result word 1, second copy (48 + 64) | seg7 word 1 | b5 ift_box_* | [P] |
| 116 | 8 | barycentrics, second copy (52 + 64) | seg8 | s1_base, s1_inf, s1_tmin1, b5 ift_tri_b | [C] |

Rays with tmin < 0 (or NaN) are not traced: the IR returns "miss" before writing the record.
[C] from IR.

The **AS address does not go into the ray record.** The IR resolves the AS index through the
constant BVH-state table and reads the root AABB at AS +80..+103. On the hardware side the AS
is provided by:
- config space A entry 3 (AS resource-table pointer, clean E13);
- the 16-bit "bvh index" argument of the launch.

[P] The exact register that carries the index into the launch is not identified.

#### B1.4.2 Ray flags word (record offset 28, 64 bits)

Bit positions are within the 64-bit word. Sources are the `intersect.ray` IR. The Metal
meanings come from the k3/k5 preamble literals where marked.

| bits | meaning | conf / evidence |
|---|---|---|
| 0-1 | forced opacity: 0 none, 1 force opaque, 2 force non-opaque. Forced to 1 when no AS is bound | [C]: s_forceop removes the default literals; IR |
| 2-3 | woop "kx" axis (watertight ray/triangle shear permutation) | [C] IR, [P] name |
| 4-5 | woop "ky" axis | [C] IR |
| 6 | triangle front-facing winding = counter-clockwise | [P]: IR plus s_ccw (clean E7: s_ccw adds bits 6 and 9) |
| 7 | IR flag argument (boolean); not mapped to MSL | [U] |
| 8-9 | triangle cull mode: 1 and 2 are front/back, remapped when the winding is CCW | [P] IR; MSL mapping [U] |
| 11 | accept-any-intersection (terminate on first hit) | [C]: c4 and s_any add exactly this bit |
| 12 | IR boolean argument | [U] |
| 13 | low bit of the 5-bit result "core" selector | [P] IR |
| 14 | set when no opacity is forced | [C]: present in default literals, absent with force_opacity |
| 18-25 | **8-bit instance/cull mask** | [C]: default 0xff; i_mask5 gives 5; i_maskdyn ORs it in at run time |
| 26-29 | high 4 bits of the 5-bit core selector | [P] IR |
| 32-39 | motion-blur time fraction (8-bit, 0..255) | [P] IR (only with motion) |
| 48-49 | woop "kz" (dominant direction axis) | [C] IR |
| 50-63 | woop shear scale (14 bits extracted from a float) | [P] IR |
| 10, 15-17, 30-31, 40-47 | not written by the IR (preserved) | [C] IR |

A wider mask (more than 8 bits, an IR "variant" path) goes to a separate 32-bit payload segment.
This path is not seen in samples/rt. [P]

#### B1.4.3 Flags word 2 (record offset 36)

| bits | meaning (IR) | conf |
|---|---|---|
| 1-6 | the "cull/opacity byte" shifted left by 1, see the table below | [C] IR |
| 7, 8, 9 | intersector feature bits 5, 3 and 7 (IR i16 feature argument) | [C] IR, meaning [U] |
| 17-18 | opacity cull mode: 1 cull opaque, 2 cull non-opaque | [P]: IR plus the s_opcull and s_nopcull preamble literals differ |
| 29 | feature bit 0 | [U] |
| 30, 31 | IR ray-flag arguments bit 0 and bit 2 | [U] |
| 17, 24-28 (preserved) | bits 24-28 are read back as the instance-level count in instanced variants | [P] IR |

The cull/opacity byte (also passed directly to the launch intrinsic):

| byte bits | meaning |
|---|---|
| 0-1 | forced opacity |
| 2-3 | opacity cull: 4 = opaque culled, 8 = non-opaque culled, 12 = everything culled |
| 4 | a ray-flag bit from the frontend |

**[P]**

#### B1.4.4 Per-thread state record (space 2, a second X base)

Written once in the prologue at offsets 0 (16 bytes), 16 (16 bytes), 32 (8 bytes) and 64
(8 bytes). Per-op bit 86 is set on these ops. Values come from root words u18:19 and u40:41, the
RT-block words and zero. The record carries no ray data. **[C]** for the placement. **[U]** for
the meaning; it may be the stack/scratch description that B2 asks for.

#### B1.4.5 Candidate space (space 3)

| item | layout | conf |
|---|---|---|
| control word (X = query base) | bits 21-24: number of candidates the unit produced in this round. Bit 0: a status flag. Before each continue the shader clears both (count and bit 0) and keeps the rest | [C] IR; compiled: read, write and 88-read on space 3 offset 0 |
| candidate entry i (20 bytes; X = entry base) | +0: 48-bit leaf pointer (three 16-bit parts). +6: 16-bit info word. +8: barycentrics u, v (two floats). +16: t (float) | [C] IR; compiled: reads at 0 (6-byte), 4 (upper half), 8, 16 |
| capacity | 32 entries | [C] IR |

Info word (entry offset 6):

| bits | meaning | conf |
|---|---|---|
| 6-7 | intersection type: 1 triangle, 2 bounding box, 3 curve | [C] IR |
| 8 | front facing | [C] IR |
| 9 | non-opaque bounding box | [C] IR |
| 10 | second triangle of a triangle-pair leaf | [C] IR |
| 11-13 | leaf encoding: 0 single triangle, 1 triangle pair, 2 and 3 compressed-vertex triangle formats, 4 curve, 5 bounding box | [C] IR; value 4 [P] |
| 0-5 | not used by the getters | [U] |

Leaf pointers (candidate, committed, instance) point **4 bytes past the leaf's flag word**:
- triangle pair: 12 floats, geometry index, two primitive IDs;
- box: 6 floats, then a 64-bit geometry/primitive word;
- instance: resource ID, options, mask, transform, ...

This matches the AS leaf layouts in the clean NOTES Q1 exactly. Primitive and geometry IDs keep
their low 30 bits; the top bits are the rotation bits. **[C]**

---

### B1.5 Where results land

| result | location | conf |
|---|---|---|
| hit or no hit, and type | result word 0 (offset 44), bits 30-31: 0 none, 1 triangle, 2 bounding box, 3 curve. "Hit" means word 0 is at least 2^30 | [C] IR; compiled reads in every kernel |
| primitive ID | result word 0, bits 0-29 | [C] IR; q_cprim needs no extra read |
| geometry ID | result word 1 (offset 48), bits 0-29 | [C] IR plus q_cgeom |
| front face | result word 1, bit 31 | [C] IR plus q_cfront |
| t (distance) | offset 24 (the shrunken tmax) or its copy at 88. Both are used by intersectors (S1 set); queries always use 24 | [C] observation |
| barycentrics | offset 52 or its copy at 116 (two floats, sub 8 read) | [C] (q_cbary, S1 set) |
| curve parameter | one 4-byte read at offset 64 of a separate base register (s3_curve_isect, two identical reads). The query version goes through the candidate/committed copy instead | [P] |
| result block in instanced and instancing-query kernels | result words 0/1 move to a second base X2: word 0 at X2+0, word 1 at X2+4, plus an 8-byte field at X2+64 (s2_isect_all, s2_query_all, i_*, s4_*) | [C] placement; [P] that X2+64 holds barycentrics or the leaf pointer |
| primitive data / leaf | committed 48-bit leaf pointer (separate 8-byte segment; offset not observed in samples/rt). The shader loads IDs and user data through it, as clean E12 saw | [P] |
| instance ID, user instance ID, instance count | per-level instance-leaf pointers (48-bit, +4 convention) and per-level transforms in further segments. Instance ID and user ID are plain loads from the instance leaf. The level count comes from flags word 2, bits 24-28 | [P] IR; compiled i_* use space 2 offsets 0 and 64 with class 06/82 and space 10 |

---

### B1.6 Protocols

#### B1.6.1 Intersector (`intersector<>::intersect`)

1. Prologue (once per kernel): config writes, state-record writes.
2. Root-AABB and woop preprocessing in ALU: watertight shear axes and scale, written into the
   flags word.
3. Write the ray record:
   - offsets 0-15 and 16-27 (origin, direction, tmax);
   - offset 28 (flags, read-modify-write);
   - offsets 36-51 (flags word 2, tmin, result words cleared);
   - the cleared tail.
4. sync 0x11, vote, launch read, step loop until no lane continues.
5. Read result word 0. If it is a hit, read the distance and, as needed, the leaf pointer. All
   attributes come from leaf memory.

Opaque geometry is committed by the unit. With accept-any (flags bit 11) the unit stops at the
first accepted hit. **[C]** for the sequence. **[P]** for "the unit commits opaque hits": no
candidate handling appears in intersector kernels.

#### B1.6.2 `intersection_query` (from the IR of allocate, reset, next, commit and abort; matches the q_* kernels)

**Query object (168 bytes).** It lives in compiler-allocated memory. Fields used by the getters:

| offset | content |
|---|---|
| 0 | tmin |
| 4 | tmax |
| 12 | origin |
| 24 | direction |
| 48-52 | intersection-params bytes |
| 61 | committed-this-round flag |
| 68 | state (3 = finished) |
| 88 | current candidate (a 20-byte copy of a candidate entry) |
| 108 | candidate index |
| 112 | committed block: committed t, primitive ID at 124, type byte at 132, front byte at 133, barycentrics, curve parameter, leaf pointer |
| 160 | pointer to per-level instance data |

**[C] IR.**

**next():**
1. If state = finished, return false.
2. **First call**: write the ray record and launch (start).
3. **After each traversal round**, copy the committed hit:
   - if result word 0 holds a hit and its t is smaller than the stored committed t, copy t,
     primitive, geometry, type, front face, barycentrics, curve parameter, leaf pointer and
     instance leaves into the committed block.
4. **Candidate loop**: while the index is below the control word's count:
   - copy entry[index] to the current-candidate slot;
   - increment the index;
   - **return true**. The shader now runs its "any-hit" logic, using the candidate getters,
     which read the copy and leaf memory.
5. When the candidates are exhausted:
   - if the shader committed during this round, write the committed t to ray-record offset 24
     (tmax shrinks, which culls farther nodes);
   - clear the control word's count and bit 0, reset the index, clear result words 0 and 1;
   - issue **continue** (launch + step loop again);
   - go back to step 3.
6. When a round produces no candidates and the unit reports completion, return false.

**[C]** for the structure.

The other operations:

| operation | effect | conf |
|---|---|---|
| commit (triangle) | copy the current candidate's t and IDs into the committed block, set the committed flag. Pure shader-side memory work: no RT instruction is involved | [C] IR |
| commit_bounding_box(t) | the same, with the shader-supplied t | [C] IR plus b5/iq_box |
| abort / terminate | set state = finished. The next next() returns false. The unit is never resumed (b5/iq_box_abort keeps only 2 launch sequences) | [C] |
| reset | re-initialise the query object, then the start path again | [C] IR |
| any-hit with the intersector | not exposed. Non-opaque geometry in an intersector is resolved inside the unit or the runtime; only the query exposes candidates | [P] |

The getters for world-space ray origin, direction and tmin read the query object (thread
memory), not the ray record. That is why q_rorg, q_rdir and q_rtmin add no RT reads. [C]

---

### B1.7 Other forms

#### B1.7.1 sr 0xea

The per-thread **ray pointer**:
- bits 0-11: RT slot index;
- bits 12-16: core/partition index.

This comes from the runtime's `read_ray_pointer`. It masks the intrinsic's value exactly this
way, and k_isect reads sr 0xea and extracts fields right before computing the R2 base. Record
bases (X) are formed from it with a driver-provided stride. **[P]**

#### B1.7.2 Sync forms (6-byte, Mesa standalone-wait shape)

| kind | placement | meaning | conf |
|---|---|---|---|
| 0x11 | after all ray-record writes and before the launch read; at kernel end before the R2 chain | release / issue: makes prior R1 writes visible to the RT unit and hands the slot over | [P] |
| 0x09 | inside the step loop after the control write and before the control read; after the last store before halt | join: wait until the RT unit has completed the pending request | [P] |

The **async handoff** is the pair "control write (a9, step class) followed by sync 0x09". The
following vote (with a slot-0 wait) and the control read pick up the unit's answer. [P]

#### B1.7.3 R2 epilogue

R2 instructions appear only in the epilogue, never in the IR. The backend emits them after the
final sync 0x11, in chains. Each R2 is preceded by a SIMD broadcast that makes register r0
uniform; the R2 then uses r0 as a base address, with an offset field in steps of 2.

| chain | base | offsets | conf |
|---|---|---|---|
| 1 | slot-derived base x stride + 32 KiB | always 0, 2, 4, 6 | [C] |
| 2 (and later) | the same + 288 KiB | intersector 0-4 (3 ops); instanced 0-8 (5 ops); query 0-2 and 0-28 (2 + 15 ops) | [C] |

The length of chain 2 grows with the per-kernel RT memory: 40 / 72 / 244 units for intersector /
instanced / query. Most likely meaning: per-SIMD-group release or flush of the slot's RT memory
in 32-byte granules (offset unit 16 bytes). [U]

---

### B1.8 Config space (class 22) in the new address terms

Clean E13 gave the producers; the new part here is the offsets and widths.

| space / offset | width | source (clean E13) | meaning | conf |
|---|---|---|---|---|
| A + 0 | 16 B | {0, 0, RT block +0x10, +0x14} | RT sizing; word 3 is units << 16 | [C] |
| A + 12, read back | 4 B | | returns word 3 (units << 16). Query and instanced kernels scale the query/candidate X base by it | [C] |
| A + 16 | 16 B | u2..u5 | device table pair | [C] |
| A + 32 | 16 B | u6..u9 | device table pair | [C] |
| A + 48 | 16 B | u16, u17, u14, u15 | AS resource table, then another table | [C] |
| B + 0 | 8 B | RT block +0 | | [C] |
| B + 16 | 4 B | u28 | | [C] |
| B + 24 | 8 B | RT block +0x28 | RT bytes, extra units | [C] |
| B + 40 | 8 B | u10:11 | | [C] |
| B + 56 | 8 B | u20:21 | | [C] |

Semantics of the tables are B2's question.

---

### B1.9 Open points after round 2 (samples S1-S4 compiled)

| # | item | status after round 2 | conf |
|---|---|---|---|
| 1 | bit 80, bytes 4-5, bits 62, 111, 121 | **Narrowed to hints.** In s1_base vs s1_inf (only tmax differs, literal 100 vs +inf) bit 80 flips on config A + 0 (width unchanged, 16 B with the same four producers), and payload + 16 changes sub 9 to sub 8 with bit 94 = 1 in both (3 words either way). So bit 80 never changes the width or the address. Bytes 4-5 and bits 62, 111, 121 are given bit by bit in B1.10 with their per-context default values; no correlation with operands, width, offset or space beyond what is listed there | [C] bit 80 is not width/address; [U] meaning |
| 2 | distance at 88 vs 24 | **Resolved as a mirror.** Bytes 64-127 of the primary record carry a second copy of the result fields: t at 88, word 1 at 112, barycentrics at 116. The compiler reads either copy, independently per kernel (B1.4.1 rows 88/112/116) | [C] observation, [P] "mirror written by the unit" |
| 3 | per-thread state record | **Unchanged.** Every kernel in S1-S4 writes it once (offsets 0: 16 B, 16: 16 B, 32: 8 B, 64: 8 B; bit 86 set). No reads of it after the loop | [U] meaning |
| 4 | step-loop control word | **Resolved at encoding level** (B1.10.4). The edit is a 16-bit "AND-NOT literal 64" on the control word: the shader clears bit 6. A publication-register move (cr4) sits between edit and write-back. The loop condition (before entry and at the bottom) tests bit 6 of the value read back, so bit 6 = "this lane still needs a step" | [C] encoding (182 of 182 loops); [P] meaning |
| 5 | R2 semantics | Encoding fully tabled (B1.10.5); meaning still [U] | [C] / [U] |
| 6 | leaf pointer, curve parameter, instance segments | **Narrowed.** Curve parameter: 4-byte read at +64 of a second base (s3_curve_isect). Instanced kernels: result words at X2+0/+4 and an 8-byte field at X2+64. Motion (s3_motion_isect): writes into space 3 (offset 8) and space 11 (offsets 4, 72) before launch, plus a third flags read-modify-write; time therefore lives in the candidate/time space rather than in the primary record. Leaf pointer: still not pinned | [P] |

Additional round-2 confirmations:
- **Mask:** s4_mask_const puts the constant 0x5a into flags bits 18-25. s4_mask_dyn and s4_query_mask OR the run-time mask in at bits 18-25 over a literal holding only bit 14. [C]
- **tmax = +inf:** s1_inf writes +inf into record offset 24 with no special casing. [C]
- **tmin:** s1_tmin1 writes 1.0 into offset 40. [C]
- **Geometry type:** a preamble literal of 256 (triangle_data intersector) vs 512 (curve intersector) feeds the launch's geometry-type argument. [P]
- **Launch-read address:** the launch read (space 14) always points at result word 1:
  - ray record + 48 when the result words sit at + 44;
  - result base X2 + 4 in instanced and instancing-query kernels.

  [C] across all 182 launch sequences.

Samples that would settle what is left:
- **S5 (hardware, unchanged):** on the Air, write a ray record per B1.4 using encodings from B1.10. Launch, run the loop, and dump record bytes 0-127 and the X2 block after the join. This settles items 2, 4, 6 and the meaning of bit 6.
- **S6 (compile):** two kernels differing only in reading `primitive_data` vs not (intersector<triangle_data>, non-instanced). This locates the 6-byte leaf-pointer read.

---

### B1.10 Complete encoding reference (round 2)

Census basis: every RT instruction in samples/rt, the b5 samples and the round-2 samples:
- 182 archives;
- 8039 R1 instructions (4054 writes, 3721 reads, 264 step reads);
- 1022 R2;
- 589 syncs.

"Default" means the value Metal uses in that context. A "~" default means the value used in at
least 80 % of the cases; "var" means the bit varies with no assignable rule. A Mesa packer can
emit the default column; the device experiments decide which "var" bits matter.

#### B1.10.1 R1 bit map (all three opcodes)

| bits | field | encoding | conf |
|---|---|---|---|
| 0-2 | class | 7 | [C] |
| 3 | wait slot 7 (Mesa alu_wait_bits[7]) | set on control-word reads after a join, on launch reads, and on the config A + 0 write when it consumes the slot-7 load. Default 0 elsewhere | [C] |
| 4, 59, 60, 7, 61, 23, 19 | D, first data register (Mesa ALU dst layout, full register number) | writes: first source register; reads: first destination. Bit 19 never set (D below 64) | [C] |
| 5 | op5 | 1 for a8/a9, 0 for 88 | [C] |
| 6 | | 0 | [C] |
| 8 | var | 1 on 10 % of writes, 3 % of reads; mostly config and state writes | [U] |
| 9 | | 0 | [C] |
| 10-14, 63 | wait mask, slots 1-6 (Mesa ALU layout). Bit 63 never set | writes carry the producer's slot; reads use only bit 10 | [C] |
| 15 | | 0 | [C] |
| 16-18, 20 | family | value 1 (bit 16 set) | [C] |
| 21-22 | | 0 | [C] |
| 24-31 | class byte, see below | | |
| 32 | | 0 | [C] |
| 33 | | 1 | [C] |
| 34-39 | byte 4 upper six bits | per-context defaults in B1.10.2. Bit 34 correlates with candidate/state accesses (bit 86) and bit 36 with config/payload; 37-38 follow register allocation in config writes (clean E11) | [U] |
| 40-42 | "read mask" | writes 0 (config writes: bit 42 = 1); reads and step reads mostly 7. Reads with 0, 1 or 2 here exist (candidate and result-block reads) | [P] read-side component/valid mask |
| 43 | var | rare (5 %) | [U] |
| 44 | | 0 | [C] |
| 45-47 | var | no rule found. In the step loop bit 45 tracks D bit 0 (clean E11) | [U] |
| 48-55 | opcode | a9 write (14 B), a8 read (16 B), 88 step read (16 B) | [C] |
| 56-58 | | value 2 (bit 57 set) | [C] |
| 62 | var | per-kernel: either set on all record ops of a trace or on none | [U] |
| 64 | | 0 | [C] |
| 65 | X-relative | 1 = address is X + offset | [C] |
| 66-67 | | 0 | [C] |
| 68-70 | offset bits 2-4 (byte offset bits 4-6) | byte offset = 4 x (bits 78, 79 as LSBs; then 68, 69, 70). Bit 71 (offset bit 7) never set: offsets 0-124 observed | [C] |
| 71 | offset MSB (presumed) | 0 in the corpus | [P] |
| 72-73 | | 0 | [C] |
| 74-77 | space | 0 config A; 1 config B; 2 record; 3 candidate; 6 seen only in b5 function-table kernels; 10, 11 upper-half views of 2 and 3; 12 step control; 14 launch | [C] |
| 78-79 | offset bits 0-1 (word within 16-byte line) | | [C] |
| 80 | hint bit ("sub" bit 0) | does not change width or address (item 1). Default: copy the context column | [C] / [U] |
| 81 | width: +2 words | | [P] |
| 82 | element size: 16-bit when set | only seen with bit 81 (6-byte read) | [P] |
| 83 | width: +1 word | | [P] |
| 84 | var, rare | 24 writes, 1 read | [U] |
| 85, 87-91 | X, base register | | [C] |
| 86 | secondary-record flag | set on candidate-space accesses and on per-thread-state accesses | [P] |
| 92 | candidate-entry flag | set on reads of candidate entries; clear on control-word and record accesses | [P] |
| 93 | | 0 | [C] |
| 94 | width: +1 word (writes only) | registers = 1 + bit 83 + 2 x bit 81 + bit 94 | [C] |
| 95 | control-word write flag | set only on single-word writes to the candidate control word | [P] |
| 96-97 | trailer kind | bit 96 = record / launch / loop op; bit 97 = config op (exactly one set) | [C] |
| 98-105, 107-110 | | 0 | [C] |
| 106 | | 1 | [C] |
| 111 | var | default 1; 0 on about 10 % of record ops, all in query kernels | [U] |
| 112 | (16-byte forms) var | rare, query reads | [U] |
| 113-120 | | 0 | [C] |
| 121 | read flag | set on candidate-space reads (with bit 86) | [P] |
| 122, 123 | var, rare | candidate / result-block reads | [U] |
| 124, 126, 127 | | 0 | [C] |
| 125 | config readback flag | set on the config A + 12 readback (and its 88 equivalents) | [P] |

**Class byte (bits 24-31).**

| bit | role | conf |
|---|---|---|
| 29 | config op; set together with bit 97 and, on writes, byte-5 bit 42 | [C] |
| 27 | launch / step op (with bit 25 clear) | [C] |
| 25 | record op (writes always; reads mostly) | [C] |
| 26 | per-kernel mode bit: 02 vs 06, 08 vs 0c, 88 vs 8c | [U] |
| 24 | per-trace mode bit (08 vs 09, 8c vs 8d; 00 vs 01 on candidate reads) | [U] |
| 31 | per-kernel mode bit (02 vs 82, 08 vs 88, 0c vs 8c, 06 vs 86) | [U] |
| 28, 30 | always 0 | [C] |

Round 2 shows that launch and loop ops use every combination of bits 24, 26 and 31 across kernels:
launch values 08, 0c, 88, 8c, 8d; loop values 08, 09, 0c, 88, 8c. Kernels with the same
MSL shape also differ, for example s1_base (08) against s1_dyn (09). So these three bits are
modifiers, not opcode bits. **[C]** that they are modifiers; **[U]** meaning.

#### B1.10.2 Per-context defaults for the undecided bits

Columns are the bits listed. Contexts with at least 9 instances are shown.

| context (opcode, space, X-rel) | n | 8 | 34 | 35 | 36 | 37 | 38 | 39 | 40 | 41 | 42 | 43 | 45 | 46 | 47 | 62 | 80 | 84 | 111 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| write, config A | 483 | 0 | 0 | 0 | 1 | 1~ | 0~ | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1~ | 0 | 1 |
| write, config B | 601 | 0 | 0 | 0 | 1 | 1~ | 0~ | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1~ | 0 | 1 |
| write, record (X) | 2185 | 0~ | var | 0 | 1~ | 1~ | 0~ | 0~ | 0 | 0 | 0 | 0~ | var | var | var | var | var | 0 | 1~ |
| write, candidate (X) | 528 | 0 | 1 | 0~ | 0 | 1~ | 0~ | 0~ | 0~ | 0 | 0 | 0 | var | var | var | var | 1 | 0 | 1~ |
| write, step control | 182 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | var | var | var | 0~ | 1 | 0 | 0 |
| read, config A readback | 133 | 0 | 0 | 0 | 1~ | var | 0 | 0 | 1~ | 1~ | var | 0 | 0~ | 0~ | 0~ | 0~ | 0 | 0 | 1 |
| read, record (X) | 1554 | 0~ | 0~ | 0~ | var | var | 0 | 0~ | var | var | var | 0~ | var | var | var | var | 0 | 0 | 1~ |
| read, candidate (X) | 1213 | 0 | var | 0~ | 0~ | var | 0 | 0~ | var | var | var | 0 | var | var | var | var | 0 | 0 | 1~ |
| read, space 11 (X) | 345 | 0 | var | 0~ | 0 | 1~ | 0 | 0 | 1~ | 1~ | 1~ | 0 | var | var | var | var | 0 | 0 | 1~ |
| read, step control | 182 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 1 | 1 | 0 | var | var | var | 0~ | 0 | 0 | 0 |
| read, launch (space 14, X) | 182 | 0~ | 0 | 0 | 1~ | 1~ | 0 | 0 | 1 | 1 | 1 | 0~ | 1~ | var | var | var | 0 | 0 | 1~ |
| step read, step control | 182 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 0 | var | var | var | 0~ | 0 | 0 | 0 |
| step read, candidate (X) | 34 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 0 | var | var | var | var | 0 | 0 | 1 |

#### B1.10.3 Sync forms (6 bytes)

| bits | field | encoding | conf |
|---|---|---|---|
| 0-7 | class / fixed | constant (class 7 with bit 4 set, Mesa standalone wait/fence shape) | [C] |
| 8 | | 1 | [C] |
| 9-10 | | 0 | [C] |
| 11-12 | kind | 01 = join (handoff wait, "0x09"); 10 = release/issue ("0x11") | [C] |
| 13-15 | | 0 | [C] |
| 16-47 | | constant (bits 25-26 set, all others 0). Mesa's wait-mask bits 42-47 are 0 | [C] |

#### B1.10.4 Step-loop and launch-side ALU forms

All 182 launch sequences in the census have the same instruction skeleton:
1. launch read (D = control word);
2. compare;
3. loop entry (cf push + "jump if none");
4. loop body:
   - step read (D);
   - **edit**;
   - **publish**;
   - control write (D);
   - sync join;
   - **vote**;
   - control read (D);
   - **compare**;
5. loop update + "jump if any".

The forms below are given as field tables. Layouts follow the clean side's own Apple10 encoder
(pack_logic, logic_pub in AGX4.xml).

**Edit: logic op with 8-bit literal B, 10 bytes** (one per loop, 182 of 182).

| bits | field | value in every loop | conf |
|---|---|---|---|
| 0-1, 5, 17, 18, 36, 37, 45, 53, 55, 57, 44 | fixed (pack_logic fixed set) | 1 | [C] |
| 2 | | 0. Class is 3, as in pack_logic | [C] |
| 3 | wait slot 7 | 1 | [C] |
| 4, 59, 60, 7, 61, 23, 19 | destination | the control-word register D | [C] |
| 8, 9, 46, 47, 25, 27, 28, 29 | A: half-register index (bit 8 = high half) | the low half of D | [C] |
| 31 | A is 32-bit | 0: a 16-bit operation | [C] |
| 66 | A release | 1 | [C] |
| 48, 49, 79 | B is a literal | 1, 1, 1 | [C] |
| 70-77 | B literal | 64 | [C] |
| 16, 33, 43, 32 | truth table (1,1), (1,0), (0,1), (0,0) | 0, 1, 0, 0 = A AND NOT B | [C] |

Effect: D.low = D.low AND NOT 64, i.e. **clear control bit 6**. [C] encoding; [P] meaning:
acknowledge the step.

**Publish: logic_pub (AGX4 "or_pub"), 10 bytes.**
- Truth table: OR, with B literal 0.
- Destination: publication register cr4 in every loop.
- A: a per-kernel GPR that changes between kernels, 32-bit.
- Slot field (bits 40-42): 0.

Effect: cr4 = rA before each control write. [C] encoding; [U] what rA holds. It is set up before
the loop, so it is a per-trace constant handed to the unit through the publication bank.

**Compare: 10-byte form, class 2, opcode byte a5** (two per loop: before entry and at the
bottom).

| bits | field | value | conf |
|---|---|---|---|
| 0-2 | class | 2 | [C] |
| 3 | wait slot 7 | 1 | [C] |
| 8, 9, 46, 47, 25, 27, 28, 29 | A (half-register index, same positions as logic A) | the control word D | [C] |
| 70-77 | literal | 64 in all 364 loop compares | [C] |
| 19, 61 | vary | result (predicate/condition) register bits | [P] |
| 48-55 | opcode | a5 | [C] |
| all other bits | fixed | as Metal (constant in all 364) | [C] |

Effect: the lane condition is "bit 6 of D set". The loop repeats while any lane has it
("jump if any"). The loop is skipped when no lane has it after the launch read ("jump if none").
[P]

**Vote: 8-byte form, opcode byte af, byte 2 = 9** (one per loop, after the join).
- Bit 10 = wait on scoreboard slot 1. This is the only wait in the loop besides slot 7.
- Bits 36 and 62 vary (as on R1), bit 39 is rare.
- Everything else is constant.

Effect: SIMD-group-uniform wait for the unit's answer before the control read. [P]

**Pre-launch vote: 14-byte form, opcode byte ae, byte 2 family 9** (one per launch).

| bits | field | conf |
|---|---|---|
| 0-7 | constant (class 7) | [C] |
| 10 | wait slot 1 | [C] |
| 11-12 | vary | [U] |
| 36, 45-46, 64, 71-75, 80-83, 85, 108-110 | vary (register-like fields: a source and a destination) | [U] |
| others | constant | [C] |

Effect: active-lane ballot taken right before the launch read (clean E8: ae = ballot family).
[P]

#### B1.10.5 R2 (6 bytes)

| bits | field | encoding | conf |
|---|---|---|---|
| 0-2 | class | 7 for every R2 except the last of a chain, which uses 3 | [C] |
| 3 | | 1 with class 7, 0 with class 3 | [C] |
| 4, 5, 7 | register-like field (the D bits 0, op5 position, D bit 3) | constant within a kernel. Values: none, bit 5, bit 7, bits 5+7, bit 4 | [U] |
| 6 | | 0 | [C] |
| 8-15 | source register x 2 | always r0 in the corpus (r0 is made SIMD-uniform by a broadcast right before) | [C] |
| 16-39 | fixed | bytes 1, 4, 1 (family 1, sub-op 4) | [C] |
| 40 | | 0 | [C] |
| 41-45 | offset / 2 | offsets 0-32 in steps of 2 | [C] |
| 46-47 | | 0 | [C] |

Chain structure is as in B1.7.3. The two base literals (32 KiB and 288 KiB above the
slot-derived base) appear as literals in every RT kernel of round 2. [C] encoding; [U] meaning.

---

## B23: RT dispatch setup (B2) and RT compute command state, userspace-visible part (B3)

Tainted-side functional specification, answering handoff items B2 and B3 (the kernel and
firmware parts of B3 are not covered).

Confidence labels: **[C]** confirmed by several independent samples or variants, **[P]**
probable (one source, or one inference step), **[U]** unknown or a guess.

Evidence used:
- HV compute witnesses, macOS 27.3, G17G Air, from `m5-platform-traces/g17g-27.3/`: **r1-rt**
  (intersector on a 1-triangle AS), **r1-asplain** (same AS build, then a plain kernel),
  **r1-plain**, **r1-scratch** (4 KiB private array) and **r1-mm** (matrix kernel). Each has pre
  and post snapshots, and each was walked through the manifest's resolved UAT mappings.
- The clean side's own-process E13 dumps (G17S host, 27.0): `rt-re/out/e13/*`.
- `__GPU_LD_MD` of the handoff samples `samples/rt/e13-e13/{e_i0,e_q0,e_inst,e_n0,e_two}`.
- The symbol strings of `helper-libs-g17g/raytracing_runtime_ria3.metallib`.

Round-2 evidence (G17X M5 Pro host, macOS 27.0; own MSL; own-process buffer dumps after one
dispatch), all under `r2-samples/`:
- `caps/box_{pi,ip,pu,up,pi4,ip4,o1,o1i}`: a bounding-box intersector with an intersection
  function table (IFT) and two linked box functions. The variants differ in IFT slot filling,
  slot count and the geometry's IFT offset.
- `caps/tri_t`, `caps/tri_t2`: a triangle intersector with one linked triangle function.
- `out/rt/*.bin`: compile-only archives covering instancing, curves, motion, masks and payload.
- `b5-samples/out/ift_*` archives, used to identify callback programs byte for byte.

Terms used below:
- **Low USC heap**: GPU VAs `0x10_xxxx_xxxx` in the process VM.
- **Process heap**: GPU VAs `0x100_xxxx_xxxx`.
- **RT block**: the per-kernel block that root u36:37 points at.

---

### 0. Summary for implementers

1. **The G17G "RT unit" calls back into shader programs.** The B3 buffer group is a
   device-global **dispatch table of callback programs**:
   - the table has 218 entries plus one default entry;
   - each entry points to a small launch stub;
   - each stub starts a program from the RT runtime library.
   These are the hardware-launched "clique" programs: primitive tests, commit, transform, end of
   batch. The register group is present only in RT dispatches. Without it the RT ops run but do
   nothing, which matches the clean side's B3P result. **[P]**
2. **E13's three RT-only low-VA allocations are not RT memory.** They hold the RT runtime
   library: launch stubs, constant blocks and the callback programs. **[C]**
3. **The group-22 tables are constant.** They are identical word for word across three
   configurations: G17S/27.0 (E13), G17X/27.0 (round 2) and G17G/27.3 (r1-rt). Only their VAs
   differ. They also do not change when the pipeline uses an IFT. **[C]** Mesa can reproduce them as
   constant device-global tables. The meaning of most words is still unknown (section B2.1).
4. **The RT block sizing follows an exact formula** (section B2.2). **[C]** Its fields are also
   copied into the command registers 0x1a141, 0x1a0e9 and 0x107a1, and into CDM record word 1.
   **[P]**
5. **Custom intersection functions become rows of the same callback table (round 2).**
   - Each linked intersection function gets one table row of its own: 6 programs for a
     triangle function, 2 for a box function.
   - Those rows sit in a prefix in front of the fixed library part, and the library part moves
     down to make room.
   - Each IFT slot holds VALID plus the row index. **[C]**
   - The library part (218 descriptors) is identical, stub VAs included, on G17X/27.0 and
     G17G/27.3. So the RT runtime library sits at fixed addresses in the low USC heap. **[C]**
6. **Userspace never hands the hardware a base for RT scratch/stack memory.** The RT memory is
   addressed implicitly, by slot (sr 0xea) and by offsets inside a unit-managed space. It is
   backed by the kernel-managed per-process scratch pool, which grows when an RT pipeline runs.
   Userspace supplies only sizes. **[P]**

---

### B2. Metal driver: dispatch setup for RT kernels

#### B2.1 Device-global tables behind the group-22 root words

**Common properties:**
- **Lifetime [C].** All tables are sub-allocations of one 0x20000-byte device-global heap in
  the process heap. They are created before the first pipeline (E13 alloc seq 14-26).
- **Identity [C].** The contents are identical across:
  - intersector, query, instanced, two-AS and no-AS kernels;
  - every grid size, AS size and binding count (E13, 12 captures);
  - two OS versions and three chips (E13 G17S, round-2 G17X, r1-rt G17G);
  - box and triangle IFT pipelines (round 2).
- **Extents [P].** Size upper bounds are the gaps to the next sub-allocation: 0x200, 0x200,
  0x100, 0x200, 0x100, 0x100 and 0x1000 B for u2, u4, u6, u8, u14, u16 and u20 respectively.

**Table contents.** Word offsets are in bytes; unlisted words are zero.

| root word | table layout | conf |
|---|---|---|
| u2:3 | **16-byte memory descriptor D0.** Word +0x00 = kind/format word: low byte 0x19, bits 16-27 = 0xb6d, rest 0. Word +0x04 = 0. Bits 64-99 = target VA >> 4. The target is the first ≤0x100 B sub-allocation of a second device-global heap, and it is zero. | layout C, meaning U |
| u4:5 | **32-byte record D1.** Word +0x00 = 0x19 (the same low byte as D0). Word +0x04: only bit 28 set. Word +0x08 = 0x073c7774. Word +0x0c: only bit 31 set. Word +0x10 = 0. A 64-bit VA sits at +0x14 (only 4-byte aligned); its target is zero memory. | layout C, meaning U |
| u6:7 | All zero. | C |
| u8:9 | One 64-bit word at +0x20: low half 0x60000000, high half 0x0000075b. The same pair also appears in the kernel's constant page in r1-rt. Bits 24-31 of the low half are 0x60, the same value as RT block +0x10 bits 24-31 (B2.2). | values C, meaning U |
| u10:11 | Points into the per-command-buffer driver block, at RT block +0x30. Two 64-bit pointers follow there, each to a device-global 32-bit word: 0x01ab0400 (first) and 0x01ab0300 (second). | C |
| u14:15 | All zero. | C |
| u16:17 | **AS resource table.** 16 B per resource ID, with the AS VA at +0 (ID 1 = BLAS at +0x10, ID 2 = TLAS at +0x20). | C (E13, r1-rt) |
| u20:21 | All zero (up to 0x1000 B). | C |
| u28 | The value 0 in every capture (12 E13 captures and r1-rt). | C |

**Interpretation:**
- D0 and D1 look like descriptor-format memory records. They share low byte 0x19 in word 0
  (a "kind" field?) and each points at a small zero-filled driver buffer. A plausible role is
  RT-unit-private global state (counters or an overflow area). **[U]**
- D0 does not decode sensibly as a G13-era Asahi texture or PBE descriptor: it gives dimension
  9, layout 1 and zero sizes. So it is either a G17-specific format or not a texture. **[U]**
- The two words behind u10 differ only in byte 1 (4 vs 3). They could be two default entries,
  for example "no intersection function" handles for the box and triangle kinds. **[U]** E13's
  guess is the same.
- u28 and RT block +0x00 are optional 64-bit inputs. **They are not the IFT base:** both stay
  0 in every round-2 IFT pipeline (box and triangle). **[C]** What they are for is still
  unknown. **[U]**

**IFT binding (round 2; root words outside the group-22 set) [C].**

| item | layout |
|---|---|
| root u12:13 | **IFT resource table**, a device-global table with 8 B per resource ID. The entry for resource ID n is at +8·n and holds the GPU VA of that IFT's slot array. In the round-2 pipelines the IFT has resource ID 1, at +0x08. In r1-rt, which has no IFT, the table exists but is empty. |
| root u44 (first binding after the AS slot u42) | resource ID of the bound IFT (1 here); u46:47 is the next buffer binding |
| IFT object (size 0x150 for 2 slots, 0x14c for 1 slot) | +0x000…+0x0f7: 31 × 8-byte buffer-binding entries (the functions' buffer table; all one placeholder value here). +0x130: 64-bit VA of the IFT object itself. +0x138: slot count (32-bit). +0x140: slot array, one 32-bit word per slot (below). |
| IFT slot word | bit 31 = VALID; bits 0–30 = **row index into the callback table**, counted from the 0x1a059 base in 128-byte rows. An empty slot is 0. |

The kernel carries this into the ray: B1's part is to find which R1 record write takes the slot
word or the slot-array pointer. **[U]**

**What Mesa needs [P]:**
1. Allocate the seven tables once per device, with the contents above.
2. Relocate the two embedded VAs (D0 bits 64-99, D1 +0x14) to zero-filled buffers of at least
   0x100 B.
3. Build the two-pointer block behind u10.
4. Fill the AS table per command.

This reproduces Metal's state exactly. Whether the RT unit reads anything other than the AS
table is not determinable from static data.

#### B2.2 Per-kernel RT block (u36:37)

The block lives in the per-command-buffer driver buffer. Its contents depend only on the
pipeline. **[C]** (E13 intersector / query / instanced / instanced query; r1-rt; round-2 box
and triangle IFT intersectors, which have exactly the plain intersector's block.)

| offset | field | bits | value / rule | conf |
|---|---|---|---|---|
| +0x00 | OPT64 | 64 | 0 in every capture; fed to group-22 slot (k0, 04, sub 9) | value C, meaning U |
| +0x08 | TOTAL | 32 | total RT memory bytes = BASE + (U + E) × 3072 | C |
| +0x0c | TOTAL2 | 32 | equal to TOTAL in r1-rt | P |
| +0x10 | R | 0-7 | per-ray record parameter: 0x70 without instancing, 0xe8 with instancing; equals `__GPU_LD_MD` word 44 | C |
| +0x10 | INST | 16-23 | 0 without instancing, 1 with instancing | C (4 kinds) |
| +0x10 | S | 24-31 | 0x60 in every kernel | C |
| +0x14 | U | 16-31 | RT units: 40 (intersector), 244 (query), 72 (instanced), 276 (instanced query); equals `__GPU_LD_MD` word 42 | C |
| +0x18 | BASE | 32 | R × 0x6000 + 0x68000: 0x308000 for R = 0x70, 0x5d8000 for R = 0xe8 | C (formula holds for all 4 kinds) |
| +0x28 | UBYTES | 32 | U × 3072 | C |
| +0x2c | E | 32 | extra units: 0, or 8 with instancing | C |
| +0x30, +0x38 | – | 2 × 64 | the two pointers behind u10 (B2.1) | C |

**How R and U move with features (round 2 `__GPU_LD_MD`).** `__GPU_LD_MD` is a tagged
word list:
- An instancing kernel carries one extra flag word just before U, set to 1.
- An IFT payload adds one more entry (value 0x40 for a 64-byte payload) ahead of U and R, which
  moves U to word 44 and R to word 46.
- Always locate U and R relative to the preceding marker word (0x2000000), not by absolute
  index. **[P]**

| kernel feature set (round-2 sample) | instancing flag | U | R | conf |
|---|---|---|---|---|
| plain intersector (s1_base, s1_dyn, s1_inf, s1_tmin1, calltrace_l) | – | 40 | 0x70 | C |
| intersector over curves (s3_curve_isect) | – | 40 | 0x70 | C |
| intersection query over curves (s3_curve_query) | – | 244 | 0x70 | C |
| instanced intersector, with or without triangle_data or a mask (s2_isect_all, s4_mask_const, s4_mask_dyn) | 1 | 72 | 0xe8 | C |
| instanced query, with or without a mask (s2_query_all, s4_query_mask) | 1 | 276 | 0xe8 | C |
| instance plus primitive motion intersector (s3_motion_isect) | 1 | 272 | 0xe8 | C |
| intersector with IFT and a 64-byte payload (pay64_l) | – | 40 | 0x70 | C |

Rules visible in this table:
- R depends only on instancing.
- U depends on the kind: intersector 40, query 244, plus 32 for instancing, plus another 200
  for motion.
- Curves, masks, triangle_data and the payload change neither U nor R.
- E (RT block +0x2c) is 8 for the instanced kinds that were captured (E13). For motion it was
  not captured. **[U]**

**Closed form [C]:** TOTAL = 0x6000·R + 0x68000 + 0xC00·(U + E).

The constants factor through S = 0x60, since 0x6000 = S × 256 and 3072 = S × 32. So
TOTAL = S·32·(8·R + U + E) + 0x68000. Read this as "S × 32 = 3072 ray slots, each with
8·R + U + E bytes of RT state, plus a 416 KiB fixed area". Under that reading a slot holds
936 B for the intersector and 1140 B for the query kernel. **[U]**

**Where the RT block fields go:**

| RT block field | group-22 destination (E13) | command-state destination (r1-rt) | conf |
|---|---|---|---|
| +0x10 (R, INST, S) | slot 1 (k0, 00, sub 3), word 2 | S: reg 0x107a1 bits 16-23 and CDM record word 1 bits 0-7. R: reg 0x1a0e9 | group-22 C; registers P (one HV sample) |
| +0x14 (U) | slot 1, word 3 | – | C |
| +0x28/+0x2c (UBYTES, E) | slot 4 (k1, 84, sub 9; sub 8 when E ≠ 0) | – | C |
| +0x08 (TOTAL) | – | reg 0x1a141 = TOTAL | P |
| +0x08 (TOTAL) | – | reg 0x101d1 bits 0-17 = TOTAL / 4096 + 1 (0x327 for 0x326000), with bit 18 set | U (one sample; the "+1" rule is a guess) |

Notes on the table:
- In S's destinations, 0x60 is visible because non-RT dispatches carry 0xff in 0x107a1 and 0 in
  CDM word 1.
- R's register 0x1a0e9 holds 8 in every non-RT capture.
- Every launch stub in the B3 table also loads the constant 0x6000 = S × 256 into r4
  (section B3.3). So S looks like a device constant, not a per-pipeline choice. **[P]**

#### B2.3 Per-thread RT scratch/stack: sizing and base

**Sizing [C].**
- The compiler emits U (`__GPU_LD_MD` word 42) and R (word 44); the driver derives the RT block
  from them (B2.2).
- Neither value depends on grid size, AS size, binding count or chip (G17S and G17G give the
  same values for the intersector).

**Base:**
- No userspace-visible GPU VA ever names the RT memory. **[P]**
- Evidence: no root word, table, RT block field or RT-specific register in r1-rt points to a
  buffer of TOTAL size or larger. The only RT-specific addresses are the runtime-library heaps
  and the B3 table.
- The shaders address RT state by slot: X = 64·sr 0xea (+ small offsets), or X = hi16(config
  read) × index + 56 in query kernels. These are offsets inside unit-managed space, not VAs.
  **[P]**

**Backing [P].**
- The RT memory comes from the per-process scratch pool. The kernel driver manages that pool:
  2 MiB chunks in the process VM at `0x72_xxxx_xxxx`, recorded in a kernel-maintained page list.
- Differential evidence:
  - The AS build plus RT dispatch (r1-rt) grows the pool from 13 chunks (r1-asplain: AS build
    plus plain kernel) to 41.
  - The private-array kernel (r1-scratch) grows it from 11 (r1-plain) to 60.
  - The matrix kernel (r1-mm) leaves it at 11.
- During the r1-rt kick, pages are returned to the page list. So the pool is drawn from
  dynamically at execution.
- The RT growth of 56 MiB equals 16 × TOTAL rounded up to 512 KiB. That may be how the kernel
  scales the per-pipeline TOTAL. **[U]**
- Pool sizing, the page list and how firmware hands it to the hardware are kernel/firmware
  matters and out of scope.

**Userspace contract [P]:** userspace provides only the size words:
- RT block (B2.2) and group-22 slots 1 and 4;
- reg 0x1a141 = TOTAL;
- reg 0x101d1;
- CDM word 1 and 0x107a1 field = S.

The kernel must back the dispatch with at least TOTAL × (its per-unit multiplier) of scratch
pool. A Linux UAPI therefore needs an "RT memory size" input for compute commands, equivalent to
the private-scratch size input.

**Open:**
- Whether the multiplier is the core count or a fixed 16.
- Whether TOTAL2 (+0x0c) is ever different from TOTAL.
- The 0x101d1 encoding.

---

### B3. Compute command state that enables the RT unit (userspace-visible part)

#### B3.1 Registers present only in RT dispatches

These come from a differential of r1-rt against r1-asplain, r1-plain, r1-scratch and r1-mm. The
lists are per kick; pre and post snapshots are identical.

| reg | RT value | non-RT value | meaning | conf |
|---|---|---|---|---|
| 0x17e1 | 1, first entry of the list | absent | "RT unit used by this kick", start marker. The matrix kick (r1-mm) has the same structure with 0x17f1. | P |
| 0x17d9 | 1, right after 0x140a8 (the last scratch/robustness pointer) and before 0x10099 | absent | second RT marker, placed after the scratch block (r1-mm: 0x17e9 at the same place) | P (placement C; role U) |
| 0x107a1 | bit 24 = 1, bits 16-23 = S (0x60) | bits 16-23 = 0xff, bits 24-25 = 0 | per-kick functional-unit mask (bit 24 = RT, bit 25 = matrix unit per r1-mm) plus an S-dependent 8-bit field | bit 24/25 C (two units); field P |
| 0x0d4a1 | bit 18 set | clear (scratch sets bit 11 instead) | RT enable bit in the shader-config word | P |
| 0x0d479 | 0xe | 0 | unknown RT parameter | U |
| 0x1a0e9 | R (0x70) | 8 | per-ray record parameter (B2.2) | P |
| 0x1a141 | TOTAL (0x326000) | 0 | RT memory size in bytes | P |
| 0x101d1 | bit 18 + TOTAL/4096 + 1 | 0 | RT memory size in pages (B2.2) | U |
| 0x1a059 … 0x1a0c1 | see B3.2 | 0 | callback dispatch table | C/P |
| CDM record word 1, bits 0-7 | S (0x60) | 0 | already known to the clean side | P |

Two further notes:
- 0x101d9 = 0x1c is present in every compute list. On G14X, the Asahi kernel driver writes 0x1c
  to its analogue when an internal (helper) program is used. Here it does not change, so it is
  not RT-specific. **[C]**
- 0x10201/0x10428 = 0x101 and 0x14070 bit 6 are not RT-specific. They also appear in the second
  kick of r1-asplain.

#### B3.2 The buffer group: a callback dispatch table

All three items are 16-byte **program descriptors**: a pointer to a launch stub plus an
attribute word.

**Descriptor format [C].** Field values come from the 219 descriptors in r1-rt.

| bits | field | values / meaning |
|---|---|---|
| 0-63 | STUB | 64-bit GPU VA of a launch stub in the low USC heap; 64-byte aligned |
| 64-95 | – | 0 |
| 96-107 | ATTR | 0x100, 0x150, 0x160, 0x180, 0x1d0 or 0x3d0; low nibble always 0. The value is constant per table block (below). Meaning unknown; it may be the launched program's register or local-memory class. **[U]** |
| 108-126 | – | 0 |
| 127 | VALID | 1 in every table entry. Absent entries are all-zero. |

**Register mapping:**

| reg | content | conf |
|---|---|---|
| 0x1a059 | TABLE_BASE: VA of the table allocation (process heap, 0x8000-byte allocation; nonzero to +0x3500) | C |
| 0x1a061 | 2. Possibly the size of the first region in 64-byte units: base..base+0x80 = one 8-entry row, all zero/invalid in r1-rt. | U |
| 0x1a089 | bits 0-47 = TABLE_BASE + 0x80 (start of the populated table); bits 48-55 = 8 (entries per row?) | address C; the 8 U |
| 0x1a091 | bits 0-29 = 0x3800 = byte size of the populated table (14 blocks × 0x400); bits 30-31 = 1 | size C; flag bits U |
| 0x1a0b9 | STUB of the **default descriptor** (the same stub as the eight entries of block 13) | C |
| 0x1a0c1 | bits 32-43 = the default descriptor's ATTR (0x160); bit 63 (VALID) is clear in the register form | C |

**Table geometry [C].**
- Relative to TABLE_BASE + 0x80, the table is a sequence of 0x400-byte blocks.
- Each block is 8 rows × 8 columns of 16-byte descriptors. Index = block·64 + row·8 + col.
- Populated cells, with ATTR in brackets:

| block | populated | ATTR | launched programs (r1-rt) |
|---|---|---|---|
| 0 | 8 rows × cols 0-5 | 0x3d0 | 0xc00-0x1e00 B each; two exits; R1 reads and writes in groups 00/01/02/05/06/08/09/0c/0d/22 and 80-89; moderate float work. Column 3 is the only column using the 80-89 family. |
| 1 | 8 × cols 0-1 | 0x1d0 | very large (> 32 KiB each), float-dominated (~2400 float ops), few R1 ops |
| 7 | row 0 × cols 0-1 | 0x150 | tiny programs next to the default program |
| 8 | 8 × cols 0-1 | 0x1d0 | medium programs |
| 9 | 8 × cols 0-1 | 0x180 / 0x100 | medium; some stubs use launch-frame extents of 20 words / 20 × 16 B |
| 10 | 8 × cols 0-3 | 0x180, 0x100, 0x180, 0x100 | as block 9 |
| 11 | 8 × cols 0-3 | 0x180 | small to medium |
| 12 | 8 × cols 0-5 | 0x180 | companions of block 0: one per block-0 cell, placed next to that cell's program |
| 13 | row 0 × cols 0-7 | 0x160 | all eight point to the default stub (= 0x1a0b9) |

- The row index (8 values) behaves like a feature bitmask: the number of constant words grows
  with the row. **[P]**
- Columns plausibly index primitive or leaf kinds. **[U]**

**Pipeline rows and table relocation (round 2) [C].**
- The table is one sequence of 128-byte rows, each 8 descriptors of 16 B, counted from
  TABLE_BASE (0x1a059). It has two parts.
- **Pipeline-function prefix.** Every linked intersection function of an RT pipeline gets one
  row of its own. The function's slot word in an IFT holds VALID plus this row number.
  - **Triangle function**: 6 descriptors (columns 0–5), ATTR 0x3d0. That is the shape of
    library block 0.
  - **Bounding-box function**: 2 descriptors (columns 0–1), ATTR 0x1d0. That is the shape of
    library blocks 1 and 8.
  - The descriptors' STUBs and programs live in the pipeline's own USC heap, not in the
    library heap.
  - Column c launches the function's c-th compiled callback program. The archive of the same
    pipeline holds exactly 6 (triangle) or 2 (box) callback programs besides the kernel; they
    were matched byte for byte (b5-samples `ift_tri_l`, `ift_box_plain_l`, `ift_box_ids_l`,
    `ift_box_two_l`).
- **Rows are allocated per linked function, not per IFT slot.** The two box functions occupy
  rows 3 and 4 in all eight box variants, including those where only one function, or none,
  was placed in the IFT and those with IFT offset 1. Only the IFT slot words change, for
  example rows 3 and 4 in slots 0 and 1, or swapped. Stub placement follows the order of the
  function-handle requests and does not matter.
- **Rows 0 up to the first function row are empty.** Box: rows 0–2 empty, rows 3–4 used.
  Triangle: rows 0–1 empty, row 2 used. r1-rt: row 0 only, empty. The rule that picks the
  first pipeline row is unknown. **[U]**
- **Library part.** The 14 × 0x400 library blocks (218 descriptors plus the 8 default
  entries) follow directly after the prefix: at row 1 in r1-rt, row 3 in the triangle IFT run,
  row 5 in the box IFT run. Their content is identical in all three, stub VAs included. The
  library start therefore moves, while library descriptor contents and the library code
  addresses are fixed.
- **Register consequence [P].**
  - 0x1a089 (bits 0–47) is the library start = TABLE_BASE + (prefix rows) × 128. That is
    +0x80 in r1-rt, and would be +0x180 / +0x280 in the round-2 runs.
  - 0x1a091's 0x3800 is the fixed library size.
  - IFT slot rows are taken from TABLE_BASE. Built-in cells are taken from the library start.
  - 0x1a061 = 2 with a 1-row prefix in r1-rt is consistent with "prefix rows + 1", but there
    is no second register sample. **[U]**
- **Block identity, now partly pinned down [P].**
  - Block 0 is the built-in triangle-leaf set: 8 variants × 6 programs, the same shape as a
    custom triangle function.
  - Blocks 1 and 8 are built-in two-program sets with the custom-box shape (8 variants each).
  - Block 1's very large float-heavy programs would fit built-in curve intersection. Metal's
    four curve bases × two curve types give 8 rows. **[U]**

**What the programs are [P].**
- The RT runtime library shipped with the driver exports the building blocks of
  hardware-launched "clique" programs:
  - clique_{transform_and_commit, temporal_split, time_split, interpolated_box_test,
    coarse_curve_test, pop_commit_end};
  - ria_clique_end;
  - triangle, bounding-box and curve tests;
  - serial and parallel commit per primitive kind;
  - commit_parallel_miss and early termination;
  - "rtu_disabled" / "rtt_disabled" variants.
- The table programs read and write the same RT records as the user kernel, through the R1 RT
  ops. None of them runs a step loop, which only the user kernel does. They end with the RT join
  sync.
- So the table is the **RT unit's callback table**: when traversal needs shader work, the unit
  launches SIMD groups ("cliques") of rays into the descriptor that the block, row and column
  select. Examples of such work are leaf or primitive tests, instance transform, motion split,
  commit, miss and end of batch.
- The exact mapping of each block to a library function is **[U]**. Plausibly, block 1 (huge,
  float-heavy) holds curve tests and block 0 holds triangle/box leaf processing.

**Sizes and lifetime [C].**
- The table and all launched code are device-global (one set per process).
- They are created at the first RT dispatch, in four low-USC-heap allocations:
  - 0x40000, 0x100000 and 0x400000 bytes (E13's "three RT-only allocations"; the 4 MiB one is
    only 0x27400 B used in r1-rt);
  - part of the pre-existing 64 KiB heap at the low USC base;
  - plus the 0x8000-byte table in the process heap.
- They are the same for every kernel kind (E13 allocation sizes).

#### B3.3 The launch stub (program behind each descriptor) and the default program

**Stub structure [C].**
- Every descriptor's STUB is a launch program of the same structure as Mesa's compact G17G
  compute launch program (`agx_apple9_launch.c`), with two RT-specific additions (steps 2 and 3).
- In order:
  1. **Constant-block address.** Two literals form a 64-bit pointer to the target program's
     constant block, low USC base + offset. A constant r4 = 0x6000 (= S × 256) is also loaded.
  2. **RT handle fetch.** One RT read: R1 read form, group 0x02 (per-thread state), word k = 1,
     sub-selector 8, address register r0 (as set at launch). It returns a **2-word handle** that
     goes to uniforms u0:u1 of the launched program.
  3. **Constant preload.** 4 to 36 32-bit words of the constant block are loaded and become
     uniforms u2 … u(N+1).
  4. **Launch words.** launch_alloc (compact compute, no threadgroup memory), then launch_target
     (direct 48-bit, 64-byte-aligned address of the program body), then launch_frame.
     - launch_target bits 19-20 take the values 1, 2 or 3. Mesa uses 0 for compute and 3 for
       fragment. Here they look like a launch class, constant per table cell. **[U]**
     - launch_frame: publications 0; extents 0, or 20 words / 20 × 16 B for some block 9/10
       programs. These are the callback program's own private scratch, not RT memory.
  5. **Fixed tail.** r1 = 0, r3 = 0x00540001, r0 = 0x200 (added to r1), r1 = 0x100, and one
     8-byte op whose form is not in AGX4.xml. Then the argument-word moves (handle → u0:u1,
     constants → u2…), sometimes another unidentified 8-byte op, and halt.
     - The literal 0x00540001 matches the 0x54 pattern of reg 0x1a440 and of the RT-op literals
       in the launched programs. **[U]**
     - The tail's role is unknown. Plausibly it sets the initial lane and batch registers of
       the launched SIMD group. **[U]**

**Stubs of pipeline-function rows (round 2) [C].** Same structure, with three differences:
- The constant block is in the process heap. The pointer's high literal is the process-heap
  high word, not the low-USC one.
- The launch target is in the pipeline's USC heap.
- The fixed-tail literal loaded into r0 is 0x400 instead of the library's 0x200.

The launch-target class field (bits 19–20) is 3 for every function row, triangle and box
alike. Launch frames have zero extents.

**Default program (0x1a0b9 → stub → body) [P].** A functional description of the body:
1. Read sr 0xe8, the lane or clique slot.
2. Read the clique status from RT group 0x09. If no lane is active, skip to the end.
3. Per active lane:
   - read the ray record word from group 0x01;
   - issue the config read (group 0x22, the (k0, c0, sub 0) read with ext bit 117), the same
     read the user query kernels issue;
   - compute the per-thread record address as hi16(config) × index + constant;
   - read per-thread state from group 0x02;
   - write back two group-0x02 state words (k = 4, sub 1), one of them derived from the constant
     0x6000.
4. Store a per-lane value (sr 0xe8 × 0x200 + 0xc0) to a uniform.
5. Issue the RT join sync and halt.

Net effect: a "nothing to do / accept nothing" handler. It marks each ray of the batch as
handled without committing a candidate and returns the batch to the RT unit. The default is
used for unpopulated or neutral table cells.

#### B3.4 Consequence for Mesa (functional)

Native hardware ray queries on G17G need, on top of the group-22 prologue:
1. the RT-only command registers of B3.1;
2. a populated callback table (B3.2) whose programs implement the clique protocol. These are
   Apple-compiled from the runtime library, so Mesa must supply its own programs with the same
   contract:
   - u0:u1 = handle from the group-02 read;
   - u2… = constants;
   - read and write RT records through R1 ops;
   - finish with the join sync.

A minimal first experiment: fill every cell with a Mesa-written default-style handler, plus a
Mesa triangle-test handler in the cells a triangle-only intersector uses. The cells used by a
triangle-only intersector are not determinable from these captures (see the open points).
**[P]**

For VK_KHR ray tracing pipelines and custom intersection, the round-2 layout carries over
directly. **[P]**
1. Give each intersection or any-hit group a prefix row: 6 programs for triangle, 2 for AABB.
2. Put the library part after the prefix and point 0x1a089 at it.
3. Write SBT/IFT-equivalent slot words as VALID plus the row index.
4. Publish the slot array through a root resource table, as u12:13 does.

---

### Open / not determinable from available evidence

1. Meaning of most words in D0, D1, the u8 table and the u10 words. Whether the RT unit
   dereferences D0/D1 (B2.1).
2. Uses of u28 and RT block +0x00. They are not IFT (round 2: 0 with IFT). Still untested:
   visible functions inside RT, and curves in an HV or dump capture.
3. Semantics of R, S and the 0x68000 constant. The slot interpretation of B2.2 is a guess.
4. Encoding of 0x101d1, meaning of 0x0d479 = 0xe, roles of 0x17e1 and 0x17d9 beyond "RT used"
   markers.
5. Meaning of 0x1a061 = 2, 0x1a089 bits 48-55 = 8 and 0x1a091 bits 30-31. 0x1a089 = library
   start and 0x1a091 = library size are now P; the register values for a prefix longer than 1
   row are unobserved.
6. ATTR semantics (now known to be tied to row shape: 0x3d0 for 6-column triangle sets, 0x1d0
   for 2-column box sets), launch_target bits 19-20 in stubs, the stub tail ops, and how the
   first pipeline row is chosen.
7. Which library cells the hardware selects for a given ray, AS and pipeline (block/row/column
   semantics beyond block 0 = triangle). What each of the 6 triangle columns and 2 box columns
   does.
8. RT-memory pool multiplier (kernel side) and whether TOTAL2 can differ from TOTAL.

### Captures and samples that would settle them

All data captures below use the public Metal API with our own MSL; no program memory beyond
the B3 table needs reading.

- **HV witnesses (same tooling as r1-*), one kick each.** For each, diff the B3.1 registers, the
  RT block, the B3 table contents and the 0x72 pool chunk count:
  - (a) intersection_query kernel;
  - (b) instanced intersector (expect 0x1a0e9 = 0xe8, TOTAL = 0x614000);
  - (c) instanced query;
  - (d) intersector with `intersection_function_table` and a custom bounding-box function;
  - (e) intersector over curve geometry;
  - (f) intersector with motion (primitive motion keyframes).
  These settle items 2, 3, 4, 7 and 8.
- **Two RT pipelines with different TOTAL in one command buffer.** Settles whether 0x1a141 and
  0x101d1 are per dispatch, and how the pool grows.
- **An HV witness of a box-IFT pipeline (round-2 box_pi) on the Air.** Its register list
  would confirm that 0x1a089 = TABLE_BASE + 0x280 and show what 0x1a061 becomes. This is the
  single most useful extra capture.
- **Host dumps (round-2 style).** One pipeline with 3 box functions plus 1 triangle function
  would show row allocation and alignment. A program that creates two IFT pipelines would show
  whether prefixes from several pipelines coexist.
- **The same r1-rt run twice in fresh processes.** Settles which table VAs are stable and whether
  the table content (STUB offsets, ATTR) is invariant.
- **To map cells to work, one of:**
  - a capture taken mid-execution, or after a kernel whose rays all miss versus one whose rays
    all hit;
  - the B1 instrumentation, if it can log the stub entered.
  This settles item 7.
- **Host compile-only (tainted side can build on the M5 host).** Rebuild `e13.metal`'s e_i0 with
  a `[[intersection(bounding_box)]]` function table bound, and with `curves` and
  `primitive_motion` intersector tags. Compare `__GPU_LD_MD` words 40-44 and the RT block fields
  read through the clean side's cap.sh / e13roots.py. This settles how R and E move with
  features.

---

## B4. Acceleration-structure format: remaining bits

Labels: **[C]** confirmed by several independent samples or variants, **[P]** probable (one source
or one inference step), **[U]** unknown or a guess.

Offsets are from the AS base (the root B node) unless they are given as leaf offsets. "Leaf +n" is
measured from the first byte of a leaf record, which is the leaf header word.

### Evidence used

- **Clean-side dumps** (macOS 27.0, G17S): `rt-re/dumps/*`, `caps/inst_variants.txt` (the resource
  ID of each AS), and `caps/usage_n64.txt`. Pairs that differ in one parameter: n4/mm4 (MinimizeMemory),
  u0/u32 (MinimizeMemory at 64 triangles), u0/u1 (Refit), n4/v_pdata (primitive data),
  i_opaque0/i1 (opacity), i2/i_nblas2 (BLAS identity), n1..n1024 (size), b1..b8 (boxes).
- **G17G HV captures** (macOS 27.3): `r1-asplain` and `r1-rt`. Both post snapshots contain the same
  Metal-built 1-triangle non-opaque BLAS. Its format matches 27.0/G17S field for field.
- **G17G GPU helper library `raytracing_runtime_ria3.metallib`** (provided). It holds the shader-side
  RT runtime: per-leaf-type triangle, box and curve tests, commit, the `intersection_query` getters,
  and the instance-AS getters. This code runs *after* the hardware hands the shader a leaf, so it
  shows exactly which leaf and header fields shader code reads, and with which masks. It has no
  B-node or A-node decoding, so node bits stay hardware-only and can be judged only from dumps.
  Below it is cited as "RT runtime: function name".
- **Round-2 Metal dumps** (own-process `rtprobe --out`, macOS 27.0, `r2-samples/rtcaps3/rtcaps/`):
  n4 / n4_pv (one vertex moved off the A-node grid) / n4_nonop; mm4 / mm_nonop / mm_pair / mm_geom
  (two geometries, IFT offset 5) / mm_g300 (600 triangles in 300 geometries) / mm_64k (65536
  triangles); box_nonop / box_pdata; t1 / t1_pdata / t1_pvVcC (nine runs, each moving one coordinate
  of one vertex of a 1-triangle BLAS). Each differs from its baseline in one parameter. mm_300k
  could not be placed (28 MB heap).
- The clean side's encoder (`agx_rt.h`, `rt.cl` in the RT WIP) was checked against all of the above.
  Discrepancies are in B4.9.

---------------------------------------------------------------------------------------------------

### B4.1 Low byte of B-node header chunk H7

| H7 bits | Meaning | Conf. | Evidence |
|---|---|---|---|
| [5:0] | Child count code: `nleaf<<3 \| ninner`. 0x3f means 8 leaf children, 0x00 means 8 inner children. | [C] | Clean side (closed), re-checked on every node of n1..n1024, u*, v*, b*, i* |
| 6 | **A nodes present.** Set exactly when H0[3:1] (leaves per A node) is non-zero. | [C] | Holds in every node of every dump. The two n1024 nodes that have quad leaves but **no** A nodes (H0[3:1]=0, see B4.2) have bit 6 = 0, which breaks the earlier "triangle leaves" reading. Boxes, instances and inner-only nodes: 0. MinimizeMemory nodes (they have A nodes): 1. Single-triangle node: 1. |
| 7 | Written by Metal exactly when **all** of these hold: the node has A nodes; every leaf header has class 0x08 (opaque); and the AS was built **without** MinimizeMemory usage. A-node exactness plays **no** role. | [C] for the rule over every Metal dump; [U] for what the bit means | Round 2: n4_pv has a vertex that the A-node grid cannot represent, and bit 7 stays set. n4 and n4_pv differ only in one B-node child box and the moved fp32 vertex; the A node is identical, because floor quantization maps the moved vertex to the same grid value. n4_nonop clears it. mm_pair: a MinimizeMemory-usage build that falls back to inline opaque quads still has bit 7 clear. Round 1: every opaque default-usage node with A nodes has it set; non-opaque (i_opaque0, v_opaque0, 27.3 asplain), MM (mm4, u32) and nodes without A nodes have it clear. |

Function of bit 7: no traversal effect has been observed (clean-side flip tests: closest hit,
any-hit, cull modes, A-node bypass). No shader code reads it, so the meaning is **[U]**.

A clean-side remark conflicts with the rule. They report bit 7 clear for large *random* opaque
triangles. The same remark notes that those scenes use A-node format 8 and non-zero A-node bytes
10..13, so "format-6 A nodes only" may be a fourth condition **[U]**. A Metal dump of such a scene
would settle it (no tainted sample is needed).

**Encoder rule:** writing 0 is safe **[C]** (the clean-side encoder writes 0 and matches Metal on
every validation scene). Writing 1 under the rule above reproduces Metal byte for byte. Whether that
has any hardware effect is left for experimentation (flip test, below).

Bit 6 has no observable effect when flipped (clean side), so the hardware probably uses H0[3:1].
Still write it as specified **[P]**.

---------------------------------------------------------------------------------------------------

### B4.2 Where the A-node array and leaf array start (and H0[7:0])

**Block layout [C]** (the clean side's result, re-confirmed on 83 nodes of n1024, and on v_pdata,
mm4 and u32). A node's block starts at `H5:H6 × 64` and is contiguous:

| Part | Start | Size |
|---|---|---|
| A nodes | block | `numA × 64`, with `numA = ceil(L / qpa)`. L = sum of the leaf counts of all leaf children (ref field). qpa = H0[3:1]. `numA = 0` when qpa = 0. |
| Inner B nodes | block + numA·64 | `ninner × 64`. Inner child k is at block + (numA + k)·64. |
| Leaf array | block + (numA + ninner)·64 | `L × stride`, where the H0[7:5] code (below) sets the stride. MinimizeMemory nodes have one leaf block instead (B4.3). |

Leaf j (from the child ref field) is A node `j / qpa`, slot `j mod qpa`, and leaf record
`leafbase + j × stride` **[C]**. No other base pointer exists. The A-node and leaf bases follow
entirely from H5:H6, H0, H7[5:0] and the refs.

**H0[7:0] in nodes that have leaf children:**

| Bits | Meaning | Conf. | Evidence |
|---|---|---|---|
| [7:5] | **Leaf record stride code**: 100 = 48 B (boxes, plain single triangle); 101 = 64 B (quad pairs, and a single triangle with primitive data); 110 = 96 B (quad pairs with primitive data); 111 = 128 B (instances); 000 = MinimizeMemory headered block (4-byte token stride); 001 = MinimizeMemory headerless block (8-byte record stride) | [C] for 100/101/111/000/001; [P] for 110 | b*, box_nonop, box_pdata, n1, t1 (100); n*, t1_pdata (101); i* TLAS (111); mm4, mm_nonop, u32, mm_64k (000); mm_geom, mm_g300 (001). v_pdata is the only sample of 110 (leaves 96 B apart). |
| 4 | Never set by Metal. The clean side found that flipping it breaks traversal. | [U] | — |
| [3:1] | Leaves per A node (1..4). 0 = no A nodes. | [C] | Includes the two n1024 quad nodes with 0 |
| 0 | 1 for instance leaves (Metal TLAS 0xe1) | [C] | i* |

H0[7:0] is ignored in nodes that have only inner children (clean side) **[C]**.

The stride code does **not** identify the leaf type. A single triangle with primitive data (56 B)
uses the 64-B code, the same code as a quad (t1_pdata: H0 = 101 with qpa 1). The leaf header byte
tells them apart: class 0x08 with form 000 for the single triangle, form 010 (0x48) for the quad
(B4.4) **[C]**.

Quad leaves with no A nodes (H0 = 101, qpa 0, H7 bit 6 = 0) are a legal form that Metal itself
emits. Its hardware traversal works, since the Metal-built n1024 traces correctly **[C]**. An encoder
may skip A nodes for a node; whether that costs speed is not measured.

---------------------------------------------------------------------------------------------------

### B4.3 MinimizeMemory leaf and node forms

**Node** **[C]** (mm4, mm_nonop, mm_geom, mm_g300, mm_64k, u32 against n4, u0):
- B nodes are unchanged. A-node quantization and child bytes are identical to the non-MM build of
  the same geometry.
- H0[7:5] = 000 (headered block) or 001 (headerless block). H0[3:1] = qpa as usual.
- H7 bit 6 = 1, bit 7 = 0.
- H7[15:8] = the common leaf header byte when all leaves have the same header word: 0xa8 opaque,
  0xb0 non-opaque (mm_nonop). Otherwise it is the form bits plus 0x1f (mm_geom, mm_g300: 0x9f).
- Each MM node has one **leaf block**, 64-B aligned, at the normal leaf-array position (after the A
  nodes and inner nodes). It holds all of the node's leaves (at most 16).

**MM A nodes: bytes 10..15** **[C]** layout, **[U]** meaning:

| A-node byte | Field |
|---|---|
| 10 | 0 |
| 11 | 0x3f in every MM A node (mm4, mm_nonop, mm_geom, mm_g300, mm_64k, u32) |
| 12..15 | u32 V. V = (X << s) \| (2^s − 1) with s = 1 or 2: the low s bits are all ones (mm4, mm_g300, u32: s = 2; mm_geom, mm_64k: s = 1). X increases by exactly 1 from one A node to the next within a node block (mm_g300, mm_64k, u32). |

What X counts, and what selects s, is not determined: it does not match the A-node index, the A-node
address, or the leaf-block address. No shader code reads these bytes. Non-MM builds write 0 here.
MM-usage builds that fall back to inline quads leave them unwritten or stale (mm_pair; the mm_g300
fallback nodes). Whether the hardware needs V is left for experimentation (poke test, B4.10).

**Choice of form** **[C]** for the observed cases, **[P]** as a general rule:

| Situation | Metal's leaf form |
|---|---|
| All leaves of the node have the same leaf header word (same opacity class and IFT offset). This includes mm4, mm_nonop and every one of mm_64k's 4096 leaf nodes. | Headered block (000) |
| Leaves of the node have different header words: different geometries, hence different IFT offsets (mm_geom, and every MM node of mm_g300) | Headerless block (001) |
| Any leaf of the node has a geometry index above 255 | Inline quads (101), with A nodes. mm_g300: all nodes holding geometries 252..299 fall back. The first fallback node mixes geometries 252..256; every node with geometries ≤ 251 stays MM. |
| Triangle pairing requested (`--pair 1`) | Inline paired quads (101), even in an MM-usage AS (mm_pair: H0 = 101 with qpa 2, prim words 0/1 and 2/3, header +0x44 still the MM value) |

Primitive count does not trigger the headerless form: mm_64k (65536 triangles, one geometry) uses
only headered blocks. Primitive indices are per geometry (mm_g300: 0..1 in each geometry), so the
18-bit field overflows only above 262144 triangles in **one** geometry. Testing that needs at least
262145 triangles in one geometry, an AS of about 25 MB at the mm_64k density (95 B per triangle).
mm_300k failed to place a 28 MB heap, so try `--ntri 262200 --usage 32`. By analogy with the
geometry case, Metal will most likely fall back to inline quads **[U]**.

**Headered leaf block** (shader decode: RT runtime `agx.triangle_test` form 5,
`get_candidate_primitive_id`, `get_candidate_geometry_id`):

| Block offset | Field | Conf. |
|---|---|---|
| +0 | Leaf header word (B4.4): [4:0] class (0x08 opaque, 0x10 non-opaque), [7:5] = 101, [31:8] geometry IFT offset | [C] (mm4/mm_nonop differ only here and in H7[15:8]) |
| +4 + 8·i | Record i, word **h** | [C] |
| +8 + 8·i | Record i, word **e** | [C] |
| +4 + 8·n | Vertex pool: packed fp32 (x, y, z) triplets, 12 B each, up to 64 vertices | [C] |

**Headerless leaf block** **[C]** (mm_geom, mm_g300; shader decode: RT runtime `agx.triangle_test`
form 4):

| Block offset | Field |
|---|---|
| +8·i | Record i, word **W**: that leaf's own header word. [4:0] class, [7:5] = 100 (low byte 0x88 for opaque), [31:8] the leaf's geometry IFT offset (mm_geom: 5 and 6) |
| +4 + 8·i | Record i, word **h** |
| +8·n + 4·i | Word **e** of record i, in an array after all records |
| +12·n | Vertex pool (as above) |

`n` = number of records = h[27:24] + 1. Every record of a block carries the same n.

Word h (both forms) **[C]**:

| Bits | Field |
|---|---|
| [5:0] | v0 index into the vertex pool |
| [11:6] | v1 index |
| [17:12] | v2 index |
| [23:18] | v3 index (v3 = v2 for a lone triangle) |
| [27:24] | n − 1 |
| 28 | Bit 3 of the record index: 1 for records 8..15 and 0 for 0..7, in **both** forms (mm_64k, mm_g300). Only the headerless decode uses it. |
| [31:29] | Low 3 bits of the triangle-B primitive delta |

Word e (both forms):

| Bits | Field | Conf. |
|---|---|---|
| [1:0] | Rotation of triangle A (same meaning as quad prim-ID bits [31:30]) | [P] (always 0 in Metal output) |
| [3:2] | Rotation of triangle B | [P] (always 0) |
| [5:4] | High part of the triangle-B primitive delta | [C] value 2 |
| [23:6] | Primitive index of triangle A, local to its geometry (18 bits) | [C] |
| [31:24] | Geometry index (8 bits; mm_geom 0/1, mm_g300 0..251) | [C] |

- Triangle A = (v0, v1, v2), triangle B = (v2, v1, v3) **[C]**.
- Primitive of triangle B = primitive A + (8·e[5:4] + h[31:29] − 16). Metal never emits a real pair
  in an MM block: it switches to inline quads instead (table above). Every MM record in all six MM
  dumps therefore has e[5:4] = 2, h[31:29] = 0 (delta 0) and e[3:0] = 0. The pair encoding exists
  only in the shader decoder **[P]**. An encoder should emit lone triangles only, as Metal does.
- **Leaf token** for leaf j: headered = block + 4·j (the shader clears the low 6 bits and takes j
  from bits [5:2]); headerless = block + 8·j (j from bits [5:3] plus 8·h[28]) **[C]** from the
  decoders and the H0 stride codes 000 and 001.
- Metal's pool order is all v0s, then all v1s, then all v2s, deduplicated. Any order works as long
  as the indices match **[P]**.

**Header and trailer for MM** **[C]**:
- Header +0x44 bit 27 is clear (it is set in other builds), including MM builds that fall back to
  inline quads.
- Header u32 +0xa4 and u64 +0xa8 give a count and the offset of an MM-only trailer table (small
  integers and 16-bit pairs). Its size scales with the tree: mm_64k count 0x11256.
- No shader code reads the trailer, and the clean side's trailer pokes show the hardware does not
  either. It is builder-private and can be omitted **[P]**.

---------------------------------------------------------------------------------------------------

### B4.4 TLAS record +0x00 (0x1a): the leaf header word

Every leaf record starts with a 32-bit **leaf header word**. The instance record's 0x1a is that word
for the instance class.

| Bits | Field | Conf. | Evidence |
|---|---|---|---|
| [4:0] | **Leaf class**: 0x08 opaque triangle geometry; 0x10 non-opaque triangle geometry; 0x18 procedural box; 0x1a instance. Curves use 0x09 for opaque. | [C] 0x08/0x10 meaning; [P] the code table | RT runtime: every triangle form (single, pair, MM, motion) treats the geometry as opaque exactly when [4:0] == 0x08, otherwise it applies the ray/instance force flags. The curve test compares against 0x09. 0x18/0x1a are the only values Metal writes for box and instance leaves. |
| [7:5] | **Leaf form**: 000 single triangle, box or instance; 010 quad pair (0x40); 100 MM headerless record (0x80); 101 MM headered block (0xa0) | [C] observed values; [P] meaning | Never read by shader code, so a hardware-side field. |
| [31:8] | Geometry intersection-function-table (hit group) offset | [C] | RT runtime box and triangle tests: header >> 8 gives the hit-function base. The clean side moved it with `--gifto`. Instance records keep their own offset in +0x08[31:4] instead (B4.8). |

For the instance record:
- [4:0] = 0x1a and the other bits are 0 **[C]**.
- No shader code reads it, and the clean side's pokes show traversal ignores it for opaque closest hit.
- It must equal the parent node's H7[15:8] (0x1a). The hardware checks the class codes in H7[15:8]:
  invalid combinations such as 0x58, 0x07 and 0x0f abort traversal (clean side).
- **Encoder rule:** write 0x1a in the record and 0x1a in H7[15:8] **[C]**.

**Leaf class byte in H7[15:8]** (clean-side open question 3):
- It is the low byte of the leaf header word when all leaves of the node agree. Otherwise it is
  0x1f, OR'd with the agreeing form bits (for example 0x5f for quads that mix opacity). An empty node
  gets 0x1f **[C]**.
- It is not an opacity summary that culling uses. Opacity comes from each leaf's [4:0] in the shader
  (above, and the clean-side flip tests) **[C]**.
- Since invalid class/form combinations abort traversal, it is most likely the hardware's view of the
  leaf type, for the A-node pretest and the token it returns **[P]**.

---------------------------------------------------------------------------------------------------

### B4.5 Header +0xb0, and the rest of the header

**+0xb0 (u32) = the resource ID (the `gpuResourceID` / shader handle value) of this AS itself
[C].** Evidence: in i_nblas2 the IDs are 1, 2 and 3 (inst_variants.txt), and +0xb0 is 1 in BLAS 0,
2 in BLAS 1 and 3 in the TLAS. In i1 the TLAS has ID 2 and +0xb0 = 2. Every lone BLAS has 1. It does
not encode a transform class or a level count. The earlier "2 = translation-only, 3 = rotated" came
from the ID order in the probe. Neither shader code nor traversal reads it. **Encoder: any value.**
Writing 0 is fine, or a driver-chosen ID if the driver wants Metal parity.

**Header from +0x40, Metal layout** (the 64-bit fields replace the earlier "six copies of the
trailer offset"):

| Offset | Type | Meaning | Read by | Conf. |
|---|---|---|---|---|
| +0x40 | u32 | Kind flags: bit 31 TLAS, bit 29 quad-pair leaves (LeafType 2, set for MM too), low bits constant | nothing observed | [C] values |
| +0x44 | u32 | Bit 27 = inline fp32 leaves (clear for MinimizeMemory); bit 26 = refit allowed (usage Refit) | nothing observed | [C] (u1, rf, mm4, u32) |
| +0x48 | u32 | Bytes in use (compacted size) | builder/copies | [C] (clean side) |
| +0x50 | f32[6] | Root AABB | traversal and RT runtime `agx.intersect.ray` | [C] |
| +0x68 | u64 | Offset of the **data section**: TLAS = forward-transform table; BLAS = primitive-data area if any, otherwise equal to +0x70 | builder | [C] (i1, i2, v_pdata) |
| +0x70 | u64 | Offset of the **AS metadata block** (table below) | RT runtime (motion rays only) | [C] |
| +0x78 | u64 | End of the instance index table | RT runtime `get_instance_count` | [C] |
| +0x80 | u64 | Start of the instance index table. Instance count = (end − start) / 16. BLAS: start = end. | RT runtime | [C] |
| +0x88 | u64 | Equal to +0x68 in every dump | ? | [U] |
| +0x90 | u64 | GPU VA of this AS (patched by copies) | builder/copies | [C] (clean side) |
| +0x98 | u64 | Equal to +0x68 in every dump | ? | [U] |
| +0xa0 | u32 | 1 | ? | [U] |
| +0xa4 | u32 | MinimizeMemory: entry count of the MM trailer; otherwise 0 | builder | [P] |
| +0xa8 | u64 | MinimizeMemory: offset of the MM trailer; otherwise 0 | builder | [P] |
| +0xb0 | u32 | Own resource ID | — | [C] |
| +0xb8 | f32 | Build cost estimate (varies with the tree) | — | [U] |
| +0xbc | u32 | Constant 0x01000000 (version) | — | [U] |

**Instance index table entry** (16 B per instance, in instance-index order):

| Word | Meaning | Conf. | Evidence |
|---|---|---|---|
| 0 | Byte offset from the AS base to the instance record + 4 | [C] | Dumps i1, i2, i_nblas2 |
| 1 | 0 | [C] | Dumps |
| 2 | **Resource ID of the instance's AS** (the earlier "transform class 1/2" reading was wrong) | [C] | RT runtime `get_primitive_acceleration_structure` and `get_instance_acceleration_structure` return this word as the AS handle. i_nblas2 holds IDs 1 and 2. |
| 3 | 0 | [C] | Dumps |

**AS metadata block** (at +0x70; 76 B; field layout from the runtime's type information, values
from the dumps):

| Offset | Meaning | Conf. |
|---|---|---|
| +0 | Leaf record count (quads, boxes or instances; pair2 = 1) | [C] |
| +4 | Primitive count (pair2 = 2; TLAS 0) | [C] |
| +8 | 0 | — |
| +12 | Instance count (TLAS), otherwise 0 | [C] |
| +16 | B-node count (n1024: 83, which equals the node walk) | [C] |
| +20 | Tree levels (depth + 1) | [C] |
| +24 | Geometry count (v_ngeom2: 2) | [C] |
| +28 | TLAS: instance count again; BLAS: 0 | [P] |
| +32 | Motion keyframe count (1 when static) | [C] (read by the runtime when a ray uses motion) |
| +40 | u64: primitive-data element stride (v_pdata: 16), otherwise 0 | [C] |
| +48, +52 | f32 motion start and end time (0, 1) | [C] (read for motion) |
| +56, +60 | 0 (motion border modes, presumably) | [U] |
| +64 | LeafType: 0 single triangle, 2 quad pairs (also MM), 4 boxes, 8 instances | [C] |
| +68 | TreeType: 1 primitive AS, 0 instance AS | [C] |
| +72 | Byte flag, 0 | [U] |

Neither the traversal hardware nor the non-motion shader paths read anything from +0x68 to +0xbc
**[C]** (clean-side pokes plus the RT runtime). For Vulkan, only the root AABB (and +0x90 for
copies) matters. Fill in the rest only for Metal-compatible tooling.

The RT runtime gets an AS's VA from the per-ID 16-B resource-table entry with the low 10 bits
masked. This assumes **1 KiB-aligned AS bases [P]** (Metal's heap alignment is also 1024). This
matters only if Mesa reproduces that table (cross-reference B2).

---------------------------------------------------------------------------------------------------

### B4.6 "Bit 31 at +0x20": the box leaf

+0x20 of an *instance* record is a float of the world-to-object matrix (column 1, y), so the
question can only be about the **box (bounding-box) leaf**, where the clean notes report bit 30 of
+0x1c and bit 31 of +0x20.

Complete box leaf (48 B). Shader decode: RT runtime `agx.bounding_box_test`, the commit code and the
candidate getters.

| Leaf offset | Field | Conf. |
|---|---|---|
| +0x00 | Leaf header: class 0x18, [31:8] intersection-function-table offset | [C] |
| +0x04 | f32 min x, y, z | [C] |
| +0x10 | f32 max x, y, z | [C] |
| +0x1c [29:0] | Geometry index | [C] |
| +0x1c bit 30 | Not read by any shader code. Metal's value does not follow any build parameter: set on all leaves of b1..b3, box_pdata and box_nonop; only on leaves 2, 4, 6 of b8. Builder residue; write 0. | [P] |
| +0x1c bit 31 | **Geometry is opaque.** Set: the candidate is opaque unless the ray or instance forces non-opaque. Clear: it is non-opaque unless forced opaque. This feeds `is_candidate_non_opaque_bounding_box` and the cull-opaque/cull-non-opaque ray flags. | [C] (box_nonop against b2: clear on every leaf, and the only other change is in the don't-care bits 30/31 below; every opaque box dump has it set; runtime code) |
| +0x20 [29:0] | Primitive index | [C] |
| +0x20 bit 30 | **Has primitive data.** The u64 at +0x28 is then present (B4.7). | [C] (box_pdata: set on both leaves, and the offsets resolve to elements 0 and 1; runtime code) |
| +0x20 bit 31 | Not read by any shader code. Set in b1..b3 and box_pdata, clear in b8 and box_nonop. Builder residue; write 0. | [P] |
| +0x24..+0x2f | Unused without primitive data (Metal leaves build scratch). With primitive data, +0x28 holds the u64 offset. | [C]/[P] |

The box leaf class stays 0x18 for non-opaque boxes (box_nonop H7[15:8] = 0x18). For boxes, opacity
lives only in +0x1c bit 31 **[C]**. With primitive data the record stays 48 B and the stride code
stays 100 (box_pdata) **[C]**.

---------------------------------------------------------------------------------------------------

### B4.7 Other clean-side open format questions (NOTES.md "Open questions" 1–4)

**Q1. Inner vs leaf child, H0[7:0], H7[7:0], quad-array base.** The clean side closed the child
encoding (H7[5:0] count code, inner children first). It is re-confirmed on all dumps **[C]**. H0 is
in B4.2, H7[7:6] in B4.1, the base in B4.2.

**Q2a. Single-triangle form** (Metal uses it only for a 1-triangle BLAS):
- Node: H0[7:0] = 100 / qpa 1 (48-B stride, one A node of format 2). H7 bit 6 = 1, bit 7 as in
  B4.1 **[C]** (n1, t1, i* BLASes, 27.3 asplain).
- Leaf (48 B), from RT runtime `agx.triangle_test` form 0 and the getters:

| Leaf offset | Field | Conf. |
|---|---|---|
| +0x00 | Leaf header (0x08 opaque / 0x10 non-opaque, [31:8] IFT offset) | [C] |
| +0x04 | f32 x0, x1, x2 | [C] |
| +0x10 [29:0] | Geometry index; **bit 30 = has primitive data** (u64 offset then at +0x30) | [C] geometry; [P] bit 30 |
| +0x14 | f32 y0, y1, y2 | [C] |
| +0x20 [29:0] | Primitive index; bits [31:30] are not read (27.0 Metal writes 11, 27.3 Metal writes 00) | [C] |
| +0x24 | f32 z0, z1, z2 | [C] |

- With primitive data (t1_pdata) the same leaf gains a u64 offset at +0x30, and the node switches
  to stride code 101 (64 B). The geometry word has bit 30 set; prim-word bits [31:30] keep their
  don't-care value **[C]**.
- **A-node format 2** (single triangle) **[C]**: decoded from t1 and the nine t1_pvVcC runs (each
  moves exactly one coordinate of one vertex) plus the 27.3 asplain BLAS.
  - Bytes 0..9 as in format 6: byte 0 = 0x02, byte 1 = z exponent, bytes 2..7 = bf16 origin x, y, z,
    byte 8 = x exponent, byte 9 = y exponent. Bytes 10..15 are 0.
  - The exponent rule is the same as format 6: the smallest e with origin + 255·2^(e−127) ≥ max
    (t1_pv2c2 raises the z exponent by one).
  - Vertices are quantized **with 2 extra fraction bits**: q = floor((v − origin) / 2^(e−127) × 4),
    a 10-bit value 0..1020.
  - The payload is a little-endian bit stream that starts at A-node byte 16 (bit 0 = bit 0 of byte 16):

| Stream bits | Field |
|---|---|
| [3:0] | 0 |
| [13:4] | v2.z |
| [23:14] | v2.y |
| [33:24] | v2.x |
| [43:34] | v1.z |
| [53:44] | v1.y |
| [63:54] | v1.x |
| [67:64] | 0 |
| [77:68] | v0.z |
| [87:78] | v0.y |
| [97:88] | v0.x |
| rest of A node | 0 |

  Every one of the 11 samples is reproduced bit-exactly. Each t1_pvVcC run changes exactly the
  field predicted for its vertex and component. The 27.3 sample exercises v2.x bits 8..9 across the
  32-bit word boundary. Vertex order matches the leaf (v0, v1, v2 as stored in the x/y/z rows).
- **Encoder rule:** the form is now fully specified. Encoding a 1-triangle geometry as a quad with
  v3 = v2 also stays valid (the clean-side encoder does this and matches Metal) **[C]**.

**Q2b. primitiveDataBuffer layout:**
- The builder copies the per-primitive data into the AS, into the data section at header +0x68. The
  element stride is in metadata +40.
- Each leaf stores a **64-bit byte offset from the leaf record start to its primitive's data**. The
  shader pointer is leaf start + offset **[C]** (v_pdata: all four leaves resolve to their primitive's
  element; RT runtime `get_*_primitive_data` / triangle test).

| Leaf form | Flag | Offset location | Record size |
|---|---|---|---|
| Quad pair | geometry word (+0x34) bit 31; Metal also sets bit 30 | u64 at +0x40 (triangle A), u64 at +0x48 (triangle B) | 96 B (+0x50..+0x5f unused), H0 stride code 110 |
| Single triangle | geometry word (+0x10) bit 30 | u64 at +0x30 | 56 B (stride code 101, 64 B) |
| Box | primitive word (+0x20) bit 30 | u64 at +0x28 | 48 B (unchanged) |

Confidence: [C] for all three (v_pdata, t1_pdata, box_pdata: every offset resolves to its
primitive's element; runtime code agrees). In the BLAS header, +0x68 points at the copied element
area and +0x70 follows it (box_pdata, t1_pdata) **[C]**. Vulkan has no primitive data, so this is
needed only for Metal parity.

**Q2c. MinimizeMemory:** B4.3.

**Q3. Leaf flag byte in H7:** it is not an any-hit or opacity summary. B4.4 has the meaning.

**Q4. TLAS +0x00, +0xb0, +0x04:**
- +0x00: B4.4.
- +0xb0: B4.5.
- Record +0x04 = resource ID of the instanced BLAS. Neither the RT runtime nor traversal reads it.
  Metal's instance-AS getters use index-table word 2 instead **[C]**.

---------------------------------------------------------------------------------------------------

### B4.8 Instance record: fields the shader reads (completes the clean-side table)

| Offset | Field | Who reads it | Conf. |
|---|---|---|---|
| +0x00 | Leaf header 0x1a | — | [C] |
| +0x04 | Resource ID of the BLAS | — | [C] |
| +0x08 | [3:0] instance options; [31:4] instance intersection-function-table / SBT offset | runtime reads [31:4] (kept separate from the geometry's header [31:8] in the hit info) | [C] |
| +0x0c | Mask | traversal | [C] |
| +0x10 | World-to-object 4×3, column-major | traversal, runtime | [C] |
| +0x40 | BLAS AABB | traversal | [C] |
| +0x58 | BLAS VA | traversal | [C] |
| +0x60 | Instance index | runtime | [C] |
| +0x64 | User ID | runtime | [C] |
| +0x68 / +0x6c | **One 64-bit byte offset** from the start of this record to its object-to-world 4×3 (low half / high half) | runtime (object-to-world getters, candidate and committed) | [C] |
| +0x70..+0x7f | Not written by Metal (left as they were). Not read. | — | [C] |

Metal places the forward-transform table *after* the instance records, so the offset is positive and
+0x6c = 0 in every Metal dump.

---------------------------------------------------------------------------------------------------

### B4.9 Discrepancies in the clean-side WIP encoder

1. **Instance +0x68/+0x6c** (rt.cl `encode_instance`): the forward-transform table sits at +0xc0,
   *before* the records. The record-to-matrix offset is therefore negative, yet only its low 32 bits
   are stored, with +0x6c = 0. Read as the 64-bit offset defined above, it points about 4 GiB past the AS. Fix
   options:
   - write the sign-extended high half into +0x6c, or
   - place the table after the records, as Metal does.

   This matters as soon as object-to-world is implemented the Metal way. Traversal is unaffected
   **[C]**.
2. **Box +0x1c bit 31** is always set (rt.cl `encode_box`). It must mirror
   VK_GEOMETRY_OPAQUE_BIT_KHR, otherwise non-opaque AABB geometry reports as opaque and cull flags
   misbehave **[P]**.
3. Index-table word 2 (they write 2) and header +0xb0 (they write 1 or 3) are resource IDs in Metal.
   This is harmless.
4. `agx_rt_header` treats +0x68..+0x8c as 32-bit words. Metal uses 64-bit fields there (+0x70
   metadata offset, +0x78/+0x80 index-table end/start). This is harmless for traversal. Adjust only if
   Metal-compatible getters are wanted.

---------------------------------------------------------------------------------------------------

### B4.10 Status after round 2 and what remains

**Closed by the round-2 dumps:**
- H7 bit 7 rule (B4.1): the exactness hypothesis is refuted.
- MinimizeMemory: non-opaque header, headerless form and its trigger, fallbacks for pairing and for
  geometry indices above 255, h[28], A-node byte-10..15 layout (B4.3).
- Box opacity and primitive-data bits (B4.6).
- Single-triangle primitive data and A-node format 2 (B4.7).
- Stride codes 001 and 101-for-single-triangle (B4.2).

**Still open; each needs a Metal dump or a hardware experiment, not a tainted sample:**

| Open point | How to settle |
|---|---|
| MM 18-bit primitive overflow | `rtprobe --ntri 262200 --usage 32 --out …` (about 25 MB AS; mm_300k at 28 MB could not be placed). Expected: fallback to inline quads. |
| H7 bit 7 for random scenes with A-node format 8 (B4.1) | A Metal dump of a random-triangle scene (the clean side's rtown scene) through h7stat.py |
| What X and s in the MM A-node u32 encode | Dumps of MM scenes that vary the triangle count per node (for example `--ntri 8/16/32 --usage 32`), then correlate V with leaf and record positions |
| MM pair encoding (e[3:0], delta) | Metal never emits it, so it can be checked only by a hand-built MM block with a pair (hardware experiment) |
| Header +0x88/+0x98/+0xa0, H0 bit 4, A-node format 8 | Not needed for Vulkan |

**Hardware-effect probes (not run; left for experimentation).** These need hit and candidate checks,
not dumps:
- Effect of H7 bits 6 and 7 on results and speed (force both to 0 and to the Metal values on a 100k
  scene).
- Whether the hardware reads leaf-header bits [7:5] (poke a quad header 0x48 → 0x08, and separately
  H7[15:8]).
- Whether the hardware needs the MM A-node bytes 10..15 (zero them in mm_64k; check hits).
- Whether hand-built MM pair records trace correctly.

No further tainted-side sample is needed for B4.

---

## B5 (and the function-table part of B1): ray-tracing pipelines, function tables, calling convention

Tainted-side functional specification.

Evidence:
- Round 1: our own MSL (`b5-samples/b5.metal`) compiled with the public Metal API on the M5 Pro
  into binary archives (`b5-samples/out/*.bin`), plus own-process memory captures after one
  dispatch (`b5-samples/caps/*`). Modes: `linked` = `MTLLinkedFunctions.functions`; `binary` =
  `binaryFunctions` with `MTLFunctionOptionCompileToBinary`.
- Round 2: `r2-samples/out/rt/*.bin` (source `rt/rt2.metal`, modes linked / binary / mixed) and
  captures `r2-samples/caps/*` (probe `rt/b5probe2.m`).

Working data, scripts and raw values are in `notes/B5.md`.

Conventions:
- Labels: **[C]** confirmed by several independent samples or variants, **[P]** probable,
  **[U]** unknown or guess.
- Register numbers are 32-bit GPR numbers (rN); uN are uniform registers.
- Bit n is bit n%8 of byte n/8.
- "Fixed bits" lists every bit that is 1 in all observed instances. Every other bit outside the
  listed fields was 0 in all instances.

### 0. Summary

Metal on this GPU uses two different mechanisms.

1. **Visible functions** (callable; the "hit/miss shader" equivalents) are ordinary code reached
   through a **visible function table (VFT)**. A VFT entry is the 64-bit GPU address of the
   function.
   - If every function in the pipeline is linked, the compiler inlines all candidates and
     selects among them by comparing addresses.
   - If any function is binary, every call through the table is an indirect call: a hardware
     call instruction in a one-instruction loop. Up to 38 argument dwords go in r10..r47, the
     rest in numbered overflow slots. Caller-live values are kept in r48 and up.
2. **Intersection functions** are never called by the kernel.
   - Each intersection function becomes 2 programs (bounding box) or 6 programs (triangle).
   - The ray-tracing unit enters them through a driver-built table of launch records, each
     pointing to a driver-generated launch program.
   - An **intersection function table (IFT)** entry is a valid bit plus a block index into that
     table.
   - The kernel's code is byte-identical whatever intersection functions are linked.

### 1. How function tables reach the kernel

| item | value / rule | conf | evidence |
|---|---|---|---|
| Binding of a VFT, IFT or AS argument | The 64-bit binding word in the dispatch root holds the object's **resource ID** (`gpuResourceID`), not its address. | [C] | round-1 caps vft*, sbt*, iftres*; round-2 box_*, tri_* |
| VFT resource table | Device-global u64 array indexed by resource ID, stride 8. Entry = VFT object base. Its address is a driver word in the dispatch root. | [P] | vft012, sbt012 |
| IFT resource table | Separate device-global u64 array indexed by resource ID, stride 8. Entry = IFT object base **+ 0x140** (the entry array). | [C] | all IFT caps, rounds 1 and 2 |
| Intersection launch-record table | A third device-global table. Its address is a driver root word, present in non-RT kernels too. | [C] | all IFT caps |
| Resolution | The kernel's constant program turns resource ID into object base and keeps it in a uniform pair. Main-program table accesses are relative to that uniform. | [P] | vft_b, vft_l |

The exact root word numbers are a B2 question. Bindings start at a different root position in
RT and non-RT kernels.

### 2. Visible function table: layout

| offset | size | content | conf | evidence |
|---|---|---|---|---|
| +0x000 | u64 | function count | [P] | value 3 in all VFT caps |
| +0x008..+0x0FF | 31 x u64 | a constant sentinel word, the same value used for unbound IFT buffer slots | [P] | |
| +0x100 + 8*i | u64 | **entry i** | [C] | permutations vft012 / vft210 / vft120 change exactly these words |

Entry format (u64):

| bits | field | conf | evidence |
|---|---|---|---|
| 63:0 | GPU VA of the function's first instruction. Linked functions live in the pipeline code heap; binary functions in a separate binary-function heap. No tag bits. | [C] | Linked: matches the code addresses in memory and permutes with the slots. Binary: the same heap base also appears in launch-program targets (5.3). |

- Entry address = VFT base + 0x100 + (index << 3), read as one 64-bit device load [C]
  (vft_b, vft_l, vft_rec*, rec_d*_b, mixed_m).
- No bounds check against the count [P].

### 3. Intersection function table: layout

| offset (from object base) | size | content | conf | evidence |
|---|---|---|---|---|
| +0x000 + 8*k, k = 0..30 | u64 | **buffer slot k** = buffer VA + offset. Unbound slots hold the sentinel word. | [C] slot 0, [P] count 31 | iftres / iftresb slot 0 = `planes` |
| +0x0F8..+0x12F | | zero | [P] | |
| +0x130 | u64 | address of the buffer-slot array (= object base) | [C] | rounds 1 and 2 |
| +0x138 | u64 | `functionCount` | [C] | 1, 2, 4 in tri_t, box_pi, box_pi4 |
| +0x140 + 4*i | u32 | **entry i**, i < count. The resource-table pointer points here. | [C] | |

Entry format (u32):

| bits | field | conf | evidence |
|---|---|---|---|
| 31 | valid: a function is set | [C] | box_up / box_pu / box_pi4: unset slots are exactly 0 |
| 30:0 | **block index** into the launch-record table (section 5.2). One fixed index per linked intersection function of the pipeline; independent of which IFT slot holds it. | [C] | box_pi vs box_ip: the values swap with the slots, and each function keeps its index |

Index values observed [C]:
- 1-function pipelines (round-1 sbt and iftres, round-2 tri_t): index 2.
- 2-function pipeline (box_*):
  - `isect_box_plain` (first in `linkedFunctions`): index 3;
  - `isect_box_ids` (second): index 4.
  - Blocks 0..2 are empty.

Interpretation [U]: the driver assigns n consecutive blocks starting at n + 1 for a pipeline with
n intersection functions, in linked-function order. Since the driver writes both the IFT entries
and the table, a Mesa implementation may choose any allocation.

- **The geometry's `intersectionFunctionTableOffset` is not stored in the IFT.** It lives in the
  acceleration-structure leaf flags word, bits 8 and up, as the clean side already found [C].
  - box_o1 vs box_up: box leaf flags 0x18 → 0x118.
  - tri_t2 vs tri_t: quad leaf flags 0x50 → 0x150.
  - tri_t2 (offset 1, function in slot 1) produces the same hits as tri_t.

  The hardware therefore selects IFT entry = leaf offset (+ instance offset for instanced
  ASes, per the clean-side TLAS notes) [P for the sum].
- **Bound resources:** the IFT buffer slots are read by the launch program. Buffer index 0
  reaches the intersection program in **uniform pair u2:u3** [P].
  - Evidence: the base register of the buffer access is u2 in ift_box_res_l and in all six
    trimark_l triangle programs.
  - Higher buffer indices were not tested; possibly u(2+2n) [U].

### 4. Visible-function calling convention

#### 4.1 Linked-only pipelines: devirtualized, no call [C]

Evidence: vft_l, vft_uniform_l, sbt_l; capture relocations in vft012 and sbt012.

1. The kernel loads the entry.
2. For each linked function except the last, it compares the entry with a 64-bit constant built
   from two 32-bit immediate loads. The loader patches these immediates to the function's final
   VA (relocations).
3. The matching body is inlined under the predicate; the last function is the unconditional
   default.
4. A single linked function is inlined with no compare.

The functions are still emitted as separate symbols ending in a return, so the VFT entries hold
real addresses.

#### 4.2 Pipelines with any binary function: indirect call [C for the shape]

- **Mixed pipelines (E-B5-7, mixed_m) do not devirtualize at all.** Even the linked function is
  called indirectly. The linked function sits in the kernel object, followed by its own helper
  (4.6) [C].
- Sequence, identical in vft_b, vft_big_b, vft_many_b, vft_rec_d4_b, sbt_b, huge_b, big40_b,
  rec_d1/4/16_b, calltrace_b and mixed_m:
  1. Load the entry into a 64-bit register pair, the **target pair** (r0:r1 in every kernel,
     r6:r7 in the recursive callee).
  2. Place the arguments (4.3).
  3. **Call push** (4.5).
  4. **`icall`**, then `jmp_any` back to the `icall` (displacement −8).
  5. `cf_pop` with count 2.
- There is no ballot, compare or mask code in the loop. So `icall` itself must:
  - select one target among the active lanes;
  - run the lanes that share that target;
  - retire them on return.

  `jmp_any` repeats this until no lane is left [P].

**`icall` encoding** (8 bytes):

| bits | content | conf |
|---|---|---|
| 0-2 | class = 7 | [C] |
| 18, 36, 50, 55, 57, 60 | fixed 1 | [C] (12 kernel sites + 3 callee sites) |
| 25-31 | target register pair, as a half-register index: 0 → r0:r1, 12 → r6:r7. Matches the register the entry was loaded into. | [P] (two values) |
| everything else | 0 | [C] |

For comparison, **`ret`** (8 bytes; the same as Mesa's Apple10 return):

| bits | content | conf |
|---|---|---|
| 0-2 | class 7 | [C] |
| 5, 18, 37, 48, 50, 53, 55, 57 | fixed 1 | [C] |
| 10-14, 63 | scoreboard wait mask, Mesa layout. Seen: bit 10 (recursive callee, after its restore); bits 10, 11, 63 (vf_big40); bit 63 (vf_huge). | [C] for the encoding, [P] for the meaning |

#### 4.3 Arguments, return values, overflow

| item | rule | conf | evidence |
|---|---|---|---|
| Argument registers | Arguments are flattened to 32-bit slots in declaration order. The **first 38 slots go to r10..r47**; 64-bit values take two consecutive registers with no alignment padding. | [C] | vft_b (r10), vft_many_b (r10..r27), vft_rec (r10, r11, r12:r13), vft_big_b (r10..r32), huge_b (args 0..37 → r10..r47) |
| Overflow arguments | Argument slot k ≥ 38 goes to **overflow slot (26 + k)**, i.e. slot 64 for k = 38. The caller writes it with the overflow-store form below; the callee reads it with class-4 move forms. | [C] layout (huge_b: 26 slots 64..89; big40_b: 3 slots), [U] which storage the slots are | huge_b, big40_b |
| Return values | Flattened into r10.. upwards. A 40-dword return puts the last 2 dwords in overflow slots, read back by the caller with the overflow-load form. | [P] | vft_b, vft_many_b, vft_big_b, big40_b |
| Target | Any register pair, named by the `icall` field. | [P] | |
| VFT passed as an argument | Passed as its 64-bit base address; indexed with the +0x100 + 8*i rule. | [P] | vft_rec, rec_d*_b |

**Overflow-store form** (8 bytes, caller side; 26 instances in huge_b, 1 in big40_b):

| bits | content | conf |
|---|---|---|
| 0-2 | class 7 | [C] |
| 9, 16, 17, 19, 26, 32, 37, 39, 40, 41, 43, 49, 52 | fixed 1 | [C] |
| 4-7, 22-23, 44 | source GPR, in Mesa's ALU destination layout (bits 4-7 = reg[3:0], 22-23 = reg[5:4], 44 = reg[6]) | [C]: matches the producing instructions for 27 sources, r3..r76 |
| 55 (lsb), 56-63 | overflow slot number (9 bits) | [C]: consecutive 64..89 for consecutive arguments |
| 42 | varies; set only on the last store before the call. Possibly a last-use or ordering flag. | [U] |

Related forms, observed but not decoded field by field [U]:
- a **10-byte pair variant** (bit 3 set, otherwise the same fixed bits, bit 63 and bit 77 set),
  used in big40_b for 2 slots with source r48;
- an **8-byte overflow-load** form after the call (bits 0-3, 9, 16, 17, 26, 37, 39, 41, 42, 43,
  49 and 61 set; bit 3 = pair), reading 2 return dwords;
- the callee reads overflow slots with class-4 forms of the kind Metal uses in constant programs
  to read uniforms: 8-byte with byte 2 bit 5 set, and 4-byte with byte 2 = bit 3.

Whether the overflow slots are a second register bank or per-thread memory is not determinable
here.

#### 4.4 Preserved state [C for the observation, P for the rule]

- In every binary kernel, every value live across the call sits in **r48 or above**:
  - the thread index in r48 (vft_b, vft_big_b, vft_many_b, vft_rec_d4_b, mixed_m);
  - eight kept floats in r48, r50..r56 (huge_b);
  - big40_b was not checked register by register; its pair overflow store takes r48 as source,
    so r48 there holds an argument value, not a kept one.

  All are reused unchanged after the call.
- Callees use only r0..r47 (arguments, returns, temporaries).
- Uniform registers holding buffer bases are reused after the call.
- **Rule [P]:** a callee owns r0..r47; r48 and up, and the uniforms, are preserved, by
  convention or by the call mechanism. That the argument window ends exactly at r47 supports
  this.

#### 4.5 Call push (execution-mask push before `icall`)

This is a variant of Mesa's `cf_stack` push (Mesa call push = `cf_push`, source 6, count 1).

| bits | content | conf |
|---|---|---|
| 0-3 | 0b1110 (cf_stack) | [C] |
| 4-6, 8-9, 22 | cf_push opcode (as Mesa) | [C] |
| 7, 19 | count = 1 | [C] |
| 12-14 | source = 6 | [C] |
| 16 | 1 → 6-byte form; 0 → 4-byte form | [C] |
| 25-27 | 1 (as Mesa) | [C] |
| 29 | 1 at kernel sites and in vft_many_b; 0 in the recursive callee | [U] |
| 30-31 | 1 only in vft_big_b | [U] |
| 44-45 | small value: 1 (vft_b, sbt_b, vft_rec kernel, calltrace_b, mixed_m, rec_d*), 2 (huge_b, big40_b, recursive callee), 3 (vft_big_b). Absent in the 4-byte form. | [U] |

The bits 29-31 / 44-45 values do not track argument count or depth in an obvious way. Possibly
the number of registers to protect, or a stack level [U].

#### 4.6 `force_indirect_function_call_support` helper

- 8 bytes, emitted after every function that can be called indirectly (binary functions; linked
  functions in mixed pipelines) and at the end of every binary-capable kernel.
- Never a branch target in our code [C].

| bits | content | conf |
|---|---|---|
| 0-2 | class 7 | [C] |
| 18, 48, 50, 55, 57 | fixed 1 | [C] |
| everything else | 0 | [C] |

It shares bits 18, 50, 55 and 57 with `icall` and `ret`. It differs from `ret` by lacking bits 5,
37 and 53, and from `icall` by lacking 36 and 60 and having 48. Semantics unknown, possibly a
link-time anchor or an indirect-return stub [U].

#### 4.7 Recursion, stack forms, call depth

All four forms below are 8-byte class-7 forms; every bit not listed is 0.

| form | where | fixed bits | fields | conf |
|---|---|---|---|---|
| **stack adjust** | immediately before the nested call push, and immediately after its `cf_pop` | 0-2 | signed immediate: bits 8-15 = low 8 bits; bits 28-31 and 52-55 = sign extension. Seen +4 before the call and −4 after it. | [C] encoding (2 instances × 4 builds), [U] unit |
| **save** | first instruction of the recursive callee | 0-2, 10, 16, 18, 32, 33, 37, 38, 39, 41, 48, 49, 51 | bits 8-15 = 4 (same position as the adjust immediate) | [C] bits, [U] meaning (presumably stores the return link) |
| **restore** | just before `ret` | 0-2, 10, 13, 14, 16, 18, 32, 33, 49, 51 | bits 8-15 = 0x64 | [C] bits, [U] meaning (presumably reloads the return link; `ret` waits on slot 0 after it) |

- **Depth (E-B5-5):** `maxCallStackDepth` 1, 4 and 16 produce **byte-identical code** in both
  the kernel and the recursive function [C].
  - The value appears only in the pipeline descriptor of the archive: 4 vs 16; omitted, i.e.
    defaulted, for 1.
  - The +4 / −4 adjusts do not change.

  So the per-thread call stack is sized by the driver from the pipeline's depth times a
  per-frame amount [P]. Where its base comes from is still unknown (B2).

#### 4.8 Ray-tracing prologue in binary-capable kernels, and its guard

Every kernel built with binary or mixed functions carries the group-22 configuration block in
its main program, skipped by a guard [C]. Seen in vft_b, vft_big_b, vft_many_b, vft_rec_d4_b,
huge_b, big40_b, rec_d*_b, calltrace_b and mixed_m.

The guard consists of three instructions.

1. `pcmp_ext` (10 bytes, AGX4 form):
   | field | bits | value | conf |
   |---|---|---|---|
   | invert | 4 | 0 | [C] |
   | bank | 5-7 | 0 | [C] |
   | A | 8-15, 19, 55-56 | uniform: **u50** (vft_b, huge_b, mixed_m) or **u52** (calltrace_b, rec_d4_b). The register is chosen by the compiler; it is filled by the constant program. | [C] encoding, [U] content |
   | B | 24-31, 20, 57-58, 52 | inline integer literal. The field value is 0x80 including the inline-case bit 7, so most likely literal 0. | [P] |
   | cond | 48-50 | 7 = ieq | [C] |
2. `cf_push`: source 0, invert 1, count 0 (Mesa 4-byte form).
3. `jmp_none` over the block.

So the configuration block runs when the uniform is **not equal** to the literal [P].
Hypothesis: the uniform is a "ray tracing present" value, such as the RT block pointer or size
from the root. It is computed in the constant program [U].

**Callees doing ray tracing (E-B5-6):** `vf_trace` (binary, and the linked symbol) contains the
traversal operations, but no group-22 configuration writes and no release chain [C]. It relies
on the caller kernel's (guarded) configuration. The binary kernel `calltrace_b` also has no
release chain, unlike the inlined `calltrace_l` [C]. Mesa: configuration must happen in the
kernel prologue whenever an indirect callee may trace rays.

### 5. Custom intersection functions

#### 5.1 Execution model [C for the structure, P for the interpretation]

- The kernel never calls an intersection function. The kernel text is identical with zero, one
  or two linked functions (ift_box_none / plain / ids / two / res).
- Each function is compiled into standalone programs (constant program + main + halt):
  - 2 programs (A, B) for a box function;
  - 6 for a triangle function (ift_tri_l, trimark_l).

  The programs do not depend on the kernel.
- Each program:
  1. reads the candidate and ray state from the per-thread RT record;
  2. runs the inlined function body;
  3. writes the decision back to the record;
  4. **runs its own step loop** to continue traversal;
  5. finishes with a group-06 record write, a release-style op and the 0x09 join;
  6. halts.
- **Interpretation [P]:** the RT unit starts the program for a candidate through its launch
  record. The program drives traversal until it halts. The kernel waits in its own step loop and
  then reads the result.
- **Contrast:** `intersection_query` returns box candidates to the kernel; no programs are
  generated (iq_box) [C].

#### 5.2 Launch-record table [C for the layout]

- Blocks of 0x80 bytes; block b starts at table + 0x80*b.
- **Records are 16 bytes**:
  - a box function fills records 0..1 of its block (A, B);
  - a triangle function fills records 0..5.
- Record order inside a block = the program order in the archive [C]. In box_pi, tri_t and
  rounds 1 and 2, each record's launch target resolves to those programs in order.

| offset | size | field | conf |
|---|---|---|---|
| +0x0 | u64 | GPU VA of the launch program | [C] |
| +0x8 | u32 | 0 | [C] |
| +0xC | u32 | launch word: bit 31 = 1; bits 30:0 = 0x1D0 for box functions, 0x3D0 for triangle functions (only bit 9 differs) | [C] values, [U] meaning (bit 9 tracks the triangle function type) |

- Records exist for **every** linked intersection function of the pipeline, whether or not the
  IFT references it [C]. box_up and box_pu populate both blocks.
- Launch programs are allocated in an order that follows the first `setFunction` (box_ip
  allocates the `ids` programs first) [P].

#### 5.3 Launch program (driver generated) [P]

This is a USC launch program as defined by AGX4's launch words. In order:
1. Immediate loads of pointers (per-pipeline constant pool, per-program data block) and a
   scalar 0x6000.
2. RT reads of group 02: 1 in linked builds, 9 in binary builds.
3. Device loads; in the resource case this includes the IFT buffer-slot fetch.
4. `launch_alloc` (0 units), **`launch_target` = the intersection program's main**, and
   `launch_frame` (0 publications, 0 extents). `launch_target`'s graphics field (bits 19-20)
   is 3.
5. Register set-up, then 12 (linked) or 20 (binary) moves into uniforms.
6. `halt`.

The binary-heap base is cross-checked by the launch-target values [C].

#### 5.4 Intersection-function contract

| item | rule | conf | evidence |
|---|---|---|---|
| Invocation | RT unit → leaf IFT offset → IFT entry → block → record (variant) → launch program → program | [C] path, [P] trigger | 3, 5.2, 5.3 |
| Origin, direction, tmin, tmax | Read from the RT record with RT reads at program start | [P] | box programs |
| Primitive and geometry id | Same RT op sequence plus ALU and memory work: consistent with leaf data | [P] | ids vs plain |
| Instance id, world-space ray, transform | Extra RT reads (24 vs 15) and writes (15 vs 10) | [P] | ift_inst_l |
| **Payload** | Lives in the per-thread RT record, 16 bytes per selector word k. The kernel writes it with group-06 RT writes (selector byte-8 high nibble k = 0..n−1) before the launch read, and reads it back with group-06 RT reads after traversal. The program accesses it with group-02 ops, sub-selector 3 (4 registers), same k. | [C] scaling (16-B payload: 1 write + 1 read; 64-B payload: 4 + 4), [P] program-side mapping | ift_payload_l, pay64_l, pay64_b |
| Bound buffers | IFT buffer slot n, loaded by the launch program; buffer 0 arrives in u2:u3 | [P] | trimark_l (6 programs), ift_box_res_l |
| Outputs: accept, distance | RT writes (group 02 commits, group 00 writes); no register return, no `ret` | [P] | |
| Return to traversal | Own step loop, then halt | [P] | |

The role of each program variant (A/B; the six triangle programs) is still undetermined. Their
order inside a block is fixed (5.2).

### 6. Linked vs binary vs mixed

| aspect | linked only | binary (or mixed) | conf |
|---|---|---|---|
| Visible function placement | kernel object, pipeline heap | own object, binary heap; linked functions of a mixed pipeline stay in the kernel object | [C] |
| Call site | inlined if-chain over relocated addresses | `icall` loop for every call (mixed included) | [C] |
| Relocations | 64-bit immediates of function addresses | none | [C] |
| Kernel extras | none | guarded RT prologue, helper, no release chain when the kernel itself does not trace | [C] |
| Argument passing | n/a (inlined) | r10..r47 + overflow slots; results from r10; caller-live values in r48 and up | [C]/[P] |
| Call depth | n/a | code independent of `maxCallStackDepth` | [C] |
| Intersection programs | function inlined in each program; pipeline heap | same structure, larger, with `ctz` / `clz` subroutines; binary heap | [C] |
| IFT entry / records | identical format | identical format | [C] |

### 7. Hit / miss / callable dispatch ("SBT" equivalent)

- Hit, miss and callable "shaders" are visible functions selected by an index the kernel
  computes after traversal. In `k_sbt` the index is miss → 0, hit → 1 + geometry_id. The call
  goes through a VFT with the section-4 protocol [C].
- The driver only fills VFT entries; it launches nothing except intersection programs [C].
- Any-hit / intersection are the only hardware-dispatched stages: leaf IFT offset → IFT entry →
  launch record → program [C path].
- **Vulkan mapping on this hardware [P]:**
  - raygen = kernel;
  - closest-hit / miss / callable = functions behind an SBT index computed in raygen code. Inline
    them when the pipeline is fully known, otherwise use the `icall` loop with the r10 / r48
    convention;
  - any-hit / intersection = programs launched by the RT unit through IFT-style entries and
    launch records.

### 8. Status of the round-1 open points

| # | item | status after round 2 |
|---|---|---|
| 1 | IFT entry low bits; record block layout; record word +0xC | **Resolved:** entry = valid bit + block index, fixed per linked function; 0x80-byte blocks of 16-byte records in program order; unset = 0; offset lives in the AS leaf. **Narrowed:** the block allocation rule (observed n + 1 .. 2n) [U]; word +0xC bit 9 = triangle vs box, rest unknown. |
| 2 | Which event selects record A/B (and the 6 triangle records) | Order fixed, meaning still open. trimark_l is compile-only, so no per-variant invocation counts were captured. |
| 3 | New thread vs takeover of the kernel thread | Open; not observable statically. |
| 4 | RT-record selectors for intersection inputs and outputs | **Narrowed for payload** (group 06 in the kernel / group 02 sub 3 in the program, 16 B per k). The rest overlaps B1 selectors. |
| 5 | Preservation rule, argument limit, spill | **Resolved:** 38 argument dwords in r10..r47, then overflow slots 64 + (k − 38); caller-live values in r48 and up; returns from r10 with overflow beyond r47. Overflow-slot storage class [U]. |
| 6 | Stack-adjust unit, save/restore, depth sizing | **Encodings given** (4.7). Code is independent of depth (pipeline descriptor only). Unit and storage [U]. |
| 7 | Guard predicate, helper purpose | **Guard encoding given** (4.8): ieq of a constant-program uniform with literal 0, block runs when ≠. Helper bit fields given. Meaning of the uniform and the helper [U]. |
| 8 | Extra byte of the call push | **Encoding given** (4.5: bit 16 length, bit 29, bits 30-31, bits 44-45). Meaning [U]. |

### 9. Remaining experiments (own MSL)

- **E-B5-9 (point 2, 3):** run trimark (and a box variant with an atomic counter, two counters
  per program selected by a constant baked into each function copy) with captures. Read the
  counter buffer to count invocations per primitive. Repeat with an instance AS and
  `accept_any_intersection`. Shows when each program variant runs.
- **E-B5-10 (point 1):** one pipeline with 3 intersection functions, and two pipelines created
  in one process. Shows the block allocation rule.
- **E-B5-11 (point 5):** a binary function with 48 arguments whose overflow arguments are all
  used. Capture the per-thread scratch / RT block words to see whether overflow slots consume
  memory.
- **E-B5-12 (points 6, 7):** capture rec_d4_b and rec_d16_b runs. Diff per-kernel block and
  scratch words to find the depth-dependent allocation. Capture calltrace_b with an AS bound to
  see the guard uniform's value.
- **E-B5-13 (point 8):** binary calls with 1, 8, 16, 24 and 32 live caller values, and a call
  inside a divergent branch. Shows what bits 29-31 / 44-45 of the call push track.
