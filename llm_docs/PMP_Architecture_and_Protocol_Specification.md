# Power Management Processor (PMP) Complete Architecture & Protocol Specification

> **Document Type:** Clean-Room Hardware & Protocol Specification
> **Target Platforms & Generations:**
> - **Generation 26.6.2 (M4-class & A18 Pro):** System Software 26.6.2 (`t8132` M4, `t6041` M4 Max, `t8140` A18 Pro)
> - **Generation 27.x (M5 & M6):** System Software 27.2 / 27.3 (`t8142` M5, `t6050` M5 Max, `t8152` M6)

---

## 1. Physical Architecture & The Boot-Chain Mystery Resolved

A frequent source of confusion on modern SoCs is the belief that the Power Management Processor (PMP) boots before the main application processor (AP) CPU cores. In reality, **two physically distinct processors** divide early-boot rail sequencing and runtime power/clock management:

### 1.1 Always-On Power Management Controller (PMC) — Pre-AP Hardware Sequencer

- **Physical Domain:** Resides permanently in the **Always-On (AON)** power domain alongside the clock/power-rail **Reconfiguration Engine**.
- **Processor & Firmware:** A compact 32-bit ARMv7-M microcontroller running a ~24–28 KiB firmware image paired with hardware sequencer micro-programs (`A2M`, `M2A`, `C2D`, `D2C`, `C2S`, `S2C`, `D2M`, `M2D` state-transition sequences).
- **Boot-Chain Role:** **PMC + the Reconfiguration Engine ARE what run before the AP CPU cores come out of reset** (and remain alive during Sleep-to-RAM while both the AP cores and PMP are powered off). PMC brings up primary voltage rails, resets power domains, executes sleep/wake hardware reconfig scripts, and hosts the hardware **PMC Voter** matrix that arbitrates voltage and frequency floors across multiple silicon masters.

### 1.2 Power Management Processor (PMP) — SoC Coprocessor

- **Physical Domain:** Resides in the main SoC power domain as a 64-bit ARM64 coprocessor behind a dedicated I/O MMU (`dart-pmp`) with private on-chip SRAM. High-core-count multi-die variants (such as M4 Max / M5 Max) may include a second instance (`PMP1`) for cross-die power coordination.
- **Firmware:** A ~626 KiB to ~1.06 MiB 64-bit real-time coprocessor OS image.
- **Boot-Chain Role (Does NOT boot before AP cores):**
  - **Early Bootloader Stage (Stage-1 / Stage-2 Loader):** Authenticates and loads the signed PMP firmware image into PMP's private SRAM/protected memory, configures its I/O MMU aperture, publishes the platform device-tree descriptors (named PTD channel ranges, SoC device tables, memory segment ranges, AON-PTD tables, and optional PMC-messaging disable flags), and leaves the PMP CPU core **halted**.
  - **Host OS Kernel Bring-Up:** The host kernel's PMP firmware loader patches platform-specific 4-byte configuration tags (board identity, DRAM vendor/capacity/channel geometry, chip variant, PMC linkage parameters, and telemetry/feature toggles) into the firmware's patch table and writes the SRAM boot-argument header (`+0x204` UUID v5 marker, `+0x22C` offset, `+0x230` size, `+0x234` data-segment base: `0x3C000` on 26.6.2, `0x3D000` on 27.x).
  - **Core Release & Online Handshake:** The host asserts the coprocessor `RUN` control bit (`+0x44`). PMP boots its real-time kernel, initializes its internal link to the Always-On PMC, requests host DRAM scratch/telemetry buffers over mailbox Endpoint `0x20`, publishes live configuration and telemetry objects into the host device-property tree, and writes a non-zero ready word to the **`PMP-STATUS`** PTD hardware slot. The host power-management subsystem polls `PMP-STATUS` (100 ms interval, 30 s fatal timeout) before completing full SoC DVFS bring-up.
  - **No Live Restart:** Once the coprocessor `RUN` bit is asserted, PMP assumes live authority over SoC voltage/clock transitions, memory-cache quotas, and PMC floor voting. Stopping or resetting PMP mid-session leaves power-domain and cache hardware in an inconsistent state; full recovery requires a platform reboot.
  - **Sleep / Wake Lifecycle:** During system sleep, the host suspends PMP via standard coprocessor power-down messaging and deactivates its I/O MMU mapper; on wake, the host re-enables the mapper and resumes PMP before re-issuing runtime votes.

---

## 2. Host-to-PMP Communication Mechanisms

The host OS and auxiliary silicon blocks interact with PMP through **five distinct hardware/software interfaces**, each tailored to a different latency and bandwidth class:

| Interface | Transport Medium | Latency Class | Primary Use Cases |
| --- | --- | --- | --- |
| **Coprocessor Mailbox EP `0x20`** | 64-bit hardware mailbox FIFO | Millisecond | Dynamic DRAM allocation, live host property-table bridge, ping, serialized device power votes (GPU, Display) |
| **Coprocessor Thermal Mailbox EP** | 64-bit hardware mailbox FIFO | Millisecond | Cooling fan target RPM write and current RPM read |
| **Coprocessor System EPs** | 64-bit hardware mailbox FIFO | Millisecond | Management, crashlog, syslog, performance-counter reporting, kernel debug trace |
| **PTD & AON-PTD Doorbell Tables** | Lock-free MMIO 64-bit register arrays + per-entry IRQs | Microsecond | High-rate DVFS requests, bandwidth votes, SLC cache quotas, ceilings, thermal/TDDB caps, SMC/PPM power budgets, energy counters |
| **PMC Voter & PMP Dashboard MMIO** | Direct 32-bit / 64-bit MMIO registers | Sub-microsecond | CPU/CLPC SoC, Memory, and (27.x) Neural-Engine floor voting; DVFS override vector dashboard |

---

## 3. Mailbox Protocol Specifications

### 3.1 Main PMP Application Endpoint (`0x20`)

Messages are 64-bit little-endian words. Bits `[55:52]` identify the message category and bits `[51:48]` identify the sub-operation (even values are requests; odd values are replies/confirmations).

#### Category `0x1` — Dynamic Memory Management (PMP-Initiated)

| Opcode `[55:48]` | Direction | Payload Bits `[47:0]` | Semantics |
| --- | --- | --- | --- |
| `0x10` | PMP -> Host | `0` | Request PIO / IOVA mapping table initialization (virtual base `0xC0000000`, 16 MiB granularity) |
| `0x11` | Host -> PMP | Table/status | Confirm PIO / IOVA table setup |
| `0x12` | PMP -> Host | `[23:0]` = requested byte size (max 16 MiB) | Request contiguous host DRAM buffer mapped through PMP I/O MMU |
| `0x13` | Host -> PMP | `[47:0]` = 48-bit IOVA (`0` on failure) | Return mapped buffer IOVA to PMP |
| `0x14` | PMP -> Host | `[47:0]` = 48-bit IOVA | Release previously allocated DRAM buffer |
| `0x15` | Host -> PMP | `0` | Confirm buffer unmapped and freed |

#### Category `0x2` — Power Management, Ping & Untagged Device Votes (Host-Initiated)

- **Bit `[53]` (`0x0020_0000_0000_0000`)** marks Category `0x2` messages.
- **Liveness Ping:** Host sends `0x0020_0000_0000_0000 | (timestamp_u32)` (`0x20`); PMP echoes confirmation `0x0021_...` (`0x21`, 1 s host timeout).
- **Serialized Device Power Votes:**
  - Request format: `0x0020_0000_0000_0000 | (0xF << 44) | (logical_dev_id << 40) | (power_state << 32)` where `power_state` is `1` (assert/online) or `0` (release/offline).
  - Canonical examples: `0x0020_F501_0000_0000` (GPU logical device `5`, state `1`); `0x0020_F801_0000_0000` / `0x0020_F800_0000_0000` (Display logical device `8`, state `1` / `0`).
  - Reply format: Untagged `0x0021_0000_0000_0000`. Because replies carry no transaction sequence tag, the host **must strictly serialize** power votes (at most one in flight at a time). An unexpected or timed-out reply permanently invalidates subsequent untagged vote admission until reboot.

#### Category `0x3` — Dynamic Host Property-Table Bridge (Bidirectional)

PMP firmware uses a previously allocated DRAM buffer to publish live read-only telemetry tables, DVFS metadata, and writable runtime tuning parameters directly into the host's device-property tree:

| Opcode `[55:48]` | Direction | Semantics |
| --- | --- | --- |
| `0x30` -> `0x31` | PMP -> Host -> PMP | Initialize property bridge using the shared DRAM buffer IOVA in `[47:0]` |
| `0x32` -> `0x33` | PMP -> Host -> PMP | Add/publish a new typed key-value property described in the shared buffer |
| `0x34` -> `0x35` | PMP -> Host -> PMP | Remove a previously published property item (`[31:0]` = handle/status) |
| `0x36` -> `0x37` | Bidirectional | Update a property's value (PMP pushing refreshed state, or host writing a tuning override and waiting for `0x37` confirmation) |

### 3.2 Dedicated Thermal / Fan Endpoint

A separate coprocessor mailbox endpoint controls platform cooling fans. Bits `[63:56]` encode the fan channel index and bits `[55:52]` encode the operation:

| Opcode `[55:52]` | Direction | Payload `[51:0]` | Semantics |
| --- | --- | --- | --- |
| `0x0` | PMP -> Host | `0` | Thermal endpoint ready / handshake announcement |
| `0x1` | Host -> PMP | `0` | Acknowledge thermal endpoint online |
| `0x2` | Host -> PMP | `[31:0]` = target RPM | Command fan speed setpoint |
| `0x3` | PMP -> Host | `0` | Confirm fan speed update |
| `0x4` | Host -> PMP | `0` | Request current measured fan speed |
| `0x5` | PMP -> Host | `[51:0]` = measured RPM | Return current fan RPM |

### 3.3 Shared Dashboard MMIO (DVFS Vector Override)

PMP exposes an array of 64-bit dashboard slots whose valid index bounds (`min_slot`, `max_slot`) and completion generation counter (`+0x13A8`) are advertised via the Category `0x3` property bridge. To apply a manual DVFS vector override across all domains, the host packs each domain's 4-bit target state (`0`–`15`) into consecutive nibbles of two 64-bit words, writes them to the designated dashboard slots, and polls the published generation counter until it advances by at least two ticks.

---

## 4. PTD & AON-PTD Hardware Architecture (The Core Voting & Telemetry Fabric)

**PTD (Performance & Telemetry Data)** is the high-speed, lock-free hardware register fabric that connects PMP, PMC, AP CPU cores (CLPC), GPU, Display, Memory Cache, Neural Engine, Media Engines, Always-On sensors, and the System Management Controller (SMC).

### 4.1 Dual PTD Instances (SoC-PTD vs AON-PTD)

Modern M4, A18 Pro, M5, and M6 silicon implement **two separate PTD hardware blocks**:

- **SoC-PTD:** Located in the main SoC power-management register space and owned directly by PMP. Hosts SoC DVFS, bandwidth requests, device power states, memory-cache quotas, Fast-Die throttling, lifetime voltage caps, and energy counters.
- **AON-PTD (`/arm-io/aon-ptd`, `ptd,v1`):** Located in the Always-On domain with four 16 KiB MMIO windows described by the platform device-tree `reg` property (read aperture at `+0x00000`, write doorbells at `+0x10000`, interrupt control at `+0x18000`, and auxiliary control at `+0x20000`) and 32+ dedicated hardware interrupt lines. Bridges always-on power-budget, PMU, GPU, Neural-Engine, SPU, and SMC channels across power-domain boundaries.
  - **Gen 26.6.2 -> Gen 27.x Migration:** On M4/A18 Pro (26.6.2), several PMU/SMC/GPU/ANE telemetry channels still resided in SoC-PTD. On M5/M6 (27.x), those always-on channels migrate fully onto AON-PTD, host power management adds explicit AON-PTD capability detection, and the CPU performance controller expands its interrupt-driven AON-PTD power-budget interface (adding zero-hop direct MMIO PTD access on M6).

### 4.2 PTD MMIO Register Layout & 16-Byte Entry Format

Every logical PTD channel range is assigned a contiguous `(base_index, entry_count)` slice in the platform device tree. For entry index `N`:

| Aperture Offset | Entry Stride | Access | Bitfield Layout |
| --- | --- | --- | --- |
| `+0x00000 + N * 16` | 16 bytes (`2 × u64`) | Read / Peek | **Word 0 (`+0x00`):** 64-bit payload data. **Word 1 (`+0x08`):** Bit `0` = `new_data` flag; Bit `1` = `dropped` (unread overwrite) flag; Bits `[63:10]` = 54-bit hardware timestamp tick. |
| `+0x10000 + N * 8` | 8 bytes (`1 × u64`) | Write (Doorbell) | Writing a 64-bit payload atomically latches Word 0, captures the hardware timestamp, sets `new_data` (or `dropped` if unread), and raises entry `N`'s interrupt status bit. |
| `+0x18000 + (N/32)*4` | 1 bit / entry | Read | Pending interrupt status bitmap (`bit = N & 31`). |
| `+0x18200 + (N/32)*4` | 1 bit / entry | Write-1-Set | Enable hardware interrupt delivery for entry `N`. |
| `+0x18300 + (N/32)*4` | 1 bit / entry | Write-1-Clear | Mask / disable hardware interrupt delivery for entry `N`. |

### 4.3 Complete Catalog of Named PTD Channel Ranges

| PTD Range Name | Direction | Present On | Functional Purpose |
| --- | --- | --- | --- |
| `PTD-NULL` / `NULL` | — | All | Sentinel / unused index 0 |
| `PMP-STATUS` | PMP -> Host | All | Non-zero once PMP finishes boot initialization (host boot barrier) |
| `DVFS-STATE` | PMP -> Host | All | Live active voltage/frequency state vector across SoC domains |
| `PMPTOOL` | Bidirectional | All | Diagnostic tool command/override interface |
| `PMS-PMGR-PKT` | Bidirectional | All | Power-management packet channel with host clock/power manager |
| `PMS-DPE-PKT` | Bidirectional | All | Packet channel with Display/Power Engine |
| `PMS-DEVC-PKT` | Bidirectional | All | Packet channel with generic SoC device controllers |
| `PMS-PWRS-PKT` / `PMS-VIRT-CNTR` | Bidirectional | M4 Max (`t6041`) | Multi-die power-state & virtual counter channels |
| `PMS-C1PPT-PKT` | Bidirectional | A18 Pro (`t8140`) | Mobile peak-power throttling packet channel |
| `SOC-DEV-PKT` | Bidirectional | All | Generic SoC device control packets |
| `SOC-DEV-PS-REQ` | Host -> PMP | All | SoC device power-state transition requests |
| `SOC-DEV-PS-ACK` | PMP -> Host | All | SoC device power-state transition acknowledgements |
| `SOC-DEV-DVFS` | Host -> PMP | All | Per-device DVFS performance level votes (VENC, AVD, JPEG, MSR scaler, ProRes codec, etc.; mapped via `soc-device` 124-byte descriptors) |
| `SOC-DEV-BWR` | Host -> PMP | M4, M4 Max, M5, M6 (`NOT-USED` on A18 Pro) | Per-device memory & fabric **Bandwidth Requests** (Guaranteed Real-Time, Real-Time, Isochronous, Non-RT) |
| `DVFS-CEIL` | Host -> PMP | M4, M4 Max, M5, M6 (absent on A18 Pro) | Host-imposed DVFS ceiling vote (`domain | (max_state << 16) | (flags << 24)`) |
| `MC-DRV-TO-CTRL` | Host -> PMP | All | System Level Cache (SLC) quota & stream commands from host memory-cache controller (4 quota groups packed per entry) |
| `MC-CTRL-TO-DRV` | PMP -> Host | All | SLC quota controller acknowledgements and status |
| `AVD-NRG` / `SOC-AON-NRG` / `SOC-REST-NRG` | PMP -> Host | M4, A18 Pro, M5, M6 | Hardware energy accumulator telemetry (Video Decoder, Always-On, Rest-of-SoC) |
| `FAST-DIE-CE` | PMP -> Host | All | Fast-Die thermal controller effort / throttle output |
| `LTS-VOLT-CAP` | PMP -> CLPC | All | Lifetime Servo (TDDB reliability) CPU/SoC voltage cap |
| `LTS-TO-GFX` | PMP -> GPU | All | Lifetime Servo (TDDB reliability) GPU voltage/temperature cap |
| `SMC-TO-PPM` / `PPM-TO-SMC` (`PPM-TO-SMC2`) | SMC <-> PPM | All | Peak Power Management & Closed-Loop Power Servo budget exchange |
| `CLPC-TO-SMC` / `FAST-DIE-TO-SMC` / `MEMC-TO-SMC` | SoC -> SMC | All | CPU performance, Fast-Die thermal, and memory controller telemetry to SMC |
| `PMU-TO-CLPC` / `GFX-TO-SMC` / `ANE-TO-SMC` / `PMU-TO-GFX` | PMU/SoC <-> SMC | M4, A18 Pro (migrated to **AON-PTD** on M5/M6) | PMU current/voltage and GPU/ANE thermal-power telemetry |
| `PMP-TO-GFX` | PMP -> GPU | M4 Max | Direct PMP-to-GPU coordination channel |

---

## 5. How the Multi-Agent Voting Mechanics Actually Work

The "voting mechanic" spans **four coordinated arbitration layers** across PMP and PMC rather than a single register:

### 5.1 Hardware PMC Floor Voting (CPU/CLPC + PMP -> PMC)

- The Always-On PMC maintains **per-master hardware floor registers** and computes the hardware maximum across all active masters (`max(CLPC_vote, PMP_vote, ...)`), bounded by ceiling overrides (`pmc-voter-ceil-override-mask`).
- **CPU Performance Controller (CLPC) PMC Voter Register Layout:**
  - **Gen 26.6.2 (M4 / A18 Pro):** CLPC aggregates active E-cluster, P-cluster, and auxiliary requester floors into one 32-bit lock-free MMIO write:
    - Bits `[3:0]`: `mem_floor` (4-bit DRAM/DCS minimum performance state)
    - Bits `[7:4]`: `soc_floor` (4-bit SoC/fabric minimum performance state)
    - Bits `[31:24]`: Optional hysteresis/release qualifier byte applied only when lowering floors.
  - **Gen 27.x (M5 / M6):** Expands `soc_floor` and `mem_floor` aggregation to **four requester lanes** and adds a third hardware voted domain in the same 32-bit register:
    - Bits `[3:0]`: `mem_floor`
    - Bits `[7:4]`: `soc_floor`
    - Bits `[23:16]`: **`ane_floor` (NEW in 27.x — Neural Engine minimum performance state floor)**
    - Also adds explicit quiesce handling and idle-residency counter clearing on M5/M6.
- **PMP's Side of PMC Voting:** PMP aggregates all non-CPU SoC device DVFS votes, bandwidth requests, thermal constraints, and lifetime caps, then submits its own `PMC Floor` and `PMC 2D State` votes to PMC over PMP's internal PMC driver channel (monitoring `PMC BWR latency` and asserting `PMC Keep Alive`).

### 5.2 Per-Device DVFS & Bandwidth Voting (Media / Display / GPU / I/O -> PMP via PTD)

- **Media & Fixed-Function DVFS (`SOC-DEV-DVFS`):** Each SoC engine (video encoder/decoder, JPEG, scaler, ProRes codec, ISP, etc.) has a numbered descriptor in the device tree (`soc-device` table, 124-byte records with 32-bit ID at `+0` and ASCII name at `+116`) mapped to a dedicated slot inside the `SOC-DEV-DVFS` PTD range. Writing a virtual performance level (`VMIN`, `VNOM`, `VMAX`, `VOVD`, and `VOVD2` on M5) requests that minimum operating point for the engine's clock/voltage domain.
- **Bandwidth Request Voting (`SOC-DEV-BWR`):** High-bandwidth masters (Display, Camera/ISP, GPU, Neural Engine, NVMe/ANS, USB4/Thunderbolt `ATC0`–`ATC3`, PCIe) vote traffic requirements categorized by QoS class: **Guaranteed Real-Time (`GRT`)**, **Real-Time (`RT`)**, **Isochronous (`ISOC`)**, and **Non-Real-Time (`NON-RT`)**. PMP translates aggregate bandwidth + latency constraints into DRAM (`DCS`) and fabric (`SOC-NI0..9`, `AFI`, `AFC`, `AFR`) clock floors and monitors BWR catch-up latency against microsecond thresholds.
- **Ceiling Votes (`DVFS-CEIL`):** Thermal policies, power servos, or host overrides write hard upper bounds into `DVFS-CEIL` (`domain | (ceiling_state << 16) | (flags << 24)`). On M5/M6, PMP firmware adds unified per-domain `floor` and `ceil` constraint tables.

### 5.3 Power-State Domain (PSD) & Device Power Voting

- **PTD Power Requests (`SOC-DEV-PS-REQ` / `SOC-DEV-PS-ACK`):** Consumers request active/gated power states and latency tolerances on shared Power State Domains; PMP tracks reference counts and acknowledges transitions.
- **Mailbox Power Votes (EP `0x20`):** GPU and Display (`DISP`) assert and release coarse power leases directly via serialized EP `0x20` messages (`0x0020_F501...` / `0x0020_F801...`), ensuring PMP powers and holds shared fabric/voltage rails before the GPU or Display coprocessor runs.

### 5.4 System Level Cache (SLC / Memory Cache) Quota Voting (`MC-DRV-TO-CTRL`)

- A largely undocumented role of PMP is acting as the **real-time SLC way/quota arbiter**.
- The host memory-cache controller packs per-client-group quota requests (4 quota groups per 64-bit entry, with size and priority flags) into `MC-DRV-TO-CTRL` PTD entries. PMP validates min/max quota policies per DSID group (`mc_ctrl_grpXX_{min,max}_quota`, `mc-cue-quota-cfg`), enforces hardware way-allocation registers on the memory cache controller, and acknowledges via `MC-CTRL-TO-DRV`.

---

## 6. Complete Catalog of Everything PMP Controls & Monitors

Beyond voting, PMP firmware runs eight continuous closed-loop control and telemetry subsystems:

- **SoC, Fabric, Memory & Accelerator DVFS Engine:** Drives voltage/frequency transitions across all non-CPU voltage rails and clock domains (supporting parallel and serial `VMAX`/`VMIN` transitions, dynamic voltage-frequency filters, and on M5+ `VOVD2` overdrive states; on M4 Max / M5 Max also manages multi-die Closed-Loop Voltage Regulator `CLVR` telemetry across CPU, GPU, fabric, and SoC rails).
- **Fast-Die Thermal Controller & SOCHOT Protection:** Samples on-die temperature sensors (`temp-sensor`, plus M6 per-sensor `accuracy-offset` and `spatial-offset` calibration), drives a rapid microsecond-scale hotspot control loop (`hs-target`, `engage-delta`, `Fast-Die CE` effort output) to throttle CPU, GPU, ANE, and SoC domains before silicon junction limits are breached, and triggers hardware `SOCHOT` alarms (`alarm0`/`alarm1`).
- **Lifetime Reliability Servo (LTS / TDDB):** Continuously builds a Voltage-Temperature stress histogram (`Volt-Temp HM`) to model cumulative Time-Dependent Dielectric Breakdown (TDDB) aging over the product's service life. Emits dynamic maximum voltage/temperature caps to CPU/CLPC (`LTS-VOLT-CAP`), GPU (`LTS-TO-GFX`), and thermal monitors (M5 adds runtime `tddb-af_t` and `tddb-ki` tuning parameters).
- **System Level Cache (SLC) Quota & Stream Manager:** Arbitrates dynamic cache way quotas per DSID / client stream across GPU, Display, Media, ANE, and CPU traffic, tracking per-group hit/miss statistics and DRAM/cache stall counters.
- **Power Budgeting & Peak Power Management (PPM / CPMS) Bridge:** Aggregates per-window energy and power metrics via the hardware **Power Window Controller (PWC)** (`Window 0` clock-gating, power-gating, WFI residency, `Q-TICKS`, `STRESS-0..3`, M5 Max `STRESS-0..3-LIM0..3`, `THROT-*-SUM` throttle accumulators) and exchanges real-time power budgets with SMC and host CPMS power servos over PTD / AON-PTD.
- **Cooling Fan Closed-Loop / Host Override Interface:** Exposes fan RPM read/write over the dedicated Thermal coprocessor mailbox endpoint.
- **Hardware Telemetry, Error Assist & Live Property Export:** Streams structured counters (DRAM bandwidth, fabric utilization per `SOC-NI` node, memory latency, stall cycles, die temperatures, rail energy) via the system performance-counter channel, the EP `0x20` dynamic property bridge, SRAM hotspot telemetry tables, and optional diagnostic scratch-trace buffers (added in M5). Also accepts emergency DRAM/fabric PTD writes from host SoC error handlers during fatal fault capture.
- **Boot-Time Feature Patching (Firmware Patch Table):** Accepts ~40 4-byte configuration tags patched by the host prior to core release, controlling platform identity (`BDID`, `DVID`, `DCAP`, `DCHD`, `CVAR`), PMC linkage (`PMC_`, `PMCV`, `PMCB`, `PMCX`, `PMCM`), power/clock-gating overrides (`PWRG`, `CLKG`), energy/bandwidth/utilization/GPU/DRAM statistics (`NRGD`, `NRGS`, `DSTS`, `BSTS`, `USTS`, `PSTS`, `AGXS`), Fast-Die/PBatt/PMU telemetry (`FSTD`, `PBAT`, `PMUT`, `SMPL`, `PMON`), and trace/debug modes (`DBUG`, `TEST`, `DART`, `DOCK`, `TRCE`, `TCAP`, `RTEV`).

---

## 7. Version & Silicon Comparison Matrix (26.6.2 M4/A18 Pro vs 27.x M5/M6)

| Subsystem / Interface | Gen 26.6.2 — M4 / M4 Max (`t8132` / `t6041`) | Gen 26.6.2 — A18 Pro (`t8140`) | Gen 27.x — M5 / M5 Max (`t8142` / `t6050`) | Gen 27.x — M6 (`t8152`) |
| --- | --- | --- | --- | --- |
| **Coprocessor Wrapper** | `ascwrap-v6` | `ascwrap-v6` | `ascwrap-v6` | **`ascwrap-v8`** (updated doorbell/mailbox IRQ path) |
| **SRAM Data Base (`+0x234`)** | `0x3C000` | `0x3C000` | `0x3D000` | `0x3B000` |
| **EP `0x20` & Thermal Wire Protocol** | Base v2 (`0x10..0x15`, `0x20..0x21`, `0x30..0x37`, fan `0..5`) | Identical | Identical | Identical (+ PSD dashboard drain wait) |
| **SoC-PTD vs AON-PTD Split** | Both present; 30 (M4) / 29 (M4 Max) SoC-PTD ranges; PMU/SMC/GFX/ANE still on SoC-PTD | Both present; 31 ranges (`PMS-C1PPT-PKT`, `PPM-TO-SMC2`; `SOC-DEV-BWR` unused, no `DVFS-CEIL`) | **26 SoC-PTD ranges:** `PMU-TO-CLPC`, `GFX-TO-SMC`, `ANE-TO-SMC`, `PMU-TO-GFX` moved onto **AON-PTD**; host adds explicit AON-PTD detection & expanded interrupt-driven budget polling | Same AON-PTD split + **zero-hop direct MMIO PTD access** in CLPC |
| **PMC Voter Register (CLPC)** | 3 lanes; `[3:0]` mem floor, `[7:4]` SoC floor | Same as M4 | **4 lanes + NEW `[23:16]` ANE floor** (Neural Engine minimum performance-state floor), quiesce hook, idle-counter clearing | Same as M5 |
| **DVFS States & Constraints** | `VMIN`, `VNOM`, `VMAX`, `VOVD` | Adds `V*_NX` mobile voltage states | Adds **`VOVD2`** + unified `floor`/`ceil` constraint tables | Adds `F10` / extended state naming |
| **Neural Engine & Accelerators** | Single `ANE0` | Single `ANE` + `PEARL` / `PRORES` | Single `ANE0`; M5 Max adds `PMP1` (multi-PMP), `CLVR-*` closed-loop regulators, `STRESS-0..3-LIM0..3`, extended secondary executable firmware segment | **Dual ANE (`ANE0` + `ANE1`, `ANEXL0/1`)** with per-link fabric bandwidth tracking |
| **Thermal, TDDB & Diagnostics** | Fast-Die + LTS/TDDB | Adds `mc-cue-quota-cfg` & thermal-monitor integrator handoff | Adds `tddb-af_t` / `tddb-ki` tuning, `scratch-trace-*` capture, `DWWB` patch tag (`EPMP` on M5 Max) | Adds per-sensor `accuracy-offset` & `spatial-offset` calibration, `RIrW` patch tag |
| **Open-Source Linux Parity** | Coprocessor mailbox bring-up, SRAM bootargs, EP `0x20` mem/property/GPU+DISP votes, `SOC-DEV-DVFS`, read-only hotspot telemetry | Partial (bootargs/PTD overlap) | Needs AON-PTD budget interface, M5 `PMP-STATUS`/26-range PTD layout, and `[23:16]` ANE PMC voter bit | Needs `ascwrap-v8`, dual-ANE bandwidth/DVFS, and direct PTD access |
