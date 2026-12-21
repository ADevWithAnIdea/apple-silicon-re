# Suspend-to-RAM (S2R) Pre-Sleep Protocol, `S3_5_C15_C6_2` Requirement & PMC System Architecture Specification

> **Document Type:** Clean-Room Hardware & Protocol Specification
> **Target Platforms & Generations:**
> - **Gen 26.6.2 (M4-class & A18 Pro):** `t8132` (M4), `t6041` (M4 Pro / M4 Max), `t8140` (A18 Pro)
> - **Gen 27.x (M5 & M6):** `t8142` (M5), `t6050` (M5 Pro / M5 Max), `t8152` (M6)
> **Scope Note:** Covers CPU deep-sleep controls, non-coprocessor host pre-S2R hardware/PMU/SMC sequences across board × SoC combinations, the PMC + Reconfiguration Engine system architecture, and a summary of which coprocessors block S2R if left running or never booted (for full per-coprocessor suspend/resume protocols, see `Coprocessor_Suspend_Resume.md`).

---

## 1. Question 1: Is `S3_5_C15_C6_2` Mandatory for True Suspend-to-RAM?

### 1.1 Verdict

**Yes. Setting `S3_5_C15_C6_2` (bits `0` and `63`, mask `0x8000_0000_0000_0001`) before each core's final `WFI` is strictly mandatory for true Suspend-to-RAM on M3, M4, M4 Pro/Max, A18 Pro, M5, M5 Pro/Max, and M6 silicon. True S2R cannot be achieved without it on these generations.**

### 1.2 Architectural Lineage & Hardware Function

- **Historical Lineage:**
  - On M1/M2 silicon, per-core `WFI` power-down was configured via `S3_5_C15_C5_0` (`WFI_MODE = 3`, `DISABLE_WFI_RET = 1`), while cluster/L2 deep sleep was armed via `S3_5_C15_C6_0` bit `34`.
  - On M3 silicon, **`S3_5_C15_C6_2`** (in the same `op0=3, op1=5, CRn=15, CRm=6` cluster power-management register bank) replaced `S3_5_C15_C6_0` as the cluster/deep-sleep arming control while `S3_5_C15_C5_0` remained present.
  - From **M4 onward (M4, M4 Pro/Max, A18 Pro, M5, M5 Pro/Max, M6)**, `S3_5_C15_C5_0` is permanently locked / undefined at both EL1 and EL2. **`S3_5_C15_C6_2`** is the sole CPU-side system register that arms the hardware core-and-cluster power-down handshake upon `WFI`.
- **Two Distinct CPU-Offline Paths in Hardware:**
  - **Single-Core Runtime Offline (Cluster Remains Powered):** When a secondary core goes offline while at least one sibling core in the same CPU cluster remains active, the core opts out of interrupt delivery (`S3_4_C15_C10_4` bits `[1:0] = 0b11`), clears `S3_1_C15_C7_4` bit `0`, and **leaves `S3_5_C15_C6_2` clear** before entering `WFI`.
  - **Last-Core-in-Cluster Offline & System S2R (Cluster Must Power Down):** When the last active core in a cluster powers down — or for **every** core (all secondaries and the boot core) entering system S2R — the core must read-modify-write `S3_5_C15_C6_2 |= (1ULL << 63) | (1ULL << 0)` immediately before `DSB SY; ISB; WFI`.
- **Failure Mode Without `S3_5_C15_C6_2`:**
  - If any core reaches its final `WFI` without `S3_5_C15_C6_2` bits `63` and `0` set, its CPU complex never completes the hardware power-down handshake with the power manager even after MMIO complex-off (`0`), per-core stop bits, and CPM power-gating are asserted. The complex remains `BUSY`, the Always-On Reconfiguration Engine's core-idle window (~33 ms) expires, and the 5-second Always-On Reconfiguration Watchdog (`WD2`) triggers a full SoC reset instead of entering S2R.
  - **No MMIO Workaround Exists:** Writing MMIO core-stop, complex-off, or power-gate registers alone cannot force a CPU complex into deep sleep while a core has `S3_5_C15_C6_2` clear.
- **Access & Lifecycle Rules:**
  - `S3_5_C15_C6_2` is directly readable and writable at both **EL1 and EL2** (unlike the locked legacy `S3_5_C15_C5_0`).
  - It must **never** be left set during ordinary OS idle: a `WFI` executed with `S3_5_C15_C6_2` set drops the core into destructive power-down requiring a hardware reset vector wakeup.

### 1.3 Mandatory Per-Core Companion Settings (Equally Required on M4 / M5 / M6)

Setting `S3_5_C15_C6_2` alone is necessary but not sufficient; omitting any of the following companion core-side steps causes the exact same `BUSY`-complex / watchdog timeout reset failure:

- **External Debug Power-Down Release (All M4 / A18 Pro / M5 / M6):** Every core (boot and secondary) must unlock its per-core CoreSight external debug MMIO block (`EDLAR` at `+0xFB0` <- `0xC5ACCE55`) and clear `EDPRCR` (`+0x310` <- `0`) right before its final `WFI`. Leaving `EDPRCR.CORENPDRQ` asserted forces the core to only emulate power-down.
- **M5-Family Core Power-Down Gate (`S3_5_C15_C1_6`, M5 & M5 Pro/Max):** On `t8142` and `t6050`, early boot firmware leaves `S3_5_C15_C1_6` bits `[28:26]` clear (`0x1C00_0000`). If an OS runs natively without setting `S3_5_C15_C1_6 |= 0x1C00_0000` on every core prior to the final deep `WFI`, the core remains powered despite `S3_5_C15_C6_2` being set. (Do not set these bits before normal idle unless core reset-resume is supported.)
- **Core-Local Interrupt & Timer Quiesce:** Before final `WFI`, every core must mask architectural physical and virtual timers (`CNTP_CTL_EL0` and `CNTV_CTL_EL0` mask bit `1`, and when executing in VHE/EL2 also `CNTP_CTL_EL02` and `CNTV_CTL_EL02`), stop the core performance-monitor control register (`S3_1_C15_C0_0` <- `0`), and clear any pending fast-IPI status (`S3_5_C15_C1_1` <- `1`) inside the `DSB SY; ISB; WFI` loop.

---

## 2. Question 2: Exact Host Pre-S2R Sequence (Non-Coprocessor)

Once the OS enters the non-reversible pre-S2R critical section (starting with complex power-off and the S2R commit), no console I/O or blocking delays are permitted: the boot core must reach its final `WFI` within the hardware Reconfiguration Engine's **~33 ms** core-idle budget (and well inside the 5 s `WD2` watchdog window).

### 2.1 Ordered Pre-S2R Hardware & Firmware Sequence

| Phase | Target Subsystem | Mandatory Operations & Register / Bus Semantics |
| --- | --- | --- |
| **Phase A — System Sleep Notification** | SMC / Chassis Power | Write 4-byte SMC key `MBSE` (`0x4D425345`) = `'slpw'` (`0x736C7077`) to notify external power management of impending sleep, and write 1-byte SMC key `WKTP` (`0x574B5450`) = `2` (S2R wake type). Power down non-essential I/O domains (USB, PCIe, Type-C, media, display bridges) in strict **child-before-parent** order, polling each domain's actual state nibble (`[7:4] == 0`) before lowering its parent to avoid latching PMGR busy bit `11`. |
| **Phase B — Secondary Core Shutdown** | CPU Cores / PMGR CPU-Start | Each secondary core stops its core PMU (`S3_1_C15_C0_0`), masks local timers, clears its active bit in PMGR `CPU_START_STOP`, synchronizes with the boot core, releases CoreSight (`EDLAR = 0xC5ACCE55`, `EDPRCR = 0`), sets `S3_5_C15_C1_6[28:26]` (M5 family), sets `S3_5_C15_C6_2 |= 0x8000_0000_0000_0001`, and loops `DSB SY; ISB; WFI; MSR S3_5_C15_C1_1, #1`. On multi-cluster SoCs, poll secondary CPU and non-boot CPM power-state words to `PS_ACTUAL == 0`. |
| **Phase C — Watchdog & PMU Boot-Stage** | WDT / Primary PMU (`spmi0`) | Zero AP watchdog counters (`WD0_COUNT`, `WD1_COUNT`). Over the primary Always-On SPMI bus (`spmi0`, draining stale RX replies before and after on Gen-4 SPMI controllers), write **`0x50`** (AP asleep) to the primary PMU's legacy scratchpad boot-stage byte (`info-leg_scrpad + 1` — **`0xF701`** on `baku`, **`0xF801`** on `abbey`/`chapel`/`woodcote`; restored to **`0x30`** on wake). |
| **Phase D — SPMI Bus Masking** | All Active SPMI Controllers | Acknowledge pending SPMI status bits, save current notify-enable registers across all active SPMI controllers (primary `spmi0`, secondary `spmi-a0`, and any auxiliary PMU SPMI buses), and write the sleep notify mask **`0x0200_0001`** (preserving only command-reply bit `0` and PMU wake-notify bit `25`). |
| **Phase E — AON Reconfig Watchdog (`WD2`)** | Always-On Watchdog (`wdt`) | Disable AP watchdog (`+0x0C` <- `0`), disarm `WD2_CTL` (`+0x2C` <- `0`), clear `WD2_COUNT` (`+0x20` <- `0`), program the 5-second timeout (`5 × 24 MHz = 0x0727_0E00` ticks, from device-tree `simple-reconfig-wdog-icc-time`) into `WD2_ALARM` (`+0x28`), and enable `WD2_CTL` (`+0x2C` <- `1`). On M5 (`t8142`), also set the `AON_WDT_SLEEP` enable bit (`0x20`) in `aon-misc`. |
| **Phase F — PMC & Perf-State Quiesce** | PMC / PMGR Perf Domains | Disable voltage transitions, then quiesce PMC performance floors: write `0` to the AP and PMP static voter registers (`PMC + agent * 0x4000 <- 0`, and all active voter slots `0..3` plus cluster control `PMC + 0xA9C18 <- 0` on multi-cluster M4 Max/M5), and quiesce static voter interfaces. Poll until SoC reaches `Vmin` and DCS/Memory reaches its sleep performance state (`F1` / state `<= 4`, or `<= 6` on `t6041`) — if PMC is bypassed, step SoC and DCS (`ClkGenSOC + 0x5C000`) down directly. |
| **Phase G — Memory Controller & AMCC Error Mask** | MCC / AMCC / SoC-NI | Step down per-channel MCC enables (`+0x580`) and lanes (`+0x588` strobe-then-clear), clear AMCC sleep-stage bits (M4/M4 Max/M5), and zero SoC-NI tables (M5/M5 Max). **Mandatory AMCC Error Masking:** Clear `DSID_AGE_OUT` (word 0 bit `25`) and `UNEXP_RT_HIT_DIR` (word 1 bit `8`) across all AMCC planes; leaving either pending wakes the SoC within ~20 ms of commit. |
| **Phase H — AXI2AF & Domain Validation** | PMGR PS / AXI2AF Bridges | On M4 / M4 Pro / M4 Max / A18 Pro (`axi2af-hack` platforms), clear bridge enable bits (`+0x4` and `+0x8` bit `0`) on powered AXI2AF blocks before lowering them, and verify all mandatory-off sleep domains (`check-ps-b4-sleep` / device flag `0x2`) read `PS_ACTUAL == 0`. |
| **Phase I — CPM Gates, Clusters & Clocks** | PMGR PWRGATE / GPCE0 / ClkGen / CLLT | Enable CPM power-domain gating (`PMGR_SOC_PWRGATE` bit `31 = 1` for every CPU complex, e.g. `+0x60`/`+0x68`). Write `0` to non-CPU clusters (e.g. `AVE`) and poll until `0`. Write `0` to every CPU complex power register (`PMGR_SOC_GPCE0 + 0`, `+ 4`, and `+ 8` on 3-cluster SoCs). Clear `PS_AUTO_ENABLE` (bit `28`) on `SIO_CPU` and poll until settled. Park SoC clock muxes to source `0` with active bit `31` set (`0x8010_0000` / `mux 0`), polling bit `30` (`PENDING == 0`). Clear `PMGR_SOC_CLLT` event-config (`+0x30`, `+0x34` bits `[7:0]`) and early-wakeup-config (`+0x3C` bits `[17:16]`). Configure Always-On AP wake-source enable masks (`+0x08`: 8 words on M4/A18 Pro, 9 words on M5) and clear wake-source status words (`+0x28` on M4/A18 Pro, `+0x2C` on M5). |
| **Phase J — The Commit (Start S2R Timer)** | PMGR AON PST | Clean all boot-core resume state/mailboxes to DRAM Point-of-Coherency (`DC CIVAC` + `DSB SY`). Write **`1`** to **`PMGR_AON_PWR_STATE_TRANS + 0x4000`** (`S2R_TIMER_START`). This latches the hardware sleep transition in the Always-On domain. |
| **Phase K — PMU RTC Wake Alarm** | Primary PMU (`spmi0`) | If scheduling a timed wake over SPMI (either pre-commit or immediately post-commit using polled SPMI): read the 6-byte RTC counter, clear the RTC alarm event bit, write the 4-byte target wake second to the compare register, clear bit `0` of the RTC IRQ mask register, and write `0x41` (`ALARM_EN` bit `6` \| `MONITOR_EN` bit `0`) to `rtc_alarm_ctrl`. (External standby rail drops are orchestrated by SMC + the Reconfiguration Engine on `info-has_slpsmc = 1` systems; no separate PMU "go-hib" SPMI write is issued by the host OS when `function-suspend_helper` is absent from the device tree.) |
| **Phase L — AIC Mask & Boot Core Deep WFI** | AIC / Boot Core | Save and mask all external interrupt lines across all AIC dies. On the boot core: mask timers, stop core PMU, unlock CoreSight (`EDLAR = 0xC5ACCE55`, `EDPRCR = 0`), set `S3_5_C15_C1_6[28:26]` (M5 family), set **`S3_5_C15_C6_2 |= 0x8000_0000_0000_0001`**, clear `S3_5_C15_C1_1`, and loop `DSB SY; ISB; WFI`. |

### 2.2 Board × SoC Variation Matrix (PMU, SPMI, PMGR & WDT Differences)

All PMU register offsets, SPMI slave IDs (USID), wake-word counts, and optional hardware workarounds vary across **board × SoC** pairings and must be driven from the platform device tree:

| SoC & Board Class | Primary & Aux PMUs (SPMI Bus / USID) | Boot-Stage Reg (`0x50` / `0x30`) | RTC Block Base & Event Reg | Desktop Power Policy (`pm_setting`) | PMGR / MCC / WDT / Core Deltas |
| --- | --- | --- | --- | --- | --- |
| **A18 Pro (`t8140`)** — Laptop (`J700`) | Primary `pmu,baku` (`spmi0`, USID **`0x0E`**) | **`0xF701`** | Base **`0xF800`**; ctrl `0xF800`, cnt `0xF802`, cmp `0xF808`, **separate event `0xF80C`**, mask `0xF80E`; `off2wake` `0x2413` | Laptop (`pm_setting` `0xF801`, no `aapc`/`aapf`) | `axi2af-hack` required; 2 CPU complexes; 3 MCC / 4 AMCC; 8 wake words (`+0x28` status); `wdt-v2`; `CLLT` `+0x30/+0x34/+0x3C` cleared; clock muxes `+0x40038/+0x4003C/+0x40034` |
| **M4 (`t8132`)** — Laptop (`J604`, `J713`) & Desktop (`J773g`) | Primary `pmu,abbey` (`spmi0`, USID **`0x0E`**) + Aux `pmu,club` (`spmi1`, USID `0x0E`) | **`0xF801`** | Base **`0x2000`**; ctrl/event **`0x2000`** (event = bit `1`), cnt `0x2002`, cmp `0x2008`, mask `0x200E`, scrpad `0x2100` | `J773g` desktop sets **`info-has_aapc=1`** & **`info-has_aapf=1`** (managed in `pm_setting` `0x2001`); laptops omit | `axi2af-hack` required; 2 CPU complexes; 4 AMCC; 8 wake words (`+0x28`); `wdt-v2`; `ps-aon + 0xA0` left in `PS_AUTO_ENABLE` |
| **M4 Pro (`t6041`)** — Laptop (`J614s`) & Desktop (`J773s`) | 3 × `pmu,abbey` (`L1` on `spmi0`, `F1` on `spmi1`, `F2` on `spmi2`, all USID **`0x0E`**); only `L1` owns standby/PM setting | **`0xF801`** | Base **`0x2000`** (same layout as `abbey`) | `J773s` desktop adds `aapc`/`aapf`; `J614s` laptop omits | `axi2af-hack` + `check-ps-b4-sleep`; 3 CPU complexes; `wdt-v2`; multi-bus SPMI masking |
| **M4 Max (`t6041`)** — Laptop (`J614c`) | 2 × **`pmu,chapel`** (`L1` on `spmi0`, `F1` on `spmi1`, **USID `0x0B` (11)**) + `pmu,spitfire` (USID `9`) + 5 × `pmu,portier` (`spmi2..4`, USIDs `0xA`/`0xB`) | **`0xF801`** on **USID `0x0B`** | Base **`0x2000`** (same offsets as `abbey`), `off2wake` `0x281C` | Laptop (`pm_setting` `0x2001`) | **Different primary PMU USID (`0x0B`)**; 4 CPM / 3 clusters; `PMC + 0xA9C18 <- 0`; `SOC-DEV-PS-REQ` bit `33` pulse prior to WD2; `axi2af-hack` + `check-ps-b4-sleep`; `wdt-v2` |
| **M5 (`t8142`)** — Laptop (`J704`, `J813`) | Primary `pmu,abbey` (`spmi0`, USID **`0x0E`**) + Aux `pmu,club` (`spmi1`, USID `0x0E`) | **`0xF801`** | Base **`0x2000`** (`abbey` layout) | Laptop (`pm_setting` `0x2001`) | **No `axi2af-hack`**; **Gen-4 SPMI** (drain RX FIFO before/after writes); **9 wake words** (`+0x2C` status); 8 MCC / 4 AMCC / 6 SoC-NI; `aon_wdt_sleep = 0x20`; **`wdt-v3`**; **requires `S3_5_C15_C1_6[28:26]`** |
| **M5 Pro / Max (`t6050`)** — Laptop (`J714s`, `J714c`) & Desktop (`J873s`) | 3 × `pmu,abbey` (`spmi0/2/3`, USID **`0x0E`**) + `pmu,mosquito` (+ 2 × `pmu,jerez` on Max) | **`0xF801`** | Base **`0x2000`** (`abbey` layout) | `J873s` desktop adds `aapc`/`aapf`; laptops omit | 3 clusters (18 cores); Gen-4 SPMI across all buses; `check-ps-b4-sleep`; **`wdt-v3`**; **requires `S3_5_C15_C1_6[28:26]`** |
| **M6 (`t8152`)** — Desktop (`J873g`) | Primary **`pmu,woodcote`** (`spmi0`, USID **`0x0E`**) + `pmu,mosquito` + Aux `pmu,club` (`spmi1`, USID `0x0E`) | **`0xF801`** | Base **`0x2000`** (`abbey`-compatible RTC offsets), `off2wake` **`0xD81A`** | `J873g` desktop sets `aapc`/`aapf` (`pm_setting` `0x2001`) | Refactored split power-manager architecture (modular CPU-manager, cluster-complex, and PMC components); `wdt-v2`; unified `S3_5_C15_C6_2` deep-sleep WFI |

---

## 3. Question 3: General System Architecture & How the PMC Works

Modern SoC power management and sleep/wake transitions are divided across **five distinct hardware and system-firmware tiers**, separating Always-On sleep sequencing from runtime voltage/frequency arbitration and higher-level thermal/power policy:

| Tier | Component & Execution Domain | Primary Responsibilities | Coupling Across S2R |
| --- | --- | --- | --- |
| **Tier 5** | Secure Wake / Boot Monitor (Locked `RVBAR`) | Hardware reset-vector entry on every cold boot and warm wake; restores secure CPU state and branches to OS resume entry | Survives in DRAM / ROM; takes control immediately when Tier 1 releases the boot core on wake |
| **Tier 3** | High-Level Policy — PMP (64-bit Coprocessor) & CLPC | Thermal Fast-Die, TDDB reliability servo, SLC quotas, and per-device DVFS / BWR policies | Feeds aggregated rail floors down into Tier-2 PMC voter slots; restarted by OS after wake |
| **Tier 2** | **PMC** (32-bit ARMv7-M MCU, ~24–28 KiB FW) | Real-time microsecond rail/clock floor arbiter (Static/Dynamic Voters, BWR, Boost, RMBS, DVMR, DVFM, Cluster Rails -> `ClkGen`/`VCTL`) | Quiesced to `Vmin`/`F1` before S2R; **reloaded and restarted by Tier 1** during `M2A` wake |
| **Tier 1** | Always-On (AON) PST & Reconfiguration Engines (`PMGR_CE`, `GP_CE0`, `GP_CE1`, `ANE_CE` in AON SRAM) | Autonomous hardware script execution for `A2M`/`C2S`/`S2C`/`C2D`/`M2A`, DRAM self-refresh, cluster power-gating, and `WD2` supervision | **Survives S2R**; takes over on `PMGR_AON_PWR_STATE_TRANS + 0x4000 <- 1` + all-core deep `WFI` |
| **Tier 4** | External Multi-PMU Complex (`spmi0..4`) + Always-On SMC | Physical buck/LDO rails, RTC wake alarms, persistent boot-stage scratchpad, desktop AC recovery, and chassis wake policy | **Survives S2R**; receives SPMI/hardware rail-drop handshakes from Tier 1 and wake triggers for `S2C` |

### 3.1 Tier 1 — Always-On Power State Transition Controller & Reconfiguration Engines

- **Hardware Ownership of S2R:** The Always-On (AON) domain contains the **Power State Transition (PST)** controller and a bank of programmable register-script micro-engines (**Reconfiguration Engines**: `PMGR_CE`, `GP_CE0`, `GP_CE1`, and `ANE_CE`) backed by private Always-On **AON SRAM**.
- **System Firmware Programming at Cold Boot:** Stage-1 and Stage-2 early boot firmware split AON SRAM into two immutable script regions (a Stage-1 region and a Stage-2 region), compiling board- and silicon-specific register sequences from signed platform reconfiguration tables. Each engine executes deterministic micro-operations (register writes, strided multi-plane AMCC writes, register bitmask polls, and timed delays).
- **Global Power State Machine Transitions:** Once the host writes `1` to `PMGR_AON_PWR_STATE_TRANS + 0x4000` and all CPU complexes enter deep `WFI`, the Reconfiguration Engines autonomously orchestrate:
  - **`A2M` (Awake -> Memory-Retention) & `C2S` (Clock-Off -> Sleep):** Runs power-state verification (`A2M_PS_CHECK`), places DRAM into self-refresh (`DRAM_A2M_PRE_MCU_ENTRY`), parks SoC/fabric clocks, and signals the external PMU/SMC complex to cut SoC and CPU voltage rails.
  - **`S2C` / `C2D` / `M2A` (Wake -> Awake):** Triggered by an enabled AON wake source (RTC alarm, lid/key/SMC event, Wi-Fi/PCIe/USB wake). Brings up primary rails (`VDDIO12`, SoC, Memory), restores DRAM from self-refresh and runs PHY/MDLL calibration (`DRAM_C2D_POST_MCU_MDLL_CALIB`, `DRAM_M2A_POST_MCU_RESTORATION`), **reloads and restarts the PMC ARMv7-M firmware** (`DRAM_M2A_POST_MCU_M3_LOAD` and the `GP_CE0` PMC Stage-2 wake sequence), powers up the boot CPU cluster, and releases the boot core at its hardware-locked `RVBAR`.
  - **Runtime Cluster Power-Gating:** Outside of S2R, `GP_CE0` also runs compact cluster power-down/power-up scripts (`ECLUSTER`/`PCLUSTER` sequences) whenever an entire CPU cluster idles down and wakes back up.
- **Watchdog Protection:** The Always-On `WD2` timer monitors every sleep/wake transition; if any `A2M`/`C2S`/`M2A` poll or CPU deep-WFI handshake stalls for 5 seconds, `WD2` resets the SoC.

### 3.2 Tier 2 — How the PMC Works (32-Bit ARMv7-M Real-Time Arbiter)

- **Physical Processor & Memory Map:** The PMC is a dedicated 32-bit ARMv7-M microcontroller executing a compact ~24–28 KiB firmware image (`__VECTORS` at `0x0` with 147–172 vectors and 27 active NVIC hardware IRQs, `__TEXT` at `0x0010_0400`, `__DATA`/BSS in ~12–15 KiB private SRAM at `0x1000_0000`).
- **Execution Model:** After reset (at cold boot and after every `M2A` S2R wake reload), PMC clears BSS, configures its NVIC vector table (`VTOR = 0`), enables its hardware interrupt lines (organized as 6 rail-event pairs, 4 agent/mailbox interrupts, and 8 fault/assert lines), and runs a strictly **interrupt-driven `WFE` event loop**.
- **Core Responsibilities:** PMC acts as the low-latency hardware arbiter between all software/hardware performance requesters and the physical PMGR clock generators (`ClkGen` for `SOC`, `DCS`, `FABRIC`), latency trackers (`CLLT`), and voltage-regulator actuators (`VCTL`/SPMI):
  - **Per-Agent Static Floor Voters (`+0x00000 + agent * 0x4000`, status `+0x00004`, enables `+0xAC000 + rail * 4`):** Each master agent defined in the platform device tree (`voter-agent`: typically `PMP` = agent `0`, `CLPC` = agent `1`, `AP` = agent `3`) writes its requested floor vector into its private 16 KiB-strided MMIO slot and optionally polls its pending bit (`1 << agent`). PMC arbitrates the hardware maximum across all enabled agents per rail and drives voltage/frequency transitions in the required voltage-before-frequency (up) or frequency-before-voltage (down) order.
  - **Bandwidth Request (`BWR`) & Boost Shared Memory (`+0x20000 + idx * 0x4000` / `+0x64000 + idx * 0x4000`, enables `+0xAC020` / `+0xAC028`):** Hardware-mapped request tables allowing fabric/memory agents to inject burst bandwidth and latency-boost floors directly into PMC's arbitration loop.
  - **RMBS (`+0x60000`, enable `+0xAC024` bit `0` = DCS mask, bit `1` = Keep-Alive mask):** Resource-retention bitmap keeping memory (`DCS`) and critical rails active across transient idle windows.
  - **DVMR (`+0xA4000` control / `+0xA4020` pending / `+0xA9C14` active count) & DVFM (`+0xA8000 + idx * 0x80`):** Dynamic voltage margining and frequency-management tables for silicon aging/droop margins.
  - **Cluster Rail Control (`+0xA9C18` control / `+0xA9C1C` status) & Dynamic State Changes (`+0x78000`):** Coordinates rail state transitions for powered clusters and device domains, publishing live resolved, target, and current rail state vectors into telemetry registers (`+0xAA000`–`+0xAA0A8`).
  - **Fault Reporting Mailbox (`+0x14810` / `+0x14814`):** On an internal assertion or transition-latency violation, PMC writes magic `0xDEADFEED` + assert ID into its mailbox and raises an interrupt to the host power manager, which reads rail limit/latency/vector telemetry (`+0xAA058..+0xAA0A8`) for diagnostics.
- **Host OS Contract Around S2R:**
  - **Sleep Entry (`quiesce`):** Host drops AP and PMP static voter floors to `0` and quiesces static voter interfaces so PMC lowers SoC and DCS rails to `Vmin`/`F1` cleanly before the Reconfiguration Engine asserts `A2M`.
  - **Wake (`restore`):** After the Reconfiguration Engine reloads PMC firmware during `M2A`, the host OS re-enables the static voter interfaces (`PMP`, `CLPC`, `AP`) and `RMBS` (`+0xAC024`) to restore normal dynamic voting.

### 3.3 Tier 3, Tier 4 & Tier 5 Integration

- **PMP & CLPC (Tier 3):** PMP (64-bit coprocessor, booted by the host OS after cold boot and restarted on S2R wake) and CLPC handle higher-level thermal, reliability (TDDB), cache-quota, and per-device DVFS policies, feeding their aggregated rail floors down into PMC's Tier-2 voter slots.
- **External PMU Complex & SMC (Tier 4):** The Always-On SMC manages system-level sleep/wake policy (`MBSE`, `WKTP`, lid/power-button/charger events, and `info-has_slpsmc` external standby), while the multi-chip SPMI PMU hierarchy provides physical buck/LDO rails, RTC wake alarms, persistent boot-stage scratchpad (`0x30` awake / `0x50` asleep), and desktop AC-power-recovery controls (`pm_setting`).
- **Locked Wake Vector (Tier 5):** Because early boot firmware permanently locks every CPU core's hardware reset vector (`RVBAR`), every core waking from S2R re-enters through the resident secure monitor / boot object with MMU off. The boot object detects a warm wake from DRAM-retained state, restores EL2/secure CPU configuration, and branches to the OS's saved physical resume entry point (which re-enables CPU clusters, restores PMGR/MCC/clock/AIC/SPMI/PMC state, resets the PMU boot-stage byte to `0x30`, and disarms `WD2`).

---

## 4. Coprocessor S2R Blockers & Never-Booted Behavior

Although full per-coprocessor suspend/resume protocols live in `Coprocessor_Suspend_Resume.md`, bring-up requires knowing which coprocessors actually block hardware S2R entry if left running or never booted. Most `user-power-managed` coprocessors (PMP, SMC core, SIO, second-generation primary GPU) receive **no** endpoint-0 sleep message during ordinary S2R; coprocessors only affect S2R through three hardware conditions:

1. **Mandatory-off PMGR power domains (`check-ps-b4-sleep` / `A2M_PS_CHECK` / `axi2af-hack`)** must reach `PS_ACTUAL == 0` with bus/DMA traffic quiesced so the Reconfiguration Engine can enter `A2M` within the 5-second `WD2` timeout.
2. **In-flight I/O and volatile firmware state** must be flushed before the Reconfiguration Engine cuts SoC rails.
3. **Always-on / wake-owning coprocessors** must be notified of sleep and have non-wake interrupts quiesced so they coordinate external standby rails and do not immediately trigger a spurious wake.

### 4.1 Effect of Skipping Shutdown on a Running Coprocessor

| Coprocessor Group | Hardware Behavior if Left Running / Un-Messaged | Blocks S2R? |
| --- | --- | --- |
| **Display (`DCP` / `DCPEXT`), GPU (`GFX` / `GFX1`), Thunderbolt / Type-C PHY / USB, Accelerators (`ANE`, video, media)** | Powered PMGR domains (`Display` and extensions are explicitly listed in `device-check-ps-b4-sleep`; M4-family / A18 Pro also require all `axi2af` bridge domains off) and active bus/DMA traffic prevent `A2M` completion, causing a **5-second `WD2` timeout reset**. If rails are cut without quiescing, hardware comes back wedged on resume. | **Yes (5 s `WD2` reset)** |
| **Storage (`ANS2` / NVMe)** | Active queues/DMA can stall memory-controller quiesce or trigger an immediate wake; cutting rails without the vendor NVMe suspend handshake (`CC.SHN = 0b11`, polling `CSTS.SHST == 0b10`) risks FTL/data corruption and an unrecoverable controller on wake. | **Can block / corrupts storage** |
| **SMC (Always-On)** | The SMC core itself is never stopped across S2R, **but** omitting `MBSE = 'slpw'` and `WKTP = 2` leaves SMC treating the AP as awake, breaking external standby rail drop (`info-has_slpsmc = 1`) and wake attribution. | **Yes (breaks rail drop / wake)** |
| **SEP (Secure Enclave)** | Core control is hardware-filtered (`cpu-ctrl-filtered`), so the AP cannot halt it via `CPU_CONTROL`; instead, the host sends the control-endpoint sleep opcode (`0x0C`, sub-type `2`, 15 s deadline) and waits for SEP's self-power-gate via PMGR pre-sleep handoff. Skipping this can hold its power gate or break the wake/timebase handshake. | **Can block / break wake** |
| **AOP / AOP2 / MTP (Touch & Keyboard)** | Remain powered across S2R, so skipping their message-only quiesce does not block rail drop — **but** unquiesced sensor/touch events or unmasked mailbox interrupts will **immediately wake the SoC** after commit. | **Spurious immediate wake** |
| **PMP, SIO** | Neither receives a host endpoint-0 shutdown message on ordinary S2R. PMP's rail floors are dropped via Tier-2 PMC static voter registers (`Phase F`), and SIO only requires clearing `PS_AUTO_ENABLE` (bit `28`) on `SIO_CPU` (`Phase I`). | **No** |

### 4.2 Coprocessors Never Booted by the Host OS

- **Host-booted coprocessors (`GPU`, `ANE`, media engines, `Thunderbolt` / `Type-C PHY` / `USB`, `MTP`, `AOP`, `PMP`, `SIO`):** Leaving them unbooted **does not block S2R**, provided their PMGR power domains remain powered off (`PS_ACTUAL == 0`). An OS does not need to boot a coprocessor solely to shut it down.
- **Four exceptions already booted or powered by early boot firmware before the OS starts** (these must still be handled even on a minimal headless bring-up):
  1. **SMC:** Pre-loaded and running before AP entry; still requires `MBSE = 'slpw'` and `WKTP = 2` before sleep (and `MBSE = 'waka'` on wake).
  2. **PMC (32-bit ARMv7-M MCU):** Loaded and started by early boot firmware; still requires quiescing static voter floors to `0` (`Phase F`) so SoC and DCS reach `Vmin`/`F1` before `A2M`.
  3. **Display PMGR Domain:** Early boot firmware leaves the primary display power domain enabled for the boot framebuffer; the host must still power down the display PMGR domain (`PS_ACTUAL == 0`) even if it never boots `DCP` firmware.
  4. **SEP:** Booted by its own ROM before OS entry; still requires its sleep handshake and self-power-gate handoff if active.
