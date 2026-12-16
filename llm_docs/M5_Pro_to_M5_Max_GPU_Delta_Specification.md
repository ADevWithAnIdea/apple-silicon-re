# M5 Pro (G17S) to M5 Max (G17C) GPU Hardware & Firmware ABI Delta Specification

**Target Platform:** T6050 SoC — M5 Pro (`G17S`, 2-cluster / 20-core) to M5 Max (`G17C`, 4-cluster / 40-core, including binned 32-core / 6-MCC variants)
**Target Firmware Baseline:** Production release 27.3 (firmware ABI version words `[0x04c0, 0x872e, 0x4339, 0x0c8e]`)
**Scope:** Complete clean-room hardware, MMIO/PIO, firmware shared-memory, compute/render buffer sizing, register, power/thermal/sensor, device-tree, and null-pointer delta specification relative to a working M5 Pro (`G17S`) implementation.

---

## 1. Executive Summary

Moving from M5 Pro (`G17S`) to M5 Max (`G17C`) under the 27.3 production firmware ABI does **not** change the dual-coprocessor boot protocol, UAT page-table architecture, queue/channel topology, completion-queue topology, descriptor struct sizes, or wire framing. Both parts are single-die (`num_dies = 1`, chip ID `0x6050`) and run the same firmware ABI version words `[0x04c0, 0x872e, 0x4339, 0x0c8e]`.

The delta consists of five concrete areas:

1. **Chip Identity, Core Mask & Firmware Slice:** Hardware variant changes from `0x03` to `0x04` (core ID `0x18` -> `0x19`), doubling clusters (`2 -> 4`), maximum shader cores (`20 -> 40`), memory cache controllers (`4 -> 8` full, `6` binned), and AFR blocks (`2 -> 4`). The active-core fuse mask exceeds 32 bits (up to bit 39), so 32-bit reads/writes of the core mask are insufficient. The bootloader loads the `a000` firmware slice (instead of `a010`) into the primary and secondary GPU management coprocessors.
2. **PIO / MMIO Aperture Expansion (3 Slots Grow, 0 Null Slots Become Populated):** Exactly three existing multi-bank PIO slots gain additional physical banks — memory-cache registers (`4 -> 8` full or `6` binned), AFR registers (`2 -> 4`), and per-cluster DVFM registers (`2 -> 4`). Because firmware PIO apertures are packed sequentially in TTBR1 starting at `0xffff_fc21_8000_0000` with 1-page (`0x4000`) guard gaps, every subsequent PIO virtual address shifts upward.
3. **Zero-to-Non-Zero Field Population:** No previously null pointer in the initialization root, main configuration block, channel table, completion-queue table, or render/compute descriptors becomes non-null on M5 Max. Every currently-zero entry that becomes populated on M5 Max is either (a) the additional physical bank entries inside the three expanded PIO slots, (b) the upper 32 bits of the 64-bit active-core mask, (c) cluster 2–3 and AFR 2–3 bitmask words inside the 320-bit thermal telemetry masks, or (d) cluster 2–3 floating-point leakage entries.
4. **Compute & Render Buffer Growth (Hardcoded Offset Overflows):** Doubling clusters (`2 -> 4`) and max cores (`20 -> 40`) doubles the compute operand state region (`0x4_0000 -> 0x8_0000`), operand block size (`4 MiB -> 8 MiB`), native mesh object payload buffer (`512 KiB -> 1 MiB`), and render per-cluster scratch buffers (`0x1c948` `0x0c80 -> 0x1280`, `0x1c888` `0x0b80 -> 0x1700`), and updates the vertex segment control register `0x1c890` (`0x20_0440 -> 0x28_0540`). Any driver layout that hardcodes M5 Pro sub-offsets for compute operand banks or render cluster metadata will overflow on M5 Max.
5. **Power, Thermal, Leakage & Device-Tree Tuning:** Updated thermal telemetry bitmasks, per-cluster leakage scaling (4 clusters), updated GPU/AFR voltage-dependent leakage polynomial tables, higher clock-scaling power caps (`21.7` / `38,600 mA` vs `12.29` / `24,800 mA`), controller tunable change (`3000 -> 2000`), and device-tree overlay deltas (`mgpu-count-per-die`, `active-mcc-bit-vector`, `disable-vlpm-feature`).

---

## 2. Null-Pointer & Zero-Field Audit

A primary bring-up question is which currently-null (`0`) pointers or zeroed slots in M5 Pro data structures become populated on M5 Max, and which must **remain zero**.

### 2.1 Zero / Empty Slots That Become Populated on M5 Max

| Structure / Region | Offset / Slot | M5 Pro (`G17S`) | M5 Max (`G17C`) | Notes |
| --- | --- | --- | --- | --- |
| PIO Slot 3 physical bank array (`MCache`) | Banks `[4..7]` | `0` (4 banks) | `0x22_2810_4000` .. `0x22_2e10_4000` (full 8-MCC); 2 extra banks on 6-MCC bins | Selected by set bits in `active-mcc-bit-vector`; see Section 4.1. |
| PIO Slot 20 physical bank array (`AFR`) | Banks `[2..3]` | `0` (2 banks) | `0x23_0340_0000`, `0x23_0360_0000` | Always 4 banks on `G17C`. |
| PIO Slot 24 physical bank array (`DVFM`) | Banks `[2..3]` | `0` (2 banks) | `0x23_00ee_0000`, `0x23_00ef_0000` | One 64 KiB bank per cluster (4 clusters). |
| Hardware data active-core mask upper word | `hwdata + 0x2680` (`u32`) | `0x0000_0000` | Up to `0x0000_00ff` (bits `[39:32]`) | Part of 128-bit core mask at `hwdata + 0x267c..0x268b`. |
| GPU thermal fast-die 320-bit sensor mask | `hwdata + 0x76b0`, `+0x76b4` | `0x0`, `0x0` | `0x6fcc_3fcc`, `0x6fcc_3fcc` | Clusters 2 and 3; see Section 8.1. |
| Thermal hotspot / high-temp 320-bit mask | `hwdata + 0x9f60`, `+0x9f64` | `0x0`, `0x0` | `0x6fcc_3fcc`, `0x6fcc_3fcc` | Plus `+0x9f54` changes `0x3 -> 0x303`. |
| Thermal telemetry enabled 320-bit mask | `hwdata + 0xd618`, `+0xd61c` | `0x0`, `0x0` | `0x6fcc_3fcc`, `0x6fcc_3fcc` | Plus `+0xd60c` changes `0x3 -> 0x303`. |
| Per-cluster GPU leakage array (`float[4]`) | `hwdata + 0x17568`, `+0x1756c` | `0.0f`, `0.0f` | Populated from fuse block `0x23_8837_4000` | Clusters 2 and 3; see Section 8.2. |
| Per-cluster SRAM leakage array (`float[4]`) | `hwdata + 0x175e8`, `+0x175ec` | `0.0f`, `0.0f` | Populated from `0x23_8837_419c` (`/ 4.0`) | Clusters 2 and 3; see Section 8.2. |

### 2.2 Null / Zero Pointers That MUST Remain Null on M5 Max

All of the following remain `0` / `NULL` on M5 Max (`G17C`). Populating dual-die slots on a single-die M5 Max is invalid:

| Structure / Region | Null Field / Slot | Status on M5 Max | Why It Stays Null |
| --- | --- | --- | --- |
| PIO table (`hwdata + 0x0640..0x0fa0`) | Slot 13 (`0x0848`) — secondary neural-engine doorbell (`0x45_0965_c000`) | **NULL (`0`)** | Dual-die (`0x1a`) only. |
| PIO table (`hwdata + 0x0640..0x0fa0`) | Slot 59 (`0x0f78`) — die-to-die interconnect AFR registers (4 banks × `0x60000`) | **NULL (`0`)** | Dual-die (`0x1a`) only. |
| PIO table (`hwdata + 0x0640..0x0fa0`) | All other 24 empty slots among the 60 entries | **NULL (`0`)** | Unused on both `G17S` and `G17C`. |
| Initialization root (secondary) | `status_b` pointer | **NULL (`0`)** | Secondary coprocessor does not take a `status_b` pointer on `G17S` or `G17C`. |
| Main configuration block (primary) | `channels[15]` state `[1..2]` & ring; `channels[16]`; `regions[3]`; offset `+0x2f8` | **NULL (`0`)** | Unchanged between `G17S` and `G17C`. |
| Main configuration block (secondary) | `channels[0..11]`; `channels[15]` state `[1..2]` & ring; `channels[16]`; `regions[0..3].address`; offset `+0x2f8` | **NULL (`0`)** | Unchanged between `G17S` and `G17C`. |
| Always-on telemetry identifiers | `hwdata + 0x16ddc`, `+0x16de0` (`RT2g`, `RT3g`) and `+0x16e20` (`RT1r`) | **NULL (`0`)** | Dual-die (`0x1a`) only; M5 Max uses the same 3 entries (`RT0g`, `RT1g`, `RT0r`) as M5 Pro. |
| Completion queues (`hwdata + 0x2740..0x27bf`) | All 4 entries | **Already non-NULL** | All 4 queues are already populated on `G17S` and unchanged on `G17C`. |
| Tiling / Fragment / Compute descriptors | All descriptor pointers & register list slots | **No new pointers** | Cluster tilemap (`0x1c041`/`0x1c9d0`) and cluster layer metadata (`0x1c089`/`0x1c9e0`) remain single contiguous buffers; no extra per-cluster pointer registers are added on `G17C`. |

---

## 3. Hardware Identification, Topology & Firmware Binary Selection

### 3.1 GPU Identification Registers (`SGX` MMIO base `0x23_0000_0000`)

| Register / Field | Offset | M5 Pro (`G17S`) | M5 Max (`G17C`) | Notes |
| --- | --- | --- | --- | --- |
| Chip ID | — | `0x6050` | `0x6050` | Same T6050 family, single die (`num_dies = 1`). |
| Version register: `hw_gen` `[31:24]` | `SGX + 0xd04000` | `0x0b` | `0x0b` | Unchanged. |
| Version register: `hw_variant` `[23:16]` | `SGX + 0xd04000` | `0x03` | **`0x04`** | `0x02` = base, `0x03` = Pro, `0x04` = Max, `0x06` = Ultra. |
| Internal core ID (`hwdata + 0x10d4`) | — | `0x18` | **`0x19`** | `0x1a` = Ultra. |
| Max shader cores (`hwdata + 0x10dc`) | — | `20` (`0x14`) | **`40` (`0x28`)** | 10 cores per cluster × cluster count. |
| Config 0: cluster count | `SGX + 0xd04010` | `2` | **`4`** | `[19:16] * [15:8]`. |
| Config 0: cores per cluster | `SGX + 0xd04010` | `10` | `10` | `[7:0]`. |
| Config 2: block counts | `SGX + 0xd04018` | Cluster count = `2` | Cluster count = **`4`** | Drives `hwdata + 0x2668`, `+0x266c`, `+0x2670` (see Section 5.1). |
| Active core fuse mask (low 64 bits) | `SGX + 0xe01500` | `<= 0x0000_0000_000f_ffff` | **`<= 0x0000_00ff_ffff_ffff`** | Full 40-core = `0xff_ffff_ffff`; binned 32-core has 32 bits set across 4 clusters. |
| Active core fuse mask (bits `[95:64]`) | `SGX + 0xe01508` | `0` | `0` | Upper 32 bits of 96-bit fused mask; read together with `+0xe01500`. |

**Driver requirement:** Any code reading the active-core fuse mask or computing `active_cores` MUST use at least a 64-bit (`u64`) mask (full 128-bit in hardware data at `hwdata + 0x267c..0x268b`). Reading only a 32-bit word truncates bits `[39:32]` (cluster 3 cores) on M5 Max.

### 3.2 Coprocessor Firmware Slices

Both GPU management coprocessor firmware images (`armfw_g17x` primary, `armfw1_g17x` secondary) are packaged as multi-slice firmware containers holding three separate Mach-O builds:

- Tag `a010`: M5 Pro (`G17S`)
- Tag `a000`: M5 Max (`G17C`)
- Tag `a020`: M5 Ultra (`G17D`)

On M5 Max hardware, the system bootloader loads the `a000` slice for both coprocessors. Relative to `a010`, the `a000` firmware differs only in compiled-in topology constants (4 clusters instead of 2, 40 max cores instead of 20, 8-bit MCC mask instead of 4-bit, 4 cluster DVFM register bank writes instead of 2, 4-cluster enable/status bitmasks, and `+0x100` / `+0x120` bytes of zero-initialized BSS for per-cluster state). No shared-memory ABI struct sizes or pointer layouts change between `a010` and `a000`.

---

## 4. PIO / MMIO Aperture Map Delta (`hwdata + 0x0640..+0x0fa0`)

The hardware data block contains 60 fixed-size PIO descriptor slots (`0x28` bytes each, starting at `hwdata + 0x0640`). Each populated slot holds:

- `+0x00` (`u64`): base physical address of bank 0
- `+0x08` (`u64`): mapped firmware TTBR1 virtual address (filled during firmware mapping)
- `+0x10` (`u32`): total mapped size in bytes (`bank_count * bank_size`)
- `+0x14` (`u32`): single bank size in bytes
- `+0x18` (`u64`): hardware/slot identifier (pointer or zero)
- `+0x20` (`u32`): flags (bit 1 = writable)

### 4.1 The Three Expanded PIO Slots

Exactly **three** slots change between M5 Pro and M5 Max:

#### 1. Slot 3 — Memory Cache (`MCache`) Registers (`hwdata + 0x06b8`)
- **Single bank size:** `0x18000` (96 KiB = 6 × 16 KiB pages), writable (`flags = 2`).
- **Physical address formula:** For each set bit `b` (from LSB to MSB) in the device-tree property `active-mcc-bit-vector` (default `0xff` on full M5 Max, `0x3f` on binned variant `r1`, `0xf3` on binned variant `r2`):
  $$\text{PA}(b) = \text{0x22\_2000\_0000} + ((b \mathbin{\&} \text{0x3f}) \ll 25) + \text{0x10\_4000}$$
- **M5 Pro (`active-mcc-bit-vector = 0x0f`, 4 banks):**
  - `0x22_2010_4000`, `0x22_2210_4000`, `0x22_2410_4000`, `0x22_2610_4000`
  - Total mapped size: `0x06_0000` (24 pages).
- **M5 Max full (`active-mcc-bit-vector = 0xff`, 8 banks):**
  - `0x22_2010_4000`, `0x22_2210_4000`, `0x22_2410_4000`, `0x22_2610_4000`, **`0x22_2810_4000`, `0x22_2a10_4000`, `0x22_2c10_4000`, `0x22_2e10_4000`**
  - Total mapped size: **`0x0c_0000`** (48 pages, **`+0x6_0000`** vs M5 Pro).
- **M5 Max 6-MCC binned (`r1 = 0x3f`, bits `0..5`; `r2 = 0xf3`, bits `0, 1, 4, 5, 6, 7`; 6 banks):**
  - `r1`: `0x22_2010_4000`, `0x22_2210_4000`, `0x22_2410_4000`, `0x22_2610_4000`, `0x22_2810_4000`, `0x22_2a10_4000`
  - `r2`: `0x22_2010_4000`, `0x22_2210_4000`, `0x22_2810_4000`, `0x22_2a10_4000`, `0x22_2c10_4000`, `0x22_2e10_4000`
  - Total mapped size: **`0x09_0000`** (36 pages, **`+0x3_0000`** vs M5 Pro).

#### 2. Slot 20 — AFR Registers (`hwdata + 0x0960`)
- **Single bank size:** `0x40000` (256 KiB = 16 pages), writable (`flags = 2`).
- **M5 Pro (`0x18`, 2 banks):** `0x23_0300_0000`, `0x23_0320_0000` -> total `0x08_0000` (32 pages).
- **M5 Max (`0x19`, 4 banks):** `0x23_0300_0000`, `0x23_0320_0000`, **`0x23_0340_0000`, `0x23_0360_0000`** -> total **`0x10_0000`** (64 pages, **`+0x8_0000`** vs M5 Pro).

#### 3. Slot 24 — Per-Cluster GPU DVFM Registers (`hwdata + 0x0a00`)
- **Single bank size:** `0x10000` (64 KiB = 4 pages), writable (`flags = 2`), count = `num_clusters`.
- **M5 Pro (2 clusters, 2 banks):** `0x23_00ec_0000`, `0x23_00ed_0000` -> total `0x02_0000` (8 pages).
- **M5 Max (4 clusters, 4 banks):** `0x23_00ec_0000`, `0x23_00ed_0000`, **`0x23_00ee_0000`, `0x23_00ef_0000`** -> total **`0x04_0000`** (16 pages, **`+0x2_0000`** vs M5 Pro).

### 4.2 Unchanged PIO Slots & TTBR1 Virtual Address Shift

All other populated PIO slots have identical physical addresses, bank counts, and sizes on M5 Pro and M5 Max — notably including:
- Slot 44 (GPU thermal telemetry banks): **2 banks** (`0x23_00e0_8000`, `0x23_00e1_0000`, `0x8000` each) on both.
- Slot 52 (AFR thermal telemetry bank): **1 bank** (`0x23_00e4_8000`, `0x8000`) on both.
- Slot 19 (AFR clock-generator registers) and Slot 23 (AFR DVFM registers): **1 bank** (`num_dies = 1`) on both.

Because the firmware PIO allocator maps all active slots sequentially in TTBR1 starting at `0xffff_fc21_8000_0000` with one 16 KiB (`0x4000`) guard page between slots (and no guard pages between banks within the same slot), expanding Slots 3, 20, and 24 shifts every subsequent PIO TTBR1 virtual address:

| PIO Slot Range | VA Shift (Full 8-MCC M5 Max) | VA Shift (6-MCC Binned M5 Max) |
| --- | --- | --- |
| Slot 0 (software interrupt regs, `0xffff_fc21_8000_0000`) | `+0x0` | `+0x0` |
| Slot 3 (`MCache`, starts at `0xffff_fc21_8000_8000`) | Base unchanged; length `0x6_0000 -> 0xc_0000` | Base unchanged; length `0x6_0000 -> 0x9_0000` |
| Slots 4 .. 19 (between `MCache` and `AFR`) | **`+0x06_0000`** | **`+0x03_0000`** |
| Slot 20 (`AFR`) | Base `+0x06_0000`; length `0x8_0000 -> 0x10_0000` | Base `+0x03_0000`; length `0x8_0000 -> 0x10_0000` |
| Slots 21 .. 23 (between `AFR` and `DVFM`) | **`+0x0e_0000`** | **`+0x0b_0000`** |
| Slot 24 (`DVFM`) | Base `+0x0e_0000`; length `0x2_0000 -> 0x4_0000` | Base `+0x0b_0000`; length `0x2_0000 -> 0x4_0000` |
| Slots 25 .. 58 (after `DVFM`) | **`+0x10_0000`** | **`+0x0d_0000`** |

**Recommendation:** Compute the PIO TTBR1 virtual addresses dynamically from the active bank table (with `0x4000` guard gaps between slots) rather than hardcoding static VAs, so full 8-MCC and binned 6-MCC M5 Max systems are both handled automatically. Note that the non-PIO dedicated mapping at `0xffff_fc20_001c_8000` (`0x23_00d6_0000`, 8 pages) does not move.

---

## 5. Hardware Data (`hwdata`), Status & Control Block Constant Deltas

All offsets below are relative to the start of the hardware data region (`0xffff_fc20_c07a_0000` in the reference M5 Pro layout), unless noted otherwise.

### 5.1 Topology & Core-Configuration Fields

| Offset | Type | M5 Pro (`G17S`) | M5 Max (`G17C`) | Meaning |
| --- | --- | --- | --- | --- |
| `hwdata + 0x10a4` | `u32` | `20` (`0x14`) / active | **`40` (`0x28`)** / active | Enabled USC count. |
| `hwdata + 0x10a8` | `u64` | `0x0f` | **`0xff`** (full), **`0x3f`** (`r1`), **`0xf3`** (`r2`) | `active-mcc-bit-vector`. |
| `hwdata + 0x10d4` | `u32` | `0x18` | **`0x19`** | Core ID (`G17S` -> `G17C`). |
| `hwdata + 0x10dc` | `u32` | `0x14` (`20`) | **`0x28` (`40`)** | Maximum shader cores. |
| `hwdata + 0x2668` | `u32` | `0x03` | **`0x0f`** | Cluster bitmask: `(1u32 << count) - 1` where `count = ((cfg2 >> 16) & 0xf) * (cfg2 & 0xf)` from `SGX + 0xd04018`. |
| `hwdata + 0x266c` | `u32` | `0x07` | Read from `SGX + 0xd04018` | `(1u32 << count) - 1` where `count = ((cfg2 >> 20) & 0xf) * ((cfg2 >> 4) & 0xf)`. |
| `hwdata + 0x2670` | `u32` | `0x07` | Read from `SGX + 0xd04018` | `(1u32 << count) - 1` where `count = ((cfg2 >> 24) & 0xf) * ((cfg2 >> 8) & 0xf)`. |
| `hwdata + 0x267c` | `u64` | Low 20 bits active | **Low 40 bits active** | Active shader core bitmask (bits `[63:0]`); upper 32 bits at `+0x2680` become non-zero (`0x0000_00ff` on 40-core). |
| `hwdata + 0x2684` | `u64` | `0` | `0` | Active shader core bitmask (bits `[127:64]`). |
| `hwdata + 0x268c` | `u32` | `16` or `20` | **`32` or `40`** | Popcount of active shader cores. |

### 5.2 Power Controller & Thermal Sensor Fields

| Offset | Type | M5 Pro (`G17S`) | M5 Max (`G17C`) | Meaning |
| --- | --- | --- | --- | --- |
| `hwdata + 0x19e4..0x1ae0` | `f32[]` | 2-cluster values | **4-cluster values** | Per-P-state maximum power tables (recomputed across 4 clusters; Section 8.3). |
| `hwdata + 0x5d98`, `+0x5e50`, `+0x9824..+0x982c`, `+0x9964`; `region_c + 0x9c`; `status_a_aux + 0x154` | `u32` | Default 2-cluster power budget (or DT override) | **4-cluster power budget (or DT `apple,max-power-milliwatt`)** | Total GPU power budget in mW. |
| `hwdata + 0x76a4..0x76c8` | `u64[5]` | `[0x6fcc3fcc_00000000, 0x00000000_6fcc3fcc, 0, 0, 0]` | **`[0x6fcc3fcc_00000000, 0x6fcc3fcc_6fcc3fcc, 0x00000000_6fcc3fcc, 0, 0]`** | GPU fast-die 320-bit sensor mask (`+0x76b0`, `+0x76b4` become `0x6fcc_3fcc`). |
| `hwdata + 0x807c` | `u64` | `0x0000_0003` | **`0x0000_0303`** | AFR fast-die sensor mask. |
| `hwdata + 0x9ca8` & `status_a_aux + 0x608` | `u32` | `3000` (`0x0bb8`) | **`2000` (`0x07d0`)** | Power-controller tunable (specifically `2000` for `core_id == 0x19`, `3000` for `0x18`, `800` for `0x1a`). |
| `hwdata + 0x9f54..0x9f78` | `u64[5]` | `[0x6fcc3fcc_00000003, 0x00000000_6fcc3fcc, 0, 0, 0]` | **`[0x6fcc3fcc_00000303, 0x6fcc3fcc_6fcc3fcc, 0x00000000_6fcc3fcc, 0, 0]`** | High-temperature / GPU hotspot 320-bit sensor mask. |
| `hwdata + 0xd60c..0xd630` | `u64[5]` | `[0x6fcc3fcc_00000003, 0x00000000_6fcc3fcc, 0, 0, 0]` | **`[0x6fcc3fcc_00000303, 0x6fcc3fcc_6fcc3fcc, 0x00000000_6fcc3fcc, 0, 0]`** | Enabled thermal telemetry 320-bit bitmask. |
| `hwdata + 0x16638..0x1663f` | `f32[2]` | `[25.0f, 25.0f]` | `[25.0f, 25.0f]` | **Unchanged** (always 2 floats, not scaled by cluster count). |
| `hwdata + 0x16dd4..0x16e24` | struct | `RT0g`, `RT1g`, `RT0r` | `RT0g`, `RT1g`, `RT0r` | **Unchanged** (`RT2g`/`RT3g`/`RT1r` are dual-die `0x1a` only). |
| `hwdata + 0x17560..0x1756f` | `f32[4]` | 2 floats populated (`+0x17560..+0x17564`) | **4 floats populated (`+0x17560..+0x1756c`)** | Per-cluster GPU leakage (Section 8.2). |
| `hwdata + 0x175e0..0x175ef` | `f32[4]` | 2 floats populated (`+0x175e0..+0x175e4`) | **4 floats populated (`+0x175e0..+0x175ec`)** | Per-cluster SRAM leakage (Section 8.2). |
| `hwdata + 0x17630` | `f32` | 1 float (die 0) | 1 float (die 0) | **Unchanged** (single die). |

*(Note: `status_a_aux` refers to the primary coprocessor power-status record mapped at `0xffff_fc20_0002_ea80` in the reference M5 Pro layout, where `SEED_2` offsets `+0x2bd4` and `+0x3088` correspond to `+0x154` and `+0x608` relative to `0x2ea80`.)*

---

## 6. Compute Operand State & Unified Memory Allocation (UMA) Delta

### 6.1 Compute Operand State Ring Layout

The compute state ring size and internal sub-region offsets are derived directly from `max_cores` (`20 -> 40`) and `num_clusters` (`2 -> 4`):

$$\begin{aligned}
\text{state\_a} &= \text{0x0\_0000} \\
\text{state\_a\_end} &= \text{max\_cores} \times \text{0x1800} \\
\text{state\_b} &= \big((\text{num\_clusters} \ll 6) + \text{max\_cores} \times \text{0x1800} + \text{0x3ff}\big) \mathbin{\&} \sim\text{0x3ff} \\
\text{state\_b\_end} &= \text{state\_b} + \text{max\_cores} \times \text{0x1800} \\
\text{state\_c} &= 2 \times \text{state\_b} \\
\text{state\_d} &= \text{state\_c} + \text{num\_clusters} \times \text{0x800} \\
\text{operand\_state\_bytes} &= \text{state\_d} + \text{0x400}
\end{aligned}$$

| Parameter / Register Offset | M5 Pro (`2` cl / `20` cores) | M5 Max (`4` cl / `40` cores) |
| --- | --- | --- |
| `state_a` (with `| 0x5` flag) | `0x0_0005` | `0x0_0005` |
| `state_a_end` | `0x1_e000` | **`0x3_c000`** |
| `state_b` (with `| 0x5` flag) | `0x1_e405` | **`0x3_c405`** |
| `state_b_end` | `0x3_c400` | **`0x7_8400`** |
| `state_c` (register `0x10228`) | `0x3_c800` | **`0x7_8800`** |
| `state_d` (register `0x140a8`) | `0x3_d800` | **`0x7_a800`** |
| Exact `operand_state_bytes` | `0x3_dc00` | **`0x7_ac00`** |
| Aligned `compute_state_span` | `0x4_0000` (256 KiB) | **`0x8_0000` (512 KiB)** |
| Operand state offsets tuple `[c, d, b|5, b_end, a|5, a_end]` | `[0x3_c800, 0x3_d800, 0x1_e405, 0x3_c400, 0x5, 0x1_e000]` | **`[0x7_8800, 0x7_a800, 0x3_c405, 0x7_8400, 0x5, 0x3_c000]`** |

**Critical layout warning:** If the operand bank allocator places the state region at `+0x1_0000` past the directory and hardcodes the first operand buffer at `base_va + directory_size + 0x5_8000` (leaving only `0x4_8000` bytes for state), the `0x7_ac00` / `0x8_0000` M5 Max state region **will overlap the first operand buffer**. Place the first operand buffer at `base_va + directory_size + 0x1_0000 + state_span + guard` (at least `+0x9_8000` for `state_span = 0x8_0000`).

### 6.2 Operand Support Record & Unified Pool Sizing

| Parameter | M5 Pro (`G17S`) | M5 Max (`G17C`) | Notes |
| --- | --- | --- | --- |
| Operand support header `+0x0c` (`u32`, cluster count) | `2` | **`4`** | Applies to both render (`kind = 2`) and compute (`kind = 3`) operand support records. |
| Operand / UMA block size | `0x40_0000` (4 MiB) | **`0x80_0000` (8 MiB)** | Smallest block size remains `0x2_0000` (128 KiB). |
| Operand buffer stride (with 32 KiB guard) | `0x40_8000` | **`0x80_8000`** | Adjust `PAGES_PER_BUFFER` (`+0x40` in operand support) from `0x400` (4 MiB / 4 KiB) to **`0x800`** (8 MiB / 4 KiB) when using 8 MiB blocks. |
| UMA pool maximum size | `4 GiB` (`0x1_0000_0000`) | **`8 GiB` (`0x2_0000_0000`)** | `16 GiB` on `0x1a`. |
| Parameter/pool sizing quadruplet | `[0x00c0_0000, 0x0180_0000, 0x0180_0000, 0x0040_0000]` | **`[0x0180_0000, 0x0300_0000, 0x0300_0000, 0x0080_0000]`** | Doubled (`[12, 24, 24, 4]` MiB -> `[24, 48, 48, 8]` MiB). |
| Per-cluster kick/watermark counters | `4, 6, 6` | **`8, 12, 12`** | Formula: `num_clusters * 2`, `num_clusters * 3`, `num_clusters * 3`. |
| System memory flat reserve | `0` (< 128 GiB) / `48 GiB` (>= 128 GiB) | **`16 GiB`** (>= 64 GiB RAM) / **`32 GiB`** (>= 128 GiB RAM) | Host memory policy for `0x19` and `0x1a`. |

---

## 7. Render Scratch, Cluster Metadata & Tiling Register Delta

### 7.1 Per-Render Scratch & Cluster Buffer Sizing

| Buffer / Register | Formula | M5 Pro (`2` clusters) | M5 Max (`4` clusters) | Notes |
| --- | --- | --- | --- | --- |
| TPC buffer (`0x1c0a1`) multiplier | `num_clusters` | `2` | **`4`** | `num_clusters * num_layers * tpc_stride`. |
| Cluster tilemap splits (`0x1c041`, `0x1c9d0`) | `max_segments(range=4)` | `64` | **`64`** | **Unchanged!** Single contiguous buffer of `tilemap_bytes * 64`. |
| Cluster layer metadata (`0x1c089`, `0x1c9e0`) | `layermeta_bytes * 64` | `layermeta_bytes * 64` | **`layermeta_bytes * 64`** | **Unchanged!** Single contiguous buffer. |
| Cluster state buffer 0 (`0x1c948`) | `num_clusters * 0x300 + 0x680` | `0x0c80` (3,200 B) | **`0x1280` (4,736 B)** | 64-byte aligned. |
| Cluster state buffer 1 (`0x1c888`) | `num_clusters * 0x5c0` | `0x0b80` (2,944 B) | **`0x1700` (5,888 B)** | 64-byte aligned. |
| Segment list (`0x16c41`, `0x1ca40`) | `(((pb_max + 0x7fff >> 15) + 0x17ff) / 0x1800 * 8 + 8) * 64` | `>= 0x1000` | **`>= 0x1000`** | Scales with maximum parameter buffer size (multiplied by `max_segments = 64`). |
| Native mesh object payload (`0x1ca48`) | — | `0x8_0000` (512 KiB) | **`0x10_0000` (1 MiB)** | Alignment remains `0x2_0000` (128 KiB). |

**Critical layout warning:** Packing `0x1c948`, `0x1c888`, `0x16c41`, and `0x1c920` inside a single `0x4000` cluster metadata buffer with M5 Pro hardcoded offsets (`+0x0000`, `+0x0c80`, `+0x1800`, `+0x2800`) **will overflow on M5 Max**, because `0x1c948` (`0x1280`) + `0x1c888` (`0x1700`) already totals `0x2980` bytes. On M5 Max:
- `0x1c948` offset = `cluster_buf + 0x0000` (size `0x1280`)
- `0x1c888` offset = `cluster_buf + 0x1280` (size `0x1700`)
- `0x16c41` / `0x1ca40` offset = `cluster_buf + 0x2980` (size `>= 0x1000`)
- `0x1c920` offset = `cluster_buf + 0x3980` (or enlarge `cluster_meta_size` to `0x8000` and place at `+0x4000` for ample headroom).

### 7.2 Vertex Segment Control Register (`0x1c890`) & `0x1c918`

When multi-cluster vertex clustering is enabled (`num_clusters > 1`), register `0x1c890` is encoded from four tunable shifts:

$$\text{reg\_0x1c890} = \big((\text{thresh\_shift} - \text{align\_shift}) \ll 8\big) \mid \big((\text{cap\_shift} - \text{align\_shift}) \ll 19\big) \mid (\text{gran\_shift} \ll 4)$$

where:
- `gran_shift = 4` (both M5 Pro and M5 Max)
- `align_shift = 0x10` (both M5 Pro and M5 Max)
- `thresh_shift = cap_shift = table[ctz(num_clusters) - 1]`, with `table = [0x14, 0x15, 0x16]`:
  - **M5 Pro (`num_clusters = 2`, index 0):** `0x14` -> delta `4` -> `(4 << 8) | (4 << 19) | (4 << 4)` = **`0x20_0440`**
  - **M5 Max (`num_clusters = 4`, index 1):** **`0x15`** -> delta **`5`** -> `(5 << 8) | (5 << 19) | (4 << 4)` = **`0x28_0540`**
- Register `0x1c918` (`segment_id_range`) remains **`0x4`** on both M5 Pro and M5 Max.
- When vertex clustering is disabled (`single-cluster mode`), `0x1c890 = 0x1` and `0x1c918 = 0x0` on both.

### 7.3 Registers Confirmed Unchanged Between M5 Pro and M5 Max

- `0x1c8f8` (tiling misc control), `0x16138` (fragment misc control), `0x1a458`, and `0x1a440`: all extra multi-cluster/multi-die bits are gated on `num_clusters > 4` or `core_id == 0x1a` (M5 Ultra only) and remain **identical** between M5 Pro and M5 Max.
- Tiling and fragment descriptor headers, register counts, tail offsets (`+0x092e..+0x0950` for TA, `+0x21c8..+0x2210` for FR), work records, and SKSM selector encoding (`0x0020_0800_0002_1008`, grid shift `44`) are **identical**.

---

## 8. Power, Thermal, Telemetry & Leakage Modeling Delta

### 8.1 320-Bit Thermal Telemetry Sensor Masks

The 320-bit sensor mask consists of five 64-bit words `[w0, w1, w2, w3, w4]`:
- Low 32 bits of `w0` = AFR thermal sensors (`0x0000_0003` for 2 AFRs on M5 Pro -> **`0x0000_0303`** for 4 AFRs on M5 Max).
- Starting at bit 32, each GPU cluster occupies a 32-bit block with identical per-cluster sensor mask **`0x6fcc_3fcc`** (20 enabled sensors per cluster; 40 total on M5 Pro -> **80 total on M5 Max**).

| Mask Type | `w0` | `w1` | `w2` | `w3` | `w4` |
| --- | --- | --- | --- | --- | --- |
| **M5 Pro** GPU Fast-Die (`hwdata + 0x76a4`) | `0x6fcc3fcc_00000000` | `0x00000000_6fcc3fcc` | `0` | `0` | `0` |
| **M5 Max** GPU Fast-Die (`hwdata + 0x76a4`) | `0x6fcc3fcc_00000000` | **`0x6fcc3fcc_6fcc3fcc`** | **`0x00000000_6fcc3fcc`** | `0` | `0` |
| **M5 Pro** GPU Hotspot & MTR Enabled (`+0x9f54`, `+0xd60c`) | `0x6fcc3fcc_00000003` | `0x00000000_6fcc3fcc` | `0` | `0` | `0` |
| **M5 Max** GPU Hotspot & MTR Enabled (`+0x9f54`, `+0xd60c`) | **`0x6fcc3fcc_00000303`** | **`0x6fcc3fcc_6fcc3fcc`** | **`0x00000000_6fcc3fcc`** | `0` | `0` |
| **M5 Pro** AFR Fast-Die (`hwdata + 0x807c`) | `0x00000000_00000003` | `0` | `0` | `0` | `0` |
| **M5 Max** AFR Fast-Die (`hwdata + 0x807c`) | **`0x00000000_00000303`** | `0` | `0` | `0` | `0` |

### 8.2 Die-Fuse Leakage Extraction (`0x23_8837_4000`)

Both M5 Pro and M5 Max read die-level leakage fuses from physical page `0x23_8837_4000` (single die):
- **Per-cluster GPU leakage (`hwdata + 0x17560`, `float[num_clusters]`):**
  - Reads fuse field per cluster `i in 0..num_clusters` from `+0x198` (plus optional high-bit merge).
  - M5 Pro (`core_id = 0x18`, 2 clusters): `gpu_leak[i] = raw_ids[i] * 2.0` for `i = 0, 1`.
  - M5 Max (`core_id = 0x19`, 4 clusters): `gpu_leak[i] = raw_ids[i] * 1.0` (i.e. half the per-entry multiplier) for **`i = 0, 1, 2, 3`**.
- **Per-cluster SRAM leakage (`hwdata + 0x175e0`, `float[num_clusters]`):**
  - Reads `sram_raw = (u32_at(0x23_8837_419c) >> 4) & 0xfff`.
  - M5 Pro (2 clusters): `sram_leak[i] = float(sram_raw) / 2.0` for `i = 0, 1`.
  - M5 Max (4 clusters): `sram_leak[i] = float(sram_raw) / 4.0` for **`i = 0, 1, 2, 3`**.
- **Die 0 AFR leakage (`hwdata + 0x17630`, `float[1]`):** `float(((u64_at(0x23_8837_419c) >> 25) & 0xfff) << 1)` (unchanged).

### 8.3 Power Estimation Constants & Leakage Polynomials

- **Voltage/temperature leakage model:** M5 Max replaces both the GPU rail and AFR rail 88-element IEEE-754 `double` coefficient tables (8 rows × 11 columns `c[0]..c[10]` per rail; all 87 non-sentinel values differ from M5 Pro on both rails). Row selection picks the first row `r` in `0..7` where `c[0] > base_leakage` (or row `7`, whose `c[0]` sentinel is `-1.0`), then evaluates the same voltage/temperature scaling equation as M5 Pro using `c[1]..c[10]`.

#### M5 Max GPU Rail Leakage Table (8 × 11 IEEE-754 `double`, exact)

| Row | `c[0]` (threshold) | `c[1]` | `c[2]` | `c[3]` | `c[4]` | `c[5]` | `c[6]` | `c[7]` | `c[8]` | `c[9]` | `c[10]` |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | `1623.2018` | `21.334966325728136` | `0.17975571388163195` | `0.2950484521604807` | `0.2350423180795772` | `1.4212486013934116` | `0.8345764966859485` | `1.1083750655602471` | `66.90467468276557` | `1.0251716842041005` | `0.06689519377105976` |
| 1 | `2033.619` | `21.49329708223495` | `0.16816414300945787` | `0.24143463190766093` | `0.39178126567171845` | `0.9479132400270736` | `0.8612483705537205` | `1.0500000455944472` | `67.75307149216675` | `1.025379870034002` | `0.137207916092906` |
| 2 | `2469.9445` | `21.38592269939763` | `0.1464179076575699` | `0.2561574469364457` | `0.4079338323349386` | `0.6900209661996002` | `0.8601467751652995` | `1.0500001566847657` | `63.438652962731304` | `1.0237215620245903` | `0.17523390806678438` |
| 3 | `2654.3708` | `21.172007112248146` | `0.12477042982856772` | `0.31819181085702636` | `0.5206943003481491` | `0.399680926895897` | `0.8634997134942525` | `1.050000073269949` | `64.50206568999006` | `1.0241398663820407` | `0.17045623355135134` |
| 4 | `2863.7098` | `21.31967283275674` | `0.13663550326969987` | `0.2639092838205505` | `0.46361053970286875` | `0.5677645782139568` | `0.8644128879661463` | `1.0500000220271324` | `62.456278999571964` | `1.0233475325630554` | `0.17908825480662213` |
| 5 | `3345.5255` | `21.243321051044852` | `0.10712747426179843` | `0.4133867822683939` | `0.6154802044529778` | `0.19890736220487426` | `0.8614263953221888` | `1.2994214764460787` | `54.828762297401404` | `1.019487823104685` | `0.17604062368957468` |
| 6 | `4205.5775` | `21.01667564032842` | `0.07888995780838894` | `0.43813597695993256` | `0.7559964726105628` | `0.10296562066509791` | `0.8646213290947087` | `1.1519556205201362` | `17.190839338685798` | `1.0636747069702903` | `0.1938532737594431` |
| 7 | `-1.0` | `20.863919580943783` | `0.06449973774778205` | `0.49495445186653847` | `0.8557137330157885` | `0.08640101090395884` | `0.878105726908631` | `1.0500000096198443` | `125.70640298122672` | `1.0167897606845724` | `0.0870742561767796` |

#### M5 Max AFR Rail Leakage Table (8 × 11 IEEE-754 `double`, exact)

| Row | `c[0]` (threshold) | `c[1]` | `c[2]` | `c[3]` | `c[4]` | `c[5]` | `c[6]` | `c[7]` | `c[8]` | `c[9]` | `c[10]` |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | `791.578` | `21.285489041574174` | `0.1831097917961231` | `0.25738876771528535` | `0.32225999227529206` | `1.4225396875590446` | `0.8345505281438711` | `1.107177639349924` | `70.35025709153422` | `1.0252642214860292` | `0.028543146957147148` |
| 1 | `911.847` | `21.394515750073957` | `0.17264205378649017` | `0.22352150387388725` | `0.4335777999618267` | `1.0452907316138922` | `0.8573610779634295` | `1.0500000614306406` | `69.75593832167426` | `1.026151194994375` | `0.1218753661945128` |
| 2 | `1133.235` | `21.245120183606574` | `0.15595868690039402` | `0.21159535965799556` | `0.42388842517374786` | `0.945472526054788` | `0.8617582650922732` | `1.0500000660295152` | `65.69303847927786` | `1.0245908613857166` | `0.15513471131281345` |
| 3 | `1269.591` | `21.120682823626673` | `0.1408112702197858` | `0.22281224010352002` | `0.47445862634759256` | `0.7587281694529754` | `0.8638226594659516` | `1.0500000332888937` | `64.83881463746341` | `1.0242629357503272` | `0.17160094592727934` |
| 4 | `1389.427` | `21.267407722764453` | `0.13147441857769185` | `0.23619553255796363` | `0.5596631535205574` | `0.5342403740294284` | `0.8637065613901969` | `1.050000014849131` | `65.49864853842101` | `1.0245213367020762` | `0.17149003879538657` |
| 5 | `1622.186` | `21.20556112017833` | `0.12713938405827055` | `0.27753055286222594` | `0.6099748685107721` | `0.477609554473002` | `0.8674387538120457` | `1.0500000124989328` | `67.86539488761045` | `1.0254355967286108` | `0.13772951046803264` |
| 6 | `2180.421` | `20.98615836579277` | `0.08218249122587117` | `0.3564081334509069` | `0.8062400241603044` | `0.18752394074207865` | `0.8718379059582552` | `1.0500000194068337` | `71.60228466445173` | `1.0268570811495994` | `0.12392332758473727` |
| 7 | `-1.0` | `20.824629357970334` | `0.06325794302648997` | `0.5085279564946261` | `0.9335018860342187` | `0.11339096145983496` | `0.8828723744595953` | `1.1559893423259666` | `51.502807955325025` | `1.0231109386055963` | `0.13599881834780722` |

- **AFR / clock-scaling maximum power computation:**
  - Dynamic scaling factor: `12.29` (M5 Pro) -> **`21.7`** (M5 Max).
  - Per-state current cap: `24,800 mA` (`0x60e0`, M5 Pro) -> **`38,600 mA`** (`0x96c8`, M5 Max).
- **GPU cluster maximum power computation:** Loops over all 4 clusters instead of 2 (using each cluster's active core count `/ 10.0`, dynamic coefficient `20.15`, `V^1.28`, per-cluster cap `48,500 mA`, plus `cs_power / num_clusters`) and sums all 4 clusters to derive the default maximum power budget if not overridden by device tree.
- **GPU / AFR OPP tables:** Base OPP frequency/voltage properties in `/arm-io/pmgr` are structurally identical between M5 Pro and M5 Max boards (populated per-unit by the system bootloader from silicon fuses).

---

## 9. Device-Tree & Platform Overlay Deltas

Across production M5 Pro and M5 Max laptop and desktop boards, the silicon overlay (`h17s` -> `h17c` / `h17cr1` / `h17cr2`) changes exactly three platform properties:

| Device-Tree Path | Property | M5 Pro (`h17s`) | M5 Max Full (`h17c`) | M5 Max Binned (`h17cr1` / `h17cr2`) |
| --- | --- | --- | --- | --- |
| `/arm-io/pmgr` | `mgpu-count-per-die` | `2` | **`4`** | **`4`** |
| `/arm-io/sgx` | `active-mcc-bit-vector` | `0x0f` | **`0xff`** | **`0x3f`** (`r1`) / **`0xf3`** (`r2`) |
| `/arm-io/pmp1/iop-pmp1-nub` | `disable-vlpm-feature` | `1` | **`0`** | **`0`** |

Desktop M5 Max platforms (e.g., studio form factor) additionally set board-level thermal/idle tuning properties under `/arm-io/sgx` (`gpu-idleoff-standby-timer = 3500`, `gpu-perf-tgt-utilization = 80`, `gpu-idleoff-min_conf = 0.6f`), whereas laptop M5 Pro and M5 Max boards leave these at driver defaults.

---

## 10. Bring-Up Checklist (M5 Pro -> M5 Max)

1. Accept `hw_variant = 0x04` (`core_id = 0x19`) on `chip_id = 0x6050`, with `clusters = 4`, `max_cores = 40`.
2. Widen active-core fuse mask handling from `u32` to `u64` (full 128-bit in `hwdata + 0x267c..0x268b`) so bits `[39:32]` are preserved; write popcount to `hwdata + 0x268c` and `hwdata + 0x10a4`, and `(1 << count) - 1` cluster/block masks to `hwdata + 0x2668..+0x2670`.
3. Expand PIO Slots 3 (`MCache`, `popcount(active-mcc-bit-vector)` banks), 20 (`AFR`, 4 banks), and 24 (`DVFM`, 4 banks), and recompute all subsequent TTBR1 PIO VAs dynamically with `0x4000` guard gaps. Keep Slots 13 and 59 (and all `InitRoot`/`MainConfig` null slots) zero.
4. Update `hwdata` constants: `core_id = 0x19`, `max_cores = 40`, `active-mcc-bit-vector`, 320-bit thermal telemetry bitmasks (`+0x76a4`, `+0x807c`, `+0x9f54`, `+0xd60c`), controller tunable `3000 -> 2000` (`hwdata + 0x9ca8` & `status_a_aux + 0x608`), 4-cluster leakage values (`+0x17560..+0x1756f`, `+0x175e0..+0x175ef`), and 4-cluster power tables/budget. Leave AON telemetry IDs (`RT0g`, `RT1g`, `RT0r`) unchanged.
5. Update compute operand state offsets to `[0x7_8800, 0x7_a800, 0x3_c405, 0x7_8400, 0x5, 0x3_c000]`, `compute_state_span = 0x8_0000`, move operand bank `first_buf` past `+0x9_8000` to avoid state overlap, set operand support cluster count `+0x0c = 4`, and update UMA/operand block sizing to `8 MiB` (`0x80_0000`, stride `0x80_8000`, `PAGES_PER_BUFFER = 0x800`).
6. Update render scratch sizing: `tpc_multiplier = 4`, `0x1c948` size `0x1280`, `0x1c888` size `0x1700`, shift `0x1c888`/`0x16c41`/`0x1c920` sub-offsets past `0x1280` / `0x2980` / `0x3980` (enlarge `cluster_meta_size` to `0x8000`), keep `cluster_tilemap_splits = 64`, update `0x1c890` from `0x20_0440` to **`0x28_0540`** (keeping `0x1c918 = 0x4`), and double native mesh object payload buffer to `0x10_0000` (1 MiB).
