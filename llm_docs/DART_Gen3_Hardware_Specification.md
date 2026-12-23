# Generation 3 IOMMU (`dart,gen3`) Hardware Specification and T8110 Delta

This specification documents the hardware architecture, register interface, and programming model of the Generation 3 IOMMU (`dart,gen3`, introduced on the M6 / `t8152` SoC family), presented as a complete delta from the T8110-generation IOMMU (`dart,t8110`).

It is written for systems and IOMMU driver developers who already understand the T8110 IOMMU model and need an exact, readable reference for bringing up Generation 3 hardware.

---

## 1. Executive Overview: What Changed and What Stayed the Same

At its core, Generation 3 keeps the **same page-table walker and per-stream descriptor layout** as T8110—16 KiB pages, up to 256 Stream IDs (SIDs), a single root table register (`TTBR`) and control register (`TCR`) per SID, and identical 64-bit page-table entries with optional 4-byte subpage bounds.

What changed completely is the **control plane around the walker**: how TLBs are invalidated, how bypass traffic is filtered, how faults and performance counters are reported, and how power management interacts with the SoC fabric.

### The Four Headline Architectural Changes

1. **Shared 128-bit TLBI Doorbell Aperture (No More Polling)**
   T8110 invalidates TLBs by writing a per-instance command register (`0x80`) and busy-polling bit 31 until hardware finishes. Generation 3 replaces this entirely with a **single 128-bit write** into a SoC-wide MMIO doorbell page (`dart-tlbi-aperture`), followed by an architectural CPU TLB synchronization barrier (`dsb ish`, `tlbi vale1os, xzr`, `dsb osh`). Multiple IOMMUs in the same fabric cluster share a 128-byte doorbell slot and are distinguished by a 4-bit hardware routing ID read from register `0x4604`.

2. **Clock-Protection Hardware Completely Removed**
   T8110 IOMMUs could be paired with peripheral-gateway write-disable and clock-protection filter instances that required multi-stage power-state interlocks during bring-up and suspend. Generation 3 removes clock-protection and gateway instances entirely; only three instance roles exist: the translation block, an optional Address Protection Filter (APF), and an optional paired Stream MMU (SMMU).

3. **Dedicated Bypass Filter (BPF) Hardware Replaces `TCR` Bypass Bits**
   On T8110, enabling bypass mode set dedicated bypass flags in `TCR` (bits 1 and 2). On Generation 3, those `TCR` bits are obsolete and never set. A stream runs in bypass mode simply by clearing `TCR.TRANSLATE_ENABLE` (with `TTBR` invalid), and hardware enforces bypass access rules through dedicated **Bypass Filter (BPF)** units advertised in capability register `0x14`. If an IOMMU instance has zero BPF units, bypass mode is disallowed on that instance.

4. **Expanded MMIO Space with Per-SID Fault Capture Banks**
   T8110 reported faults through a single shared `ERROR` register (`0x100`) and address pair (`0x170`/`0x174`), risking overwrites when multiple streams faulted concurrently. Generation 3 expands the translation register block from 16 KiB (`0x4000`) to 48 KiB (`0xc000`) or 128 KiB (`0x20000`), moves the interrupt control and pending SID bitmap to `0x4000`–`0x4060`, and dedicates a **64-byte fault bank at `0x8000 + 0x40 * sid`** to every individual stream—capturing its fault summary, 64-bit faulting address, paired SMMU info, AXI ID, and AXI user attributes independently.

### T8110 vs. Generation 3 Delta Summary

| Subsystem | T8110 (`dart,t8110`) | Generation 3 (`dart,gen3`) |
| --- | --- | --- |
| **Hardware Version (`0x08[15:0]`)** | `0x200`–`0x20x` | `0x300` (3.0); also `0x302` (3.2), `0x303` (3.3) |
| **MMIO Region Size (Translation)** | `0x4000` (16 KiB) | `0xc000` (48 KiB) or `0x20000` (128 KiB) |
| **Page Size & Page Tables** | 16 KiB, 1 TTBR/SID, 3- or 4-level, 64-bit PTE | **Unchanged** (4-level requires 42-bit VA width) |
| **Max SIDs / Stream Enable** | 256 SIDs; `0xc00` enable / `0xc20` disable | **Unchanged** |
| **TLB Invalidation** | Per-instance `0x80` (`TLB_OP`) + busy-poll bit 31 | 128-bit store to shared `dart-tlbi-aperture` + `tlbi vale1os` barrier |
| **Legacy `0x80` / `0x84`** | Invalidation and diagnostic TLB queries | Diagnostic TLB queries (`op = 2`) only |
| **Clock Protection / Gateway** | Supported (dedicated instances and power interlocks) | **Removed completely** |
| **Bypass Mode** | `TCR` bits 1–2 (`BYPASS_DART`, `BYPASS_DAPF`) | `TCR = 0`, `TTBR = 0`, gated by BPF units (`0x14[13:8] != 0`) |
| **SID Remap Target (`TCR`)** | 4-bit or narrow target field | Full 8-bit target SID in `TCR[15:8]`, enable in `TCR[7]` |
| **Fault / Error Interrupts** | `0x100` (`ERROR`), `0x104` mask, `0x170/0x174` addr, `0x1c0` streams | `0x4000..0x401c` W1C SID bitmap, `0x4060` mask, `0x8000 + 0x40*sid` banks |
| **Bandwidth Limiting** | Global `0x228`, `0x22c`, `0x230` | Per-AXI-port `0x240 + 4*r` (read) and `0x250 + 4*w` (write) |
| **APF Address Width** | 36-bit physical (`+0x0c`/`+0x14` mask `0x00f`) | **42-bit physical** (`+0x0c`/`+0x14` mask `0x3ff`) |
| **Lockout (`0x200`/`0x208`)** | Bit 0 (+ APF bit 2, TZ bits 3–4) | Bits 0, 5, 7 mandatory; bit 6 if BPF present; bit 8 if client partitions present |
| **Performance Counters** | `0x700`–`0x788` | Relocated to `0x4200`–`0x44ff` |
| **Extended Tunables** | `0x20c..0x22c`, `0x240..0x25c`, `0x300..0x358`, `0x800..0xbff`, `0x1800..0x19f0` | Drops `0x228..0x230`; adds `0x260`, `0x270`, `0x4600..0x4604`, `0x4700..0x490c` |

---

## 2. Hardware Discovery, Instance Topology, and Capability Registers

### 2.1 Instance Model

A single logical Generation 3 IOMMU device node in the platform device tree can aggregate multiple hardware register blocks. Every register region (`reg` entry) corresponds 1-to-1 with an entry in the node's `instance` descriptor list. Generation 3 supports **only three instance types** (up to 4 instances of each type per IOMMU node):

| FourCC (ASCII) | Role | MMIO Size | Purpose |
| --- | --- | --- | --- |
| `TRAD` | Translation Block | `0xc000` or `0x20000` | Primary IOMMU translation, TLB, fault banks, and lock control |
| `FPAD` | Address Protection Filter (APF) | `0x4000` | Physical address range filter paired with a `TRAD` instance |
| `UMMS` | Stream MMU (SMMU) | `0x4000` | Optional secondary stream-table translator paired with a `TRAD` instance |

Multi-instance IOMMUs (for example, a neural engine with 4 `TRAD` blocks or a USB controller with 2 `TRAD` blocks) keep all `TRAD` instances configured identically: stream enable writes, `TCR`/`TTBR` updates, and TLBI doorbell writes are broadcast to every `TRAD` instance belonging to the logical IOMMU.

### 2.2 Capability Parameter Registers (`0x000`–`0x018`)

All capability registers are 32-bit read-only values at the base of each `TRAD` instance. In a multi-instance IOMMU, hardware version and physical address width must match across all `TRAD` instances.

#### `PARAMS_0` (`+0x00`)

| Bits | Field | Meaning | Delta vs. T8110 |
| --- | --- | --- | --- |
| `[11:0]` | `TLB_SET_COUNT` | Number of TLB sets (for diagnostic readout) | Same |
| `[22:20]` | `WAY_COUNT_LOG2` | TLB associativity is `1 << value` | Same |
| `[27:24]` | `PAGE_SHIFT` | `log2(page_size)`; always `14` (`0xe` = 16 KiB) | Same |
| `[29]` | `CLIENT_PARTITIONS` | `1` if client partition registers (`0x800..0xbff`, `0x4240..`) exist | Locks via `PROTECT[8]` |
| `[31]` | `SUBPAGE_PROT` | `1` if 4-byte subpage access-region protection is supported | Same |

#### `PARAMS_4` (`+0x04`)

| Bits | Field | Meaning | Delta vs. T8110 |
| --- | --- | --- | --- |
| `[0]` | `FULL_BYPASS` | `1` if hardware supports full bypass | Now also requires `BPF_COUNT > 0` |
| `[2]` | `TZ_TAGGER` | `1` if TrustZone carveout tagger (`0x500..0x548`) is present | Same |
| `[4]` | `CTC_PREFETCH` | `1` if coarse-table cache prefetch unit (`0x600..0x60c`) is present | Same |
| `[15:8]` | `APF_SLICE_COUNT` | Maximum number of APF filter slices in paired `FPAD` block | Same |
| `[18:16]` | `AXI_RD_PORTS` | Number of AXI read ports (drives `0x240 + 4*r` count) | **New** (drives per-port BW limiters) |
| `[22:20]` | `AXI_WR_PORTS` | Number of AXI write ports (drives `0x250 + 4*w` count) | **New** (drives per-port BW limiters) |
| `[30:28]` | `TE_COUNT_LOG2` | Translation engine count is `1 << value` | Same |

#### `PARAMS_8` (`+0x08`)

| Bits | Field | Meaning | Delta vs. T8110 |
| --- | --- | --- | --- |
| `[15:0]` | `HW_VERSION` | Major in `[15:8]`, minor in `[7:0]` (`0x300` = 3.0, `0x302` = 3.2, `0x303` = 3.3) | **Changed** (`0x3xx` vs. `0x2xx`) |
| `[21:16]` | `VA_WIDTH` | Input IOVA bit width (minimum 40; must be `42` for 4-level tables) | Same encoding |
| `[29:24]` | `PA_WIDTH` | Output physical address bit width (maximum `42` bits) | Same encoding |

#### `PARAMS_C` (`+0x0c`)

| Bits | Field | Meaning | Delta vs. T8110 |
| --- | --- | --- | --- |
| `[8:0]` | `NUM_SIDS` | Number of implemented Stream IDs (1..256) | Same |
| `[24:16]` | `NUM_CLIENTS` | Number of clients for `0x800 + 4*c` and `0x4240` bitmaps | Same |
| `[31:28]` | `PERF_BLOCKS` | Number of performance counter blocks at `0x4400 + 0x40*k` (0..8) | **New** (relocated perf block) |

#### `PARAMS_14` (`+0x14`) and `PARAMS_18` (`+0x18`)

| Offset | Bits | Field | Meaning | Delta vs. T8110 |
| --- | --- | --- | --- | --- |
| `+0x14` | `[13:8]` | `BPF_COUNT` | Number of Bypass Filter units (0..63); must be non-zero to use bypass | **New** |
| `+0x18` | `[15:0]` | `SMMU_STT_ENTRIES` | Number of Stream Translation Table entries in paired `UMMS` block | Same |

---

## 3. The New TLB Invalidation Architecture (Shared Doorbell Aperture)

TLB invalidation is the single biggest behavioral difference between T8110 and Generation 3.

### 3.1 Conceptual Model: Why a Shared Aperture?

On T8110, every invalidation wrote to the target IOMMU's own `TLB_OP` register (`0x80`) and spun in a polling loop waiting for the busy bit to drop. That kept a CPU busy waiting for round-trip fabric latency on every unmap.

Generation 3 decouples **command submission** from **completion synchronization**:

```text
  CPU
   |
   |  1. Single 128-bit store (STP) per TRAD instance
   v
  +-------------------------------------------------------------------+
  |  Global TLBI Aperture  (16 KiB MMIO page shared across the SoC)   |
  |                                                                   |
  |  +0x000  [ Cluster 0: ANE0 (4 TRAD instances, HW IDs 0..3)     ]  |
  |  +0x080  [ Cluster 1: ANE1 (4 TRAD instances, HW IDs 0..3)     ]  |
  |  +0x100  [ Cluster 2: ATC0 (PCIe, ACIO, USB0 -- shared slot!)  ]  |
  |  +0x400  [ Cluster 8: DISP0 (DCP, DISP0-ISOC -- shared slot!)  ]  |
  |  +0x700  [ Cluster 14: APCIE (APCIE0, APCIE2 -- shared slot!)  ]  |
  |   ...    (each fabric cluster owns a 128-byte aligned slot)       |
  +-------------------------------------------------------------------+
   |
   |  2. Single barrier sequence once all TRAD stores are issued:
   |     DSB ISH  -->  TLBI VALE1OS, XZR  -->  DSB OSH
   v
  All targeted IOMMU TLBs are guaranteed drained and invalidated.
```

Two addressing components identify the exact target IOMMU:

1. **Cluster Slot Offset (`tlbi-aperture-offset`)**: A 128-byte-aligned byte offset into the single 16 KiB global `dart-tlbi-aperture` MMIO page (on M6 / `t8152`, `/arm-io/dart-tlbi-aperture` sits at `reg = 0x0`, `size = 0x4000` under `/arm-io`, which translates through `/arm-io`'s `ranges` to physical base `8 GiB`, i.e., `2^33`). Multiple IOMMUs—and multiple `TRAD` instances of the same IOMMU—in the same fabric cluster share the exact same `tlbi-aperture-offset`.
2. **4-Bit Hardware Routing ID (`TRAD + 0x4604[3:0]`)**: Each individual `TRAD` register block advertises a 4-bit hardware ID in bits `[3:0]` of register `0x4604`. Writing this ID into bits `[59:56]` of the 128-bit doorbell payload tells the fabric which specific `TRAD` block behind that shared 128-byte slot should receive the invalidation.

> **Important:** The 4-bit routing ID MUST be read from `TRAD + 0x4604[3:0]` at initialization / power-up. It is a hardware fabric ID, not a software index or device-tree `dart-id`.

### 3.2 128-Bit Doorbell Command Format

Each invalidation submits a **128-bit atomic pair write** (`STP lo, hi, [aperture_base + (tlbi_aperture_offset & ~3)]`) to the target cluster's doorbell slot. Both 64-bit halves (`lo` at offset `+0x0`, `hi` at offset `+0x8`) must be written together in a single `STP` instruction.

```text
  63  62 61  60 59    56 55       48 47     42 41                14 13      0
 +---+--+---+--+--------+-----------+---------+--------------------+---------+
 | 0 | 0|RNG|SD| HW_ID  |    SID    |    0    |  START_PAGE << 14  |    0    |  lo (+0x0)
 +---+--+---+--+--------+-----------+---------+--------------------+---------+
         ^   ^     ^          ^                         ^
         |   |     |          |                         +-- 28-bit start page (range only)
         |   |     |          +---------------------------- 8-bit Stream ID (0..255)
         |   |     +--------------------------------------- 4-bit TRAD+0x4604[3:0]
         |   +--------------------------------------------- bit 60: By-SID flag
         +------------------------------------------------- bit 61: By-Range flag

  63                                        42 41                14 13      0
 +--------------------------------------------+--------------------+---------+
 |                     0                      |   END_PAGE << 14   |    0    |  hi (+0x8)
 +--------------------------------------------+--------------------+---------+
                                                        ^
                                                        +-- 28-bit inclusive end page (range only)
```

#### Operation Encoding (`lo[61:60]`)

| Mode | `lo[61]` (`RNG`) | `lo[60]` (`SD`) | `lo[55:48]` (`SID`) | `lo[41:14]` (`START`) | `hi[41:14]` (`END`) | Effect |
| --- | --- | --- | --- | --- | --- | --- |
| **Flush All / Unlock** | `0` | `0` | `0` | `0` | `0` | Invalidates all TLB entries on the `TRAD` instance and unlocks a frozen TLB after an error |
| **Flush Single SID** | `0` | `1` | `sid` | `0` | `0` | Invalidates all TLB entries belonging to `sid` |
| **Flush IOVA Range** | `1` | `1` | `sid` | `start_page << 14` | `end_page << 14` | Invalidates all entries for `sid` in the **inclusive** page range `[start_page, end_page]` |

Key validation constraints:
- Both `start_page` and `end_page` are 28-bit 16 KiB page numbers (`iova >> 14`, covering the full 42-bit IOVA space), with `start_page <= end_page`.
- The range is **inclusive** of `end_page` (`end_page = ((iova + size + 0x3fff) >> 14) - 1`).
- For multi-instance IOMMUs, issue one `STP` per `TRAD` instance (using each instance's own `0x4604[3:0]` hardware ID), and then execute the synchronization barrier **once** after all instances have been written.

### 3.3 Completion Synchronization (No Polling Loop)

After writing the 128-bit doorbell store(s) to every `TRAD` instance of the IOMMU, software completes the invalidation with a three-instruction barrier sequence:

```text
  DSB ISH              ; ensure doorbell store(s) are ordered before broadcast TLBI
  TLBI VALE1OS, XZR    ; outer-shareable broadcast synchronizing fabric TLBI completion
  DSB OSH              ; wait for outer-shareable completion before reusing pages
```

There is **no busy bit to poll** after a TLBI aperture write. The outer-shareable `TLBI VALE1OS, XZR` followed by `DSB OSH` guarantees that every previously submitted doorbell invalidation has completed across the SoC fabric before software frees or repurposes the unmapped physical pages.

### 3.4 Invalidation Policy and Edge Cases

- **No flush on map:** Generation 3 hardware does **not** cache negative (invalid) page-table entries. Populating a previously invalid PTE never requires a TLB invalidation—only a `DSB` (or write ordering) ensuring the new PTE is visible to the walker before DMA starts. (Overwriting an already-valid PTE—if PTE remapping is permitted—does still require an explicit invalidation.)
- **Flush on unmap:** After clearing PTEs and issuing a `DSB`, flush either the inclusive page range (`RNG=1, SD=1`) when range-flush is enabled, or the entire SID (`RNG=0, SD=1`).
- **No flush on power-up:** Power-up does not need to issue a TLB flush.
- **Global flush on non-retention power-down:** When powering down an IOMMU that does **not** use hardware retention, disable active streams via `0xc20` and then issue a **Flush All** (`RNG=0, SD=0`) through the TLBI aperture.
- **No 3-level alias workaround:** The T8110 pre-v3 flush-by-IOVA aliasing workaround for 3-level tables is completely gone.
- **Coarse Table Cache (CTC) Prefetch Invalidation (`0x600`/`0x604`):** Unchanged in mechanism from T8110, but only required when **all three** conditions hold: (1) `PARAMS_4[4]` (`CTC_PREFETCH`) is `1`, (2) the SID uses 4-level translation, and (3) software just installed a new L1 table pointer into an L0 table entry. In that case, write `(sid << 24) | (l0_idx << 12) | l0_idx` to `TRAD + 0x600` and poll `TRAD + 0x604` bit 0 until it clears. Normal leaf PTE unmaps do **not** touch `0x600`/`0x604`.
- **Legacy `0x80`/`0x84` (`TLB_OP`):** No longer accepts flush commands. It is retained strictly for **diagnostic TLB entry readout** (`op = 2`, writing index/way/set to `0x84`, triggering `0x80`, and polling `0x80[31]`).

---

## 4. Complete Removal of Clock-Protection Hardware

On T8110, certain IOMMU nodes included auxiliary clock-protection or peripheral-gateway (`PIOGW` / GAPF) blocks whose registers had to be coordinated with SoC power-state transitions (writing power-state write-disable entries, locking secondary regions, and observing clock-protection flags before gating clocks).

Generation 3 **removes this entire layer**:
- Peripheral-gateway and clock-protection instance types are not present and are invalid on `dart,gen3`.
- Power-state write-disable entry tables, clock-protection properties, and `no-sleep` / `ignore-secondary` quirks do not exist.
- Power-up and power-down sequences operate directly on `TRAD`, optional `FPAD` (APF), and optional `UMMS` (SMMU) blocks without any clock-gate protection handshake.

---

## 5. Stream Configuration, Bypass Mode, and Translation Tables

### 5.1 Stream Enable / Disable (`0xc00` and `0xc20`)

Identical to T8110:
- `ENABLE_STREAMS` (`0xc00 + 4 * word`, `word = 0..ceil(num_sids/32)-1`): Write `1 << (sid & 31)` to enable stream `sid` (write-1-to-set; reading returns the currently enabled stream bitmap).
- `DISABLE_STREAMS` (`0xc20 + 4 * word`): Write `1 << (sid & 31)` to disable stream `sid` (write-1-to-clear).

Software should issue a `DSB` before writing `DISABLE_STREAMS` when tearing down translation or powering down.

### 5.2 Translation Control Register (`TCR` at `0x1000 + 4 * sid`)

Each stream has a 32-bit `TCR` at `TRAD + 0x1000 + 4 * sid`:

```text
  31                  16 15           8  7  6   4  3  2   1  0
 +----------------------+--------------+---+-----+---+-----+---+
 |       Reserved       | REMAP_TARGET |RMP|  0  |4LV| OBS |EN |
 +----------------------+--------------+---+-----+---+-----+---+
                                         ^         ^    ^    ^
                                         |         |    |    +-- bit 0: TRANSLATE_ENABLE
                                         |         |    +------- bits [2:1]: Obsolete (always 0!)
                                         |         +------------ bit 3: FOUR_LEVELS (1 = 4-level)
                                         +---------------------- bit 7: REMAP_ENABLE
```

| Bits | Field | Gen3 Semantics | Delta vs. T8110 |
| --- | --- | --- | --- |
| `[0]` | `TRANSLATE_ENABLE` | `1` = translate via `TTBR`; `0` = bypass (if `RMP=0`) | Same (reset default is `1`!) |
| `[2:1]` | *(Obsolete)* | **Always `0`** | T8110 `BYPASS_DART` (bit 1) & `BYPASS_DAPF` (bit 2) removed |
| `[3]` | `FOUR_LEVELS` | `1` = 4-level page table (42-bit VA); `0` = 3-level (36-bit VA) | Requires `PARAMS_8[21:16] == 42` when set |
| `[7]` | `REMAP_ENABLE` | `1` = redirect `sid` to `REMAP_TARGET` (mutually exclusive with `EN=1` and bypass) | Same |
| `[15:8]` | `REMAP_TARGET` | 8-bit destination SID (`0..num_sids-1`; cannot equal `sid`) | **Widened to full 8 bits** (`[15:8]`) |

**Unconfigured SID reset state:** Unconfigured SIDs reset to `TCR = 0x1` (`TRANSLATE_ENABLE = 1`, `TTBR = 0`). Because `TTBR.VALID = 0`, any stray DMA on an unconfigured SID immediately triggers a `TTBR invalid` fault rather than bypassing into physical memory.

### 5.3 Bypass Mode and Bypass Filter (BPF) Hardware

This is a critical trap for T8110 driver ports: **do NOT set bits 1 or 2 in `TCR` to enable bypass.**

On Generation 3:
- Bypass filtering is handled by dedicated **Bypass Filter (BPF)** hardware rather than `TCR` bypass bits.
- Before configuring any stream for bypass, verify that `PARAMS_14[13:8]` (`BPF_COUNT`) is **non-zero** (and `PARAMS_4[0]` is `1`). If `BPF_COUNT == 0`, bypass mode cannot be used on that IOMMU.
- To place a stream in bypass mode, write:
  - `TCR[sid] = 0` (`TRANSLATE_ENABLE = 0`, `FOUR_LEVELS = 0`, `REMAP_ENABLE = 0`, bits `[2:1] = 0`)
  - `TTBR[sid] = 0` (`VALID = 0`)
- Any bypass transaction rejected by the BPF hardware raises a fault on that SID with fault code `10` (`0xa`, **BPF reject**).
- When `BPF_COUNT > 0`, locking the IOMMU requires locking BPF registers via bit 6 of `PROTECT` (`0x200`) and `PROTECT_LOCK` (`0x208`).

### 5.4 Translation Table Base Register (`TTBR` at `0x1400 + 4 * sid`)

Unchanged from T8110 (one 32-bit `TTBR` per SID):

```text
  31  30 29                              2  1  0
 +------+---------------------------------+---+--+
 |  0   |         TABLE_PA >> 14          | 0 |V |
 +------+---------------------------------+---+--+
```

- Bit `[0]` (`VALID`): `1` = root page table is valid; must be `0` for bypass and remapped SIDs.
- Bits `[29:2]` (`TABLE_PA >> 14`): 28-bit physical page frame number of the 16 KiB-aligned root table (covering up to 42-bit physical addresses).

### 5.5 Page-Table Walk and Descriptor Format (Unchanged from T8110)

Generation 3 uses the exact same 16 KiB page tables and 64-bit descriptors as T8110:

- **3-level mode (`TCR.FOUR_LEVELS = 0`):** `TTBR` -> L1 (`IOVA[35:25]`, 2048 entries) -> L2 (`IOVA[24:14]`, 2048 entries) -> 16 KiB page (`IOVA[13:0]`), spanning 64 GiB (`2^36`).
- **4-level mode (`TCR.FOUR_LEVELS = 1`, requires `VA_WIDTH == 42`):** `TTBR` -> L0 (`IOVA[41:36]`, 64 entries used of 2048) -> L1 (`IOVA[35:25]`) -> L2 (`IOVA[24:14]`) -> 16 KiB page (`IOVA[13:0]`), spanning 4 TiB (`2^42`).

> **Note on 3-level vs. 4-level selection:** Hardware still supports both 3-level and 4-level page tables on a per-SID basis via `TCR[3]`. However, because shipping Generation 3 platforms expose 42-bit IOVA windows (commonly spanning `1 TiB` to `4 TiB`, well above a single 64 GiB 3-level window), 4-level page-table support is required in practice for full-aperture operation.

Both intermediate table entries (L0/L1) and leaf page-table entries (L2) are 64-bit little-endian values:

```text
  63         52 51         40 39 38 37                  10 9     4  3  2  1  0
 +-------------+-------------+-----+----------------------+-------+--+--+--+--+
 |  SP_START   |   SP_END    |  0  |       PA >> 14       |   0   |RP|WP|UC|V |
 +-------------+-------------+-----+----------------------+-------+--+--+--+--+
```

| Bits | Field | Meaning |
| --- | --- | --- |
| `[0]` | `VALID` | `1` = entry valid |
| `[1]` | `UNCACHEABLE` | `1` = uncacheable / device-like memory attribute (leaf PTE) |
| `[2]` | `WRITE_PROT` | `1` = writes disallowed (leaf PTE) |
| `[3]` | `READ_PROT` | `1` = reads disallowed (leaf PTE) |
| `[37:10]` | `PA >> 14` | 28-bit physical page frame number (next-level table or target page, up to 42-bit PA) |
| `[51:40]` | `SP_END` | 12-bit inclusive 4-byte subpage end offset (`(end_byte >> 2)`, leaf PTE; `0xfff` for full page) |
| `[63:52]` | `SP_START` | 12-bit inclusive 4-byte subpage start offset (`(start_byte >> 2)`, leaf PTE; `0x000` for full page) |

Subpage bounds enforcement is active only on hardware with `PARAMS_0[31] == 1`; violating `[SP_START, SP_END]` raises fault code `7` (**region protect**).

---

## 6. Fault Reporting, Interrupts, and Per-SID Error Banks

Legacy T8110 error registers (`0x100` `ERROR`, `0x104` `ERROR_DISABLE`, `0x170`/`0x174` `ERROR_ADDR`, `0x1c0` `ERROR_STREAMS`) **do not exist** on Generation 3. They are replaced by a two-level structure: a compact pending-SID bitmap at `0x4000` and dedicated 64-byte per-SID fault banks starting at `0x8000`.

### 6.1 Global Interrupt Control and Pending Bitmap (`0x4000`–`0x4060`)

| Offset | Width | Access | Name | Meaning |
| --- | --- | --- | --- | --- |
| `0x4000 + 4*w` | 32-bit × `ceil(num_sids/32)` | R/W1C | `EXCEPTION_STATUS[w]` | Pending exception bitmap (up to 8 words, `0x4000..0x401c`). Bit `sid & 31` in word `sid >> 5` is `1` when `sid` has a pending fault. Write `1` to clear. |
| `0x4020 + 4*w` | 32-bit × `ceil(num_sids/32)` | RO | `EXCEPTION_AUX0[w]` | Auxiliary per-SID exception status/mask bitmap (`0x4020..0x403c`) |
| `0x4040 + 4*w` | 32-bit × `ceil(num_sids/32)` | RO | `EXCEPTION_AUX1[w]` | Secondary per-SID exception bitmap (`0x4040..0x405c`) |
| `0x4060` | 32-bit | RW | `ERROR_INT_MASK` | Global error interrupt mask: write `0x0` to enable (unmask) error interrupts; write `0xffffffff` to disable (mask) them. |

### 6.2 Per-SID 64-Byte Fault Capture Bank (`0x8000 + sid * 0x40`)

Every implemented Stream ID `sid` (`0..255`) owns an independent 64-byte register bank spanning `0x8000` through `0xbfff`:

```text
  Offset from (0x8000 + sid * 0x40)
  +0x00  ERROR_SID_SUMMARY     32-bit fault summary (code, source, R/W, table level)
  +0x04  ERROR_SID_INFO        32-bit auxiliary error status word
  +0x08  ERROR_ADDRESS_LO      32-bit faulting address bits [31:0]
  +0x0c  ERROR_ADDRESS_HI      32-bit faulting address bits [63:32]
  +0x10  ERROR_SMMU_INFO0      32-bit SMMU fault info word 0 (valid when source != 0)
  +0x14  ERROR_SMMU_INFO1      32-bit SMMU fault info word 1 (valid when source != 0)
  +0x18  ERR_SID_AXI_ID[0]     32-bit AXI transaction ID word 0
  +0x1c  ERR_SID_AXI_ID[1]     32-bit AXI transaction ID word 1
  +0x20  ERR_SID_AXI_USER[0]   32-bit AXI user attribute word 0
   ...          ...
  +0x3c  ERR_SID_AXI_USER[7]   32-bit AXI user attribute word 7
```

Because each SID has its own bank, simultaneous faults from different devices or streams never clobber one another's faulting address or AXI metadata.

### 6.3 Decoding `ERROR_SID_SUMMARY` (`0x8000 + sid * 0x40 + 0x00`)

```text
  31              14 13   12 11 10   9   8  7     4 3         0
 +------------------+-------+--+------+----+-------+-----------+
 |     Reserved     | LEVEL | 0| SRC  | RW |   0   |   CODE    |
 +------------------+-------+--+------+----+-------+-----------+
```

- **Source (`bits [10:9]`):**
  - `00` (`(summary & 0x600) == 0`): Fault originated in the **translation block (`TRAD`)**.
  - Non-zero (`(summary & 0x600) != 0`): Fault originated in the paired **SMMU (`UMMS`)**; `ERROR_SMMU_INFO0` (`+0x10`) and `ERROR_SMMU_INFO1` (`+0x14`) carry additional SMMU fault details.
- **Access Direction (`bits [10:8]`):**
  - For translation-block faults (`[10:9] == 0`), **bit 8** directly indicates direction: `0` = Read, `1` = Write.
  - Across both translation-block and SMMU faults, the access is a **Write** when `(summary & 0x700) != 0x400` and `(summary & 0x500) != 0` (i.e., `[10:8]` in `{1, 3, 5, 6, 7}`), and a **Read** otherwise (`[10:8]` in `{0, 2, 4}`).
- **Translation Level (`bits [13:12]`):** Meaningful when `CODE == 0` and source is `TRAD`:
  - `0`: `TTBR` invalid
  - `1`: `L0` (coarse table entry) invalid
  - `2`: `L1` (segment table entry) invalid
  - `3`: `L2` (leaf page-table entry) invalid

#### Fault Code Table (`ERROR_SID_SUMMARY[3:0]`)

| Code | Hex | Fault Name | Meaning |
| --- | --- | --- | --- |
| `0` | `0x0` | Invalid table entry | Unmapped or invalid entry at level `ERROR_SID_SUMMARY[13:12]` (`0`=TTBR, `1`=L0, `2`=L1, `3`=L2) |
| `1` | `0x1` | Write protect | Write access rejected by leaf PTE `WRITE_PROT` bit |
| `2` | `0x2` | Read protect | Read access rejected by leaf PTE `READ_PROT` bit |
| `3` | `0x3` | Drop protect | Access rejected by drop-protection rule |
| `4` | `0x4` | AXI decode error | Downstream AXI decode error (table walk or transaction) |
| `5` | `0x5` | AXI bus error | Downstream AXI slave/bus error |
| `6` | `0x6` | Fill region error | Access violated fill-region protection |
| `7` | `0x7` | Subpage region protect | Access fell outside leaf PTE `[SP_START, SP_END]` bounds (`PARAMS_0[31] == 1`) |
| `8` | `0x8` | CTRR write protect | Write hit a read-only CTRR-protected physical region |
| `9` | `0x9` | APF reject | Physical address rejected by Address Protection Filter (`FPAD`) |
| `10` | `0xa` | BPF reject | Bypass transaction rejected by Bypass Filter (BPF) hardware |
| `11` | `0xb` | STT mismatch | Paired SMMU Stream Translation Table mismatch |
| `12` | `0xc` | STT flush fault | Paired SMMU Stream Translation Table access during flush |
| `13` | `0xd` | External exception | External exception reflected into the IOMMU |
| `14` | `0xe` | Illegal SID | Transaction arrived with an out-of-range or illegal Stream ID |

*(Note: For codes `9` (`APF reject`) and `10` (`BPF reject`), `ERROR_ADDRESS` is a physical/bus address rather than a translated IOVA.)*

### 6.4 Handling and Clearing Faults (Including `DIAG_CONFIG` Unlock)

Register `0x210` (`DIAG_CONFIG`, same offset as T8110) controls error freeze behavior:
- **Bit 0 (`0x1`):** Diagnostic halt flag (asserted by software before halting on hardware poll timeouts).
- **Bit 1 (`0x2`):** **Freeze/Lock TLB on error.** When this bit is `1`, hardware freezes the TLB upon taking a fault so diagnostic state remains stable.

To service a fault interrupt on each `TRAD` instance:
- Read all `ceil(num_sids / 32)` words of `EXCEPTION_STATUS` (`0x4000 + 4 * w`). If every word is zero across all `TRAD` instances, the interrupt is not from this IOMMU.
- For each set bit `sid` in `EXCEPTION_STATUS`: read `0x8000 + sid * 0x40` (`SUMMARY`, `INFO`, `ADDR_LO`, `ADDR_HI`, and optionally `SMMU_INFO0/1`, `AXI_ID`, `AXI_USER`) and log/handle the fault.
- Acknowledge the serviced SIDs by writing the read status word(s) back to `0x4000 + 4 * w` (write-1-to-clear).
- Check `TRAD + 0x210`: if **bit 1 (`0x2`) is set**, you **must** issue a **Flush All / Unlock** (`lo[61:60] = 0`) through the TLBI aperture (followed by the `dsb ish; tlbi vale1os, xzr; dsb osh` barrier) to unfreeze the TLB after clearing `EXCEPTION_STATUS`.

---

## 7. APF, Lockout, Bandwidth Limiting, Performance Counters, and Tunables

### 7.1 Address Protection Filter (`FPAD` / APF)

Each APF instance (`FPAD`) contains up to `PARAMS_4[15:8]` filter slices, laid out at a 64-byte (`0x40`) stride per slice `n`:

| Offset from `FPAD + n * 0x40` | Width | Valid Bits / Mask | Purpose | Delta vs. T8110 |
| --- | --- | --- | --- | --- |
| `+0x00` | 32-bit | `0x00000333` | Slice control (mode, read/write/enable flags) | Same |
| `+0x08` | 32-bit | `0xfffffffc` | Start physical address `[31:0]` (4-byte aligned) | Same |
| `+0x0c` | 32-bit | `0x000003ff` | Start physical address `[41:32]` (10 bits) | **Widened** from 4 bits (`0xf`, 36-bit PA) to 10 bits (42-bit PA) |
| `+0x10` | 32-bit | `0xfffffffc` | End physical address `[31:0]` (4-byte aligned) | Same |
| `+0x14` | 32-bit | `0x000003ff` | End physical address `[41:32]` (10 bits) | **Widened** from 4 bits (`0xf`, 36-bit PA) to 10 bits (42-bit PA) |
| `+0x20..+0x3c` | 32-bit × `ceil(num_sids/32)` | 32 bits/word | 256-bit SID permission bitmap (up to 8 words) | Single contiguous 256-bit bitmap |

Configuration order for each slice: program `+0x08`, `+0x0c`, `+0x10`, `+0x14`, and the SID bitmap words `+0x20..+0x3c` **before** enabling the slice via `+0x00`. Once all slices are programmed, lock the APF by writing bit 2 (`0x4`) to `TRAD + 0x200` (`PROTECT`) and `TRAD + 0x208` (`PROTECT_LOCK`).

### 7.2 Register Write-Protection and Lockout (`0x200` and `0x208`)

`TRAD + 0x200` (`PROTECT`, write-disable) and `TRAD + 0x208` (`PROTECT_LOCK`, sticky lock until reset) protect critical IOMMU register groups. A group is considered locked only when its bit is set in **both** `0x200` and `0x208`.

| Bit | Mask | Protected Group | Gen3 Lock Requirement |
| --- | --- | --- | --- |
| `0` | `0x001` | Core `TCR` / `TTBR` translation config | Mandatory when locked (same as T8110) |
| `2` | `0x004` | Paired APF (`FPAD`) slice registers | Mandatory when APF is active and locked |
| `3`–`4` | `0x018` | TrustZone tagger registers (`0x500..0x548`) | Mandatory when `PARAMS_4[2] == 1` |
| `5` | `0x020` | Gen3 control / configuration group | **New mandatory lock bit** when locked |
| `6` | `0x040` | Bypass Filter (BPF) configuration | **New mandatory lock bit** when `PARAMS_14[13:8] != 0` |
| `7` | `0x080` | Gen3 control / configuration group | **New mandatory lock bit** when locked |
| `8` | `0x100` | Client partition registers (`0x800..0xbff`) | **New mandatory lock bit** when `PARAMS_0[29] == 1` |

When checking whether an IOMMU was locked by boot firmware, note that if bit 0 is set, bits 5 and 7 (plus bit 6 if BPF is present, and bit 8 if client partitions are supported) are also expected to be set consistently in `(PROTECT & PROTECT_LOCK)`.

### 7.3 Per-AXI-Port Bandwidth Limiting (`0x240` and `0x250`)

T8110's three global transaction-limit registers (`0x228` `TLIMIT`, `0x22c` `TEQRESERVE`, `0x230` `TRANS`) are **removed**. Generation 3 replaces them with per-AXI-port registers sized by `PARAMS_4`:

- **AXI Read Port Limiters:** `TRAD + 0x240 + 4 * r`, for `0 <= r < PARAMS_4[18:16]` (up to 4 ports, `0x240..0x24c`).
- **AXI Write Port Limiters:** `TRAD + 0x250 + 4 * w`, for `0 <= w < PARAMS_4[22:20]` (up to 4 ports, `0x250..0x25c`).

When clamping bandwidth limits (for example, during low-bandwidth or QoS throttling), write `0xffffc0f8` to every implemented read and write port limiter register across all `TRAD` instances.

### 7.4 Relocated Performance Monitoring Block (`0x4200`–`0x44ff`)

T8110's performance registers (`0x700`–`0x788`) are removed and relocated into the `0x4200`–`0x44ff` region:

| Offset | Access | Purpose |
| --- | --- | --- |
| `0x4200` (+ `4*w`) | RW | Performance monitoring enable / per-SID enable bitmap (`0x0` disables; `0xffffffff` followed by per-SID active mask words enables) |
| `0x4204` | R/W1C | Performance interrupt status (bits `[2:0]`; write `0xffffffff` or `mask & 0x7` to clear) |
| `0x4240 + 4*w` | RO | Client partition status bitmap (`ceil(num_clients/32)` words, present when `PARAMS_0[29] == 1`) |
| `0x4308`, `0x4348`, `0x4388` | RW | Performance counter configuration registers (3 words; saved across power-down and restored on power-up if counters are enabled) |
| `0x4400 + 0x40*k` | RO | Per-block performance counter 0 (`0 <= k < PARAMS_C[31:28]`, up to 8 blocks) |
| `0x4408 + 0x40*k` | RO | Per-block performance counter 1 |
| `0x4410 + 0x40*k` | RO | Per-block performance counter 2 |

### 7.5 New Control and Tunable Register Ranges

In addition to `0x4604[3:0]` (the 4-bit TLBI hardware routing ID), Generation 3 introduces new hardware tunable register ranges programmed from platform device-tree tunables during power-up (only on unlocked instances):

- **Retained from T8110:** `0x20c`, `0x214..0x224` (note `0x210` is `DIAG_CONFIG`, not a tunable), `0x240..0x25c`, `0x300..0x358`, `0x608..0x60c`, `0x800..0xbff` (if `PARAMS_0[29] == 1`), `0x1800..0x19f0`.
- **Removed from T8110:** `0x228`, `0x22c`, `0x230`.
- **New on Generation 3:** `0x260`, `0x270`, `0x4600`, `0x4604`, `0x4700..0x477c`, `0x4800..0x482c`, `0x4900..0x490c`.

*(Note: Platform tunables on shipping M6 silicon commonly set bit 1 of `0x4600` across Generation 3 IOMMUs.)*

### 7.6 Paired Stream MMU (`UMMS`)

When a Generation 3 IOMMU includes a paired `UMMS` block (e.g., external display pipelines), the SMMU register block (`0x4000` bytes) retains the same diagnostic Stream Translation Table (STT) interface as T8110:
- Total STT entries are advertised in `TRAD + 0x18[15:0]`.
- Writing an STT index (`index & 0xffff`) to `UMMS + 0x80` and polling `TRAD + 0x80[31]` loads the 128-bit STT entry into `UMMS + 0x88` (lo) and `UMMS + 0x90` (hi).
- SMMU faults are surfaced through the paired `TRAD` instance's `EXCEPTION_STATUS` (`0x4000`) and per-SID fault bank (`0x8000 + sid * 0x40`) with `ERROR_SID_SUMMARY[10:9] != 0`, populating `ERROR_SMMU_INFO0/1` at `+0x10/+0x14`.

---

## 8. Hardware Lifecycle and Programming Sequences

### 8.1 Initial Probe and Capability Check

- Map every `TRAD` register block (verify region size is at least `0xc000`, so `0x4000` and `0x8000 + num_sids * 0x40` are accessible), plus optional `FPAD` and `UMMS` blocks (`0x4000` each).
- Map the shared global TLBI aperture page (`/arm-io/dart-tlbi-aperture`, `0x4000` bytes) once for the system, and read this node's 64-bit `tlbi-aperture-offset` property.
- Read `PARAMS_0`..`PARAMS_18` from each `TRAD` instance:
  - Verify `PARAMS_8[15:0]` is a supported Gen3 revision (`0x300`, `0x302`, or `0x303`) and matches across all `TRAD` instances.
  - Verify `PARAMS_0[27:24] == 14` (16 KiB pages).
  - Record `va_width = PARAMS_8[21:16]`, `pa_width = PARAMS_8[29:24]`, `num_sids = PARAMS_C[8:0]`, `bpf_count = PARAMS_14[13:8]`, `rd_ports = PARAMS_4[18:16]`, `wr_ports = PARAMS_4[22:20]`, and `ctc_prefetch = PARAMS_4[4]`.
  - Record each `TRAD` instance's 4-bit TLBI hardware routing ID from `TRAD + 0x4604[3:0]`.
  - Check `(PROTECT & PROTECT_LOCK) & 1` (`0x200` and `0x208`) to determine if boot firmware locked the IOMMU.

### 8.2 Power-Up / Reset Bring-Up Sequence

For each `TRAD` instance (assuming the block is unlocked; on locked blocks, verify expected state rather than writing locked registers):

- Write `DIAG_CONFIG` (`0x210`) with the desired error-freeze policy (typically `0x0` for normal OS fault handling, or `0x2` to freeze TLB on fault).
- Apply any platform-supplied register tunables for this `TRAD` instance.
- Re-read and cache the 4-bit hardware routing ID from `TRAD + 0x4604[3:0]`.
- Program `TCR` (`0x1000 + 4 * sid`) and `TTBR` (`0x1400 + 4 * sid`) for every configured stream:
  - **Translating stream:** set `TTBR` (`(root_pa >> 14) << 2 | 1`) and `TCR` (`1 | (four_level ? 8 : 0)`).
  - **Bypass stream:** verify `bpf_count > 0`; set `TTBR = 0` and `TCR = 0`.
  - **Remapped stream:** set `TTBR = 0` and `TCR = 0x80 | (target_sid << 8)`.
  - **Disabled / unused stream:** set `TTBR = 0` and `TCR = 1` (translation enabled with invalid TTBR so stray DMA faults cleanly).
- If a paired APF (`FPAD`) is present, program all APF slices (`+0x08..+0x3c`, then `+0x00`) and lock via `TRAD + 0x200 = 0x4`, `TRAD + 0x208 = 0x4`.
- Clear any stale exception bits by reading and writing back `EXCEPTION_STATUS` (`0x4000 + 4 * w`) and writing `0xffffffff` to `0x4204`, then unmask error interrupts by writing `0x0` to `ERROR_INT_MASK` (`0x4060`).
- If performance counters are enabled, restore `0x4308`, `0x4348`, `0x4388`, clear `0x4204 = 0xffffffff`, and write `0x4200` enable registers.
- Enable the active streams by writing the stream bitmap words to `ENABLE_STREAMS` (`0xc00 + 4 * w`).
- No TLB flush is required at the end of power-up (though a reset bring-up from an unknown state may issue a single global Flush All via the TLBI aperture before enabling DMA).

### 8.3 Power-Down Sequence

Generation 3 distinguishes between **retention** power-downs (where hardware retains register state and TLB contents across clock/power gating) and **non-retention** power-downs:

- Mask error interrupts on every `TRAD` instance by writing `0xffffffff` to `ERROR_INT_MASK` (`0x4060`).
- Clear any pending exception bits (`0x4000 + 4 * w`, read-then-write-back) and performance interrupt bits (`0x4204 = 0xffffffff`).
- If performance counters are enabled, save `0x4308`, `0x4348`, `0x4388` and write `0x0` to `0x4200`.
- Save the currently enabled stream bitmaps from `ENABLE_STREAMS` (`0xc00 + 4 * w`).
- **If non-retention:**
  - Execute a `DSB`, disable all active translating streams by writing their bits to `DISABLE_STREAMS` (`0xc20 + 4 * w`), and issue a **Flush All** (`lo[61:60] = 0`) through the TLBI aperture (followed by `dsb ish; tlbi vale1os, xzr; dsb osh`).
- **If hardware retention is enabled:** leave streams enabled and skip the `DISABLE_STREAMS` + Flush All steps so hardware preserves translation state across sleep.

---

## 9. Unified Register Map and Driver Porting Checklist

### 9.1 Generation 3 `TRAD` Register Map (With T8110 Comparison)

| Offset | Name | Width | Access | Status vs. T8110 |
| --- | --- | --- | --- | --- |
| `0x000` | `PARAMS_0` | 32-bit | RO | Same (`[29]` client partitions, `[31]` subpage prot) |
| `0x004` | `PARAMS_4` | 32-bit | RO | Extended (`[18:16]` AXI RD ports, `[22:20]` AXI WR ports) |
| `0x008` | `PARAMS_8` | 32-bit | RO | Version `[15:0]` is `0x300`/`0x302`/`0x303`; `[21:16]` VA, `[29:24]` PA |
| `0x00c` | `PARAMS_C` | 32-bit | RO | Extended (`[8:0]` SIDs, `[24:16]` clients, `[31:28]` perf blocks) |
| `0x014` | `PARAMS_14` | 32-bit | RO | **New** (`[13:8]` BPF count) |
| `0x018` | `PARAMS_18` | 32-bit | RO | Same (`[15:0]` SMMU STT entry count) |
| `0x080`–`0x0a0` | `TLB_DIAG_OP` / `DATA` | 32-bit | RW | **Changed** — diagnostic TLB query (`op = 2`) only; not for invalidation |
| `0x100`–`0x1fc` | *(Legacy Error Block)* | — | — | **Removed** (moved to `0x4000` & `0x8000`) |
| `0x200` | `PROTECT` | 32-bit | RW | Extended lock bits (`0, 2, 3, 4, 5, 6, 7, 8`) |
| `0x208` | `PROTECT_LOCK` | 32-bit | RW | Extended sticky lock bits matching `0x200` |
| `0x210` | `DIAG_CONFIG` | 32-bit | RW | Same (`[0]` halt, `[1]` freeze TLB on error) |
| `0x228`–`0x230` | *(Legacy TLIMIT/TRANS)* | — | — | **Removed** (replaced by `0x240`/`0x250`) |
| `0x240 + 4*r` | `AXI_RD_LIMIT[r]` | 32-bit | RW | **New** per-read-port BW limiter (`r < PARAMS_4[18:16]`, clamp `0xffffc0f8`) |
| `0x250 + 4*w` | `AXI_WR_LIMIT[w]` | 32-bit | RW | **New** per-write-port BW limiter (`w < PARAMS_4[22:20]`, clamp `0xffffc0f8`) |
| `0x260`, `0x270` | Tunable control regs | 32-bit | RW | **New** tunable offsets |
| `0x300`–`0x358` | Arbiter / clock tunables | 32-bit | RW | Same (12 regs at stride `0x08`) |
| `0x500`–`0x548` | TrustZone tagger regs | 32-bit | RW | Same (present when `PARAMS_4[2] == 1`, locked by `PROTECT[4:3]`) |
| `0x600`–`0x60c` | CTC prefetch invalidation | 32-bit | RW | Same (present when `PARAMS_4[4] == 1`; L0-to-L1 install only) |
| `0x700`–`0x788` | *(Legacy Perf Block)* | — | — | **Removed** (moved to `0x4200`–`0x44ff`) |
| `0x800 + 4*c` | Client partition regs | 32-bit | RW | Same (`PARAMS_0[29] == 1`, locked by `PROTECT[8]`) |
| `0xc00 + 4*w` | `ENABLE_STREAMS[w]` | 32-bit | RW1S | Same (up to 8 words for 256 SIDs) |
| `0xc20 + 4*w` | `DISABLE_STREAMS[w]` | 32-bit | W1C | Same (up to 8 words for 256 SIDs) |
| `0x1000 + 4*s` | `TCR[s]` | 32-bit | RW | **Changed** (`[2:1]` always 0; `[15:8]` 8-bit remap target) |
| `0x1400 + 4*s` | `TTBR[s]` | 32-bit | RW | Same (1 TTBR/SID; `[29:2]` `PA>>14`, `[0]` valid) |
| `0x1800`–`0x19f0` | Extended tunables | 32-bit | RW | Same |
| `0x4000 + 4*w` | `EXCEPTION_STATUS[w]` | 32-bit | R/W1C | **New** (up to 8 words, `0x4000..0x401c`) |
| `0x4020 + 4*w` | `EXCEPTION_AUX0[w]` | 32-bit | RO | **New** auxiliary per-SID exception bitmap |
| `0x4040 + 4*w` | `EXCEPTION_AUX1[w]` | 32-bit | RO | **New** secondary per-SID exception bitmap |
| `0x4060` | `ERROR_INT_MASK` | 32-bit | RW | **New** (`0x0` = enabled, `0xffffffff` = masked) |
| `0x4200` | `PERF_ENABLE` | 32-bit | RW | **New** (relocated perf enable & per-SID mask) |
| `0x4204` | `PERF_INT_STATUS` | 32-bit | R/W1C | **New** (relocated perf interrupt status, bits `[2:0]`) |
| `0x4240 + 4*w` | `CLIENT_PART_STATUS[w]` | 32-bit | RO | **New** (present when `PARAMS_0[29] == 1`) |
| `0x4308`, `0x4348`, `0x4388` | `PERF_CFG[0..2]` | 32-bit | RW | **New** (saved/restored across power cycles) |
| `0x4400 + 0x40*k` | `PERF_CNT[k]` (`+0,+8,+10`) | 32-bit | RO | **New** (`k < PARAMS_C[31:28]`, up to 8 blocks) |
| `0x4600` | Gen3 control tunable | 32-bit | RW | **New** (bit 1 commonly set by platform tunables) |
| `0x4604` | `TLBI_HW_ID` | 32-bit | RO/RW | **New** (`[3:0]` = 4-bit hardware ID for TLBI aperture) |
| `0x4700`–`0x490c` | Extended Gen3 tunables | 32-bit | RW | **New** (`0x4700..0x477c`, `0x4800..0x482c`, `0x4900..0x490c`) |
| `0x8000 + 0x40*s` | `ERR_SID_BANK[s]` | 64 B × 256 | RO | **New** per-SID fault summary, address, SMMU info, AXI ID/USER |

### 9.2 Practical Checklist for Extending a T8110 IOMMU Driver (`apple-dart`)

An existing T8110 driver already has the entire page-table implementation (`io-pgtable-dart` 16 KiB 3-level and 4-level formats), `TTBR` encoding, `ENABLE_STREAMS` / `DISABLE_STREAMS`, and multi-stream domain management. Extending it to Generation 3 requires **seven targeted additions**:

- **MMIO size validation:** Raise the minimum `TRAD` MMIO size check from `0x4000` to `0xc000` (or `0x8000 + num_sids * 0x40`) so `0x4000` and `0x8000+` are safely mapped.
- **Global TLBI aperture binding:** Map the shared `/arm-io/dart-tlbi-aperture` MMIO page (shared across all Gen3 IOMMU driver instances), parse each IOMMU's `tlbi-aperture-offset`, and read each `TRAD` instance's 4-bit hardware ID from `0x4604[3:0]`.
- **New `invalidate_tlb` implementation:** Replace `0x80` polling with an `STP` 128-bit store to `tlbi_base + (tlbi_aperture_offset & ~3)` per `TRAD` instance, followed by `dsb ish; tlbi vale1os, xzr; dsb osh`. Support both Flush-SID (`[61:60]=01`) and Flush-IOVA-Range (`[61:60]=11`), and omit `iotlb_sync_map` flushes on newly populated PTEs.
- **CTC prefetch hook (if `PARAMS_4[4]`):** When allocating and linking a new L1 table into an L0 table in 4-level mode, invalidate the CTC entry via `0x600`/`0x604`.
- **Bypass configuration (`tcr_bypass`):** Set `tcr_bypass = 0` (never set bits 1 or 2), clear `TTBR` to `0` when attaching an identity/bypass domain, and gate `supports_bypass` on **both** `PARAMS_4[0]` and `(PARAMS_14[13:8] != 0)`.
- **New reset and IRQ handler:** Replace `0x100`/`0x104`/`0x170`/`0x174`/`0x1c0` with `0x4000..0x401c` (W1C per-SID pending bitmap), `0x4060` (`0` to unmask, `0xffffffff` to mask), and per-SID fault decoding from `0x8000 + sid * 0x40` (`SUMMARY`, `ADDR_LO`, `ADDR_HI`, and fault codes `0..14`). If `0x210[1]` is set, issue a global TLBI unlock after clearing `0x4000`.
- **No clock-protection logic:** Do not look for or manage gateway/clock-protection sub-blocks on `dart,gen3`.
