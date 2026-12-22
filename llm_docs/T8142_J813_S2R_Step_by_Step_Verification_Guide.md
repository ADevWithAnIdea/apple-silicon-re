# M5 (`t8142` / J813) Suspend-to-RAM: Step-by-Step Sequence & Verification Guide

**Target:** Apple M5 (`t8142`), MacBook Air 13" / 15" (`J813` / `J815`), macOS 27.x firmware environment (`mBoot` / iBoot 27.x).  
**Scope:** Complete hardware suspend-to-RAM (S2R) entry sequence from boot prerequisites through the boot core's final `WFI`, with a concrete hardware verification check for every step.

---

## 0. Persistent Diagnostics: PMU Scratchpad & Watchdog Forensics

Once USB-C / `ATC0` is torn down (in Phase 1 if a debug link must be cut on the same port, or in Phase 3 otherwise), live console output stops. To avoid flying blind, use the primary PMU's non-volatile scratchpad over polled `nub-spmi0` (`0x388714000`, USID `0x0e`). These bytes survive **both** a watchdog (`WD2`) reset and a real S2R warm wake.

### 0.1 Available Scratchpad Space (J813 ADT)
| PMU / Bus | Bank | Address Range | Size | Usage Rules |
|---|---|---|---|---|
| `pmu-main` (`nub-spmi0`, USID `0x0e`) | Main scratchpad (`info-scrpad`) | `0x8000` – `0xa7ff` | 10,240 B (`0x2800`) | Leave `0x8000`–`0x8307` (boot/PMU) and `0xa780`–`0xa7ff` (`lpm_log`/`lpm_ctrl`) untouched. **`0x8308`–`0x8aff` (~2 KiB)** and **`0xa300`–`0xa77f` (1,152 B)** are free. `0x8b00`–`0xa2ff` is `socd` (6 KiB crash buffer). |
| `pmu-main` (`nub-spmi0`, USID `0x0e`) | RTC scratchpad (`info-rtc_scrpad`) | `0x2100`+ | Small | Low bytes used by firmware/RTC; `0x2110`+ has a handful of spare bytes. |
| `pmu-main` (`nub-spmi0`, USID `0x0e`) | Legacy scratchpad (`info-leg_scrpad`) | `0xf800`+ | Reserved | `0xf801` = boot stage (`0x50` for S2R, `0x30` normal), `0xf802` = panic counter, `0xf803` = reset reason. Do not use for logging. |
| `pmu-aux` (`nub-spmi1`) | Main scratchpad (`info-scrpad`) | `0x8000` – `0x8fff` | 4,096 B (`0x1000`) | Additional spare bank if needed. |

### 0.2 Safe Polled SPMI Gen-4 Write Protocol (`nub-spmi0` @ `0x388714000`)
Whenever writing scratchpad bytes or PMU registers in polled mode:
1. Save `SPMI4_NOTIFY_ENABLE` (`+0x420`) and clear reply IRQ bit 0 (`enable & ~1`).
2. Drain any unread words from `SPMI4_REPLY` (`+0x220`) while `SPMI4_STATUS` (`+0x200`) bit 30 (`RX_EMPTY`) is `0`.
3. Write command word to `SPMI4_CMD` (`+0x210`): `((reg16 << 16) | (1 << 15) | (usid << 8) | (0x30 | (len - 1)))`, followed by the 1–8 data bytes packed in 1–2 32-bit writes to `+0x210`.
4. Poll `+0x200` until bit 30 (`RX_EMPTY`) becomes `0`, then **read `+0x220` (`REPLY`)** to drain the response FIFO (leaving unread replies can keep the SPMI interrupt line asserted).
5. Write `1` to `SPMI4_NOTIFY_ACK` (`+0x620`) and restore `+0x420`.

> **Timing rule:** Log freely in Phases 1–4 *before* clearing `GPCE0`. After `GPCE0` is cleared, the A2M Reconfig Engine imposes a **~33 ms** deadline for all cores to enter deep `WFI`—limit post-`GPCE0` scratchpad writes to a few bytes.

### 0.3 Recommended Scratchpad Layout (`0x8308`+)
- `0x8308`: Magic (`0xa5`)
- `0x8309`: Last completed step ID (`0x01`..`0x6f`)
- `0x830a`..`0x830f`: Step-specific status/error flags and register snapshots
- `0x8310`..`0x8aff`: Append-only structured trace records (`[step_id, sub_code, u32_val]`) cleared on the next boot after reading.

---

## Boot Prerequisites (Before Suspend Begins)

These hardware states are normally established at OS boot by XNU. In a minimal bringup harness booted straight from iBoot, they are **not** set by iBoot and must be performed before or at the start of Phase 1.

### Step 0.1 — Arm Core/Cluster Power-Gate Wake Bits
- **Registers:** `PMGR_PWRGATE` base `0x380724000`:
  - `0x380724000` (E-cluster wake gate): RMW `|= BIT(31)`
  - `0x380724060` (P-cluster / boot core P0 wake gate): RMW `|= BIT(31)`
- **Verification:**
  - Read back `0x380724000` and `0x380724060`.
  - **PASS:** Bit 31 (`0x80000000`) reads back `1` in both registers.

### Step 0.2 — Enable `PS_AUTO_ENABLE` on XNU's Boot Power Domains
iBoot leaves ~54 OS-managed PMGR domains powered ON with `AUTO_ENABLE` (bit 28) clear. Leaving them without `AUTO_ENABLE` can prevent hardware auto-gating during A2M.
- **SoC PMGR (`0x380700000` + offset, 41 words):**
  `0x118, 0x120, 0x138, 0x140, 0x170, 0x178, 0x180, 0x290, 0x2b8, 0x2c8, 0x2d0, 0x2f0, 0x300, 0x308, 0x328, 0x348, 0x350, 0x358, 0x360, 0x368, 0x390, 0x398, 0x3a0, 0x3a8, 0x410, 0x418, 0x430, 0x438, 0x440, 0x448, 0x450, 0x458, 0x460, 0x468, 0x470, 0x478, 0x480, 0x488, 0x578, 0x598, 0x5a0`
- **AON PMGR (`0x388280000` + offset, 13 words):**
  `0x58, 0x60, 0x68, 0x70, 0x78, 0x88, 0x98, 0xa0, 0xa8, 0xc8, 0xd0, 0xd8, 0xe0`
- **Operation (only for words currently ON, i.e., actual state `bits [7:4] != 0` and bit 28 clear):**
  1. Read `val`.
  2. Write `val & ~0x300` (clears sticky `WAS_CLKGATED`/`WAS_PWRGATED` flags), read back.
  3. Write `(val & ~0x300) | (1 << 28)` (`PS_AUTO_ENABLE`).
  - **Do NOT touch domains marked `no_ps` in the ADT** (such as `DCS0..7`, `AMCC0_P0..P3`, `AFCMCCNI0`, `AOP2_CPU`, `NUB_*`, `FPWM1`). Writing `no_ps` words can stall PMGR/A2M.
- **Verification:**
  - Read back every modified word after a short delay (1 ms).
  - **PASS:** No SError/hang; none of the words transitioned to an unintended state or latched `PS_BUSY` (bit 23 stuck at `1`). Note: some domains clear bit 28 on readback in hardware once armed—check that the two-step write completed cleanly and `actual` (`[7:4]`) matches `target` (`[3:0]`).

---

## Phase 1: Pre-Quiesce Platform Preparation

### Step 1.1 — Arm a Long Guard Watchdog (Optional for Bringup)
- **Operation:** Arm `WD2` (`0x3882b0020`..`0x2c`) with a generous timeout (e.g., 30–60 s) so any hang during Phases 1–2 recovers cleanly.
- **Verification:** Read `0x3882b0020` (`WD2_COUNT`) twice 10 ms apart; verify the counter is incrementing at 24 MHz (~240,000 ticks) and `0x3882b002c` bit 0 is `1`.

### Step 1.2 — Check and Handle the USB-C Debug Link & Port Controllers (`HPM`)
- **Hardware:** `nub-spmi-a0` at `0x388908000`; USB-C PD controllers (`SN201202x`): `hpm0` at USID **`0x0c`**, `hpm1` at USID **`0x0a`**.
- **Check `DEBUG_SWITCH` first:** Read AON PMGR `0x3882800c0` (`DEBUG_SWITCH`, actual state in `bits [7:4]`).
  - If `0x3882800c0` bits `[7:4] != 0`, an active USB-C VDM debug link is holding the debug switch and debug domains ON. Lowering `ATC0_*` on the SoC will **not** drop `0x3882800c0`.
  - **Cutting a live debug link (MUST happen BEFORE Step 1.3 `MBSE = 'slpw'`):**
    1. On the debug port's HPM (over `nub-spmi-a0`): send SPMI `WAKEUP` (`0x13`), select page `0x08` (`CMD1` via `ZERO_WRITE 0x80` with `page << 8`, polling register `0x00` until `(val & 0xff) == 0x08`), then `EXT_WRITE(4)` to `0x20` (`DATA`) with cold-reset command `0x64696147` (`'Gaid'`).
    2. Wait for the PD contract to drop and re-establish (poll page `0x3f` `POWER_STATUS` bit 0 = connected & bits `[3:2] == 3` PD mode, up to ~1.5 s; retry up to 3 times if no contract returns).
    3. Poll/drain the SMC outbox until quiet (the SMC sees the port reset as a cable unplug/replug—draining it *before* `MBSE = 'slpw'` prevents the SMC from recording it as a sleep wake reason!).
- **Put both port controllers into S3 (`SSPS = 3`):**
  For each HPM (`0x0c` and `0x0a`):
  1. SPMI `WAKEUP` (`0x13`).
  2. Select page `0x09` (`DATA1`), `EXT_WRITE(1)` to `0xa0` with `0x03` (`S3`).
  3. Select page `0x08` (`CMD1`), `EXT_WRITE(4)` to `0xa0` with `0x53505353` (`'SSPS'`).
  4. Poll page `0x08` (`CMD1`) register `0x20` (re-selecting page `0x08` before each read, 1 ms spacing, up to 100 ms) until it reads `0x00000000`.
  5. Send SPMI `SLEEP` (`0x11`).
- **Verification:**
  - **HPM `SSPS`:** Page `0x08` (`CMD1`) reads `0x00000000` (command completed cleanly, not `'!CMD'` or timeout).
  - **Debug switch:** Read `0x3882800c0` and stamp it to PMU scratchpad. **PASS:** `(val >> 4) & 0xf == 0` (debug switch domain is OFF). If it is still `0xf`, the debug link was not dropped and will keep debug domains active across commit.

### Step 1.3 — Warn the SMC (`MBSE = 'slpw'`)
- **Operation:** Over the SMC RTKit endpoint (`0x20`), write 32-bit key `MBSE` = `0x736c7077` (`'slpw'`).
  - If a debug link was just cut in Step 1.2, poll the SMC outbox for ~200 ms after `'slpw'` so any late port notifications settle.
  - Note: On J813, writing `pmVC` or `WKTP = 2` is not required.
- **Verification:**
  - SMC returns status `0` (ACK) for the `MBSE` write.
  - Stamp step ID + SMC return code to PMU scratchpad. **PASS:** return code == `0` and no SMC fault/crash notification in the outbox.

### Step 1.4 — Hold / Park Secondary CPUs
- **Operation:** (Full OS / SMP only; skip if the 9 secondary cores were never booted.) Offline/park all 9 secondary cores (6 E-cores + 3 P-cores) in a holding pen with IRQs masked so no other core touches MMIO from this point onward.
- **Verification:**
  - Every secondary core sets its per-CPU "held" flag in coherent memory; boot core verifies all 9 flags set within timeout (or, in a single-core harness, read `ECPU_0..5` `0x380700000..0x28` and `PCPU_1..3` `0x380700038..0x48` and confirm actual state `[7:4] == 0` on all 9).

---

## Phase 2: Coprocessor Quiesce & PMGR Domain Matching

Order here is strict because of inter-coprocessor dependencies:
`Displays -> SEP (last abort point) -> PS write-disable unlock -> GPU -> PMGR match & wake arm -> ANS -> SIO -> PMP -> SMC final sleep`.

### Step 2.1 — Quiesce Display Coprocessors (`DISPEXT0`, `DISPEXT1`, `DISP`)
Display goes down *before* GPU, in order: **`DISPEXT0` -> `DISPEXT1` -> `DISP` (internal)**.
- **For each active display coprocessor:**
  1. Quiesce/idle its RTKit firmware (`IOP_PWR_STATE = 0x0201` / `AP_PWR_STATE = 0x0201`, drain replies).
  2. Lower its `ADMA` child domain (if ON) and wait for actual state `== 0`:
     - `DISPEXT0_ADMA`: `0x380700420`
     - `DISPEXT1_ADMA`: `0x3807003b0`
     - `DISP_ADMA`: `0x380710068`
  3. Halt its ASC core (`CPU_CTRL` `+0x44 = 0`, written twice if running):
     - `DISPEXT0`: `0x506e00044`, `DISPEXT1`: `0x3aae00044`, `DISP`: `0x286e00044`.
  4. For internal `DISP` (`0x380710000`): clear `PS_AUTO_ENABLE` if set, then write its retention words in `PMGR_PWRGATE`:
     - `0x3807251cc = 3`
     - `0x3807251f0 = 0`
  5. Lower `CPU` -> `FE` -> `SYS` domains and wait for actual state `== 0`:
     - `DISPEXT0`: `0x380700428` (`CPU`), `0x380700418` (`FE`), `0x380700308` (`SYS`)
     - `DISPEXT1`: `0x3807003b8` (`CPU`), `0x3807003a8` (`FE`), `0x3807002b8` (`SYS`)
     - `DISP`: `0x380710000` (`CPU`, plus any ON sub-domains `0x380710008..0x78`), `0x380700318` (`FE`), `0x380700290` (`SYS`).
- **Verification:**
  - Read back all 3 `ADMA` words, all 9 `CPU`/`FE`/`SYS` words, and all 3 ASC `+0x44` control words.
  - **PASS:** Every `PS` word has actual state `[7:4] == 0` and `PS_BUSY` (bit 23) `== 0`; every ASC `+0x44` bit 4 (`RUN`) `== 0`. (Note: backlight on/off is **not** a reliable indicator—verify the actual PMGR PS registers!)

### Step 2.2 — Sleep SEP (Last Safe Abort Point)
- **Operation:** Complete SEP's boot handshake (if not already completed) and send SEP control Sleep (`cntl` opcode `0x0c`, param `2`); wait for SEP ACK / idle and mask its mailbox interrupt state (`+0x114`).
- **Verification:**
  - Confirm SEP acknowledged the sleep message and its inbox/outbox are idle.
  - Read `PMGR_PS` `SEP` (`0x380700c00`) and SEP ASC/status registers; confirm no SEP panic/fault code.
  - Stamp SEP sleep status to PMU scratchpad. **PASS:** Clean ACK received (note: SEP itself stays powered until A2M cuts rails, or gates automatically—do not force `0x380700c00` off manually if SEP hasn't acknowledged).

### Step 2.3 — Clear PMGR PS Write-Disable Locks
Without clearing these bits, writes to the protected domains silently do nothing.
- **Registers (`0x380700000` + offset):**
  - `0x380717fe0`: clear bit 12 (`SEP InvalidateHmac`)
  - `0x380717fe8`: clear bit 10 (`centauri-beta`) and bit 15 (`DISPEXT0`)
  - `0x380717fec`: clear bit 31 (`DISPEXT1`)
  - `0x380717ff0`: clear bit 28 (`SIO DMA`)
  - `0x380717ff8`: clear bit 17 (`PMP`)
  - (`0x380717fdc` bit 6 for internal `DCP` if set)
- **Verification:**
  - Read back all six registers.
  - **PASS:** Every target bit listed above reads back `0` (leave unrelated bits undisturbed).

### Step 2.4 — Quiesce GPU (If Powered/Booted)
- **Operation:** If the GPU firmware (`0x582600000`) was started, shut it down now *while PMP is still running*, so GPU can withdraw its PMP power/clock request and PMP can process it. (If iBoot left the GPU unbooted/off, skip.)
- **Verification:**
  - Confirm GPU ASC `RUN` bit is `0` and GPU power domain reads actual state `== 0`.

### Step 2.5 — PMU Boot Stage, SPMI Masking, Wake Masks, and PMGR Domain Matching
1. **Zero WDT0/WDT1 counters:** `writel(0, 0x3882b0000)` (`WD0_COUNT`), `writel(0, 0x3882b0010)` (`WD1_COUNT`).
2. **PMU sleep boot stage:** Write `0x50` to `pmu-main` (`nub-spmi0`, USID `0x0e`) register `0xf801`.
3. **Clear & park Gen-4 SPMI sources and notify enables:**
   - Clear latched peripheral source status (`+0x600..+0x61c`, write-1-to-clear) on `nub-spmi0` (`0x388714000`) and `nub-spmi-a0` (`0x388908000`).
   - Enable only the armed PMU peripheral wake source (`+0x400 = 0x4` for PMU RTC source 2 on `nub-spmi0`).
   - Write **`0x02000001`** to `SPMI4_NOTIFY_ENABLE` (`+0x420`) on **both** `nub-spmi0` (`0x388714420`) and `nub-spmi-a0` (`0x388908420`).
4. **Configure `AON_WAKE` (`0x388004000`, 9 words):**
   - Masks at `+0x08..+0x28` (**inverted: `0` = enabled/unmasked, `1` = masked**; word 8 valid bits `[11:0]`):
     - Start with all masked (`0xffffffff`, word 8 = `0xfff`).
     - Unmask (clear bits for) only the desired wake sources:
       - `152` (word 4 bit 24): `NUB.SPMI0.SW3` (PMU RTC / power button)
       - `72` (word 2 bit 8): `ATC0.USBWakeup`
       - `168` (word 5 bit 8): `SMC.CPUWakeupAP`
       - `190` (word 5 bit 30): `SMC.OutboxNotEmpty`
       - `89` (word 2 bit 25): `MTP.DOCK.CHANNELS.AP0.IRQ`
       - `108` (word 3 bit 12): `MTP.OutboxNotEmpty`
   - Clear all 9 status words at `+0x2c..+0x4c` (write `0xffffffff`).
5. **Match PMGR OS-managed power domains:**
   - Lower every currently-ON word in the following two lists **EXCEPT** the `ps_keep` words (which must stay ON with `AUTO_ENABLE` set):
     - **`ps_keep` (DO NOT lower):** SoC `0x170` (`PMS_C1PPT`), `0x178` (`SOC_RC`), `0x348` (`I2C0`), `0x358` (`I2C2`), `0x368` (`I2C4`), `0x430` (`SPI0`), `0x438` (`SPI1`), `0x448` (`SPI3`), `0x458` (`SPI5`).
     - **SoC `ps_macos_off` (`0x380700000` + offset, 54 words, excluding `ps_keep`):**
       `0xc010, 0xc008, 0xc000, 0x8020, 0x8018, 0x8010, 0x8008, 0x8000, 0x510, 0x508, 0x500, 0x4f8, 0x4f0, 0x4e8, 0x4e0, 0x4d8, 0x460, 0x458, 0x450, 0x448, 0x440, 0x438, 0x430, 0x400, 0x3f8, 0x3f0, 0x3e8, 0x3e0, 0x3d8, 0x3d0, 0x3c8, 0x3c0, 0x3a0, 0x368, 0x360, 0x358, 0x350, 0x348, 0x320, 0x310, 0x2f8, 0x2e8, 0x2e0, 0x2d8, 0x2d0, 0x2c0, 0x2a8, 0x2a0, 0x298, 0x1b0, 0x198, 0x190, 0x178, 0x170`
     - **AON `ps_aon_macos_off` (`0x388280000` + offset, 12 words):**
       `0x4180, 0x4108, 0x40f8, 0x40d8, 0x40b8, 0x4080, 0x100, 0xf8, 0xf0, 0xe8, 0xe0, 0xd8`
     - Lowering procedure: if `AUTO_ENABLE` (bit 28) is set, first clear bit 28 & flags `0x300`; then clear target `[3:0]` to `0` (with flags `0x300` written to clear sticky status) and poll until actual `[7:4] == 0`.
   - **Never write `no_ps` ADT words** (e.g., `AOP2_CPU`, `DPRX`, `MTP_*`, `DCS*`, `AMCC*`).
- **Verification:**
  - Read back Abbey `0xf801` == `0x50`.
  - Read back `0x388714420` == `0x02000001` and `0x388908420` == `0x02000001`.
  - Read back all 9 `AON_WAKE` status words (`0x38800402c..0x4c`) ANDed with `~mask`: **PASS** if `0` (no armed wake source is already firing before commit!). If non-zero, log the first pending source ID—an already-pending armed wake source will immediately abort/bounce sleep.
  - Verify every lowered word in `ps_macos_off` and `ps_aon_macos_off` reads actual `[7:4] == 0` and every `ps_keep` word still reads actual `[7:4] == 0xf`.

### Step 2.6 — Quiesce Remaining Peer Coprocessors (`ANS`, `SIO`, then `PMP`)
1. **`ANS` (NVMe, `0x4c5cc0000` / ASC base from ADT `/arm-io/ans`):**
   - If ASC `CPU_CTRL` (`+0x44`) bit 4 (`RUN`) is set: perform RTKit sleep (`IOP_PWR_STATE = 0x01` / `AP_PWR_STATE = 0x0201`), wait for ACK, then write `CPU_CTRL = 0`.
   - **Must complete BEFORE Step 2.7 (SMC final sleep).**
2. **`SIO`:** If booted, send RTKit sleep/idle and halt its ASC.
3. **`PMP` (LAST peer coprocessor! `0x380500000`, ASC `0x380e00000`, mailbox `0x380e08000`):**
   - Send RTKit sleep/idle handshake over `0x380e08000` (polled) and wait for PMP's idle ACK.
   - Disable mailbox receive and halt PMP's ASC: write `0` to `0x380e00044` (`CPU_CTRL`).
   - (Its power domain `0x380700598` is lowered in Step 3.6; do not restart PMP after this point.)
- **Verification:**
  - `ANS`: RTKit sleep ACK received; `ans_base + 0x44` bit 4 (`RUN`) reads `0`.
  - `PMP`: RTKit idle ACK received (log timeout/err code to PMU scratchpad!); `0x380e00044` bit 4 (`RUN`) reads `0`, and `0x380e00048` (`CPU_STATUS`) indicates halted/idle. **PASS:** Both ACKs succeeded and both `RUN` bits are `0`.

### Step 2.7 — Put the SMC to Sleep (LAST Coprocessor of All)
- **Operation (exact order and delays):**
  1. Write SMC key `MBSE` = `0x736c7061` (`'slpa'`, sleep arm) over endpoint `0x20`.
  2. **Delay 6 ms** (`SMC_SLEEP_ARM_MS`).
  3. Send RTKit `AP_POWER_STATE = 0x0201` (`SLEEP`, msg0 = `0x00b0000000000201`, ep `0`) to the SMC mailbox and poll until the SMC replies with `0x00b0000000000201` (ACK).
  4. **Delay 30 ms** (`SMC_SLEEP_IDLE_MS`) after the ACK arrives.
- **Verification:**
  - Verify `MBSE = 'slpa'` returned status `0`.
  - Verify the exact RTKit `0x00b0000000000201` ACK was received (and measure ACK latency in µs, typically a few ms).
  - Stamp `slpa` result, `AP_PWR_STATE` ACK boolean, and timestamps to PMU scratchpad. **PASS:** Both succeeded and the full 6 ms + 30 ms delays elapsed before entering Phase 3.

---

## Phase 3: Secondary Core Deep WFI, Late I/O Teardown & Safety Watchdog

From here on, **IRQs/FIQs/SErrors are masked (`DAIF = 0xf`)**, the **MMU and caches remain ON**, and execution is exclusively on the boot core (P0).

### Step 3.1 — Release Secondary Cores into Final Deep `WFI`
- **Operation:** (Skip if the 9 secondary cores were never booted.)
  1. Release the 9 parked secondary cores so each executes the per-core deep-`WFI` sequence (identical to Step 5.6: `S3_5_C15_C1_6 |= 0x1c000000`, timer masks, `PMCR0 = 0`, CoreSight `EDLAR`/`EDPRCR = 0`, `S3_5_C15_C6_2 |= BIT(63)|BIT(0)`, `wfi` loop).
  2. Write the 9 secondary cores' stop bits in `CPU_START_STOP` (`0x380734000`, E-cores = bits `0..5`, P1..P3 = bits `7..9`; **never set bit 6 for boot core P0**).
  3. Wait **300 µs** for all secondary cores to settle.
- **Verification:**
  - Poll secondary cores' PMGR PS registers (`ECPU_0..5`, `PCPU_1..3`) or CoreSight `EDPRSR` (`+0x314`, bit 0 `PU == 0`) via `Device-nGnRnE` mapping.
  - **PASS:** All 9 secondary cores report powered down (`PU == 0` / actual PS `== 0`), and boot core bit 6 in `0x380734000` was not set.

### Step 3.2 — Clean Resume Memory to PoC (Keep MMU/Caches ON!)
- **Operation:** Execute `dc civac` + `dsb sy` over the resume mailbox/entry pointer, saved register context, and stack/data needed on wake. **Do NOT call `mmu_disable()` or turn off caches.**
- **Verification:**
  - Read `SCTLR_EL2` (or `SCTLR_EL1` if in EL1): **PASS** if bit 0 (`M`, MMU enable) and bit 2 (`C`, D-cache enable) are both still `1`.

### Step 3.3 — Lower Remaining Extra OS-Managed Child Domains
- **Operation:** For each domain below that is currently ON (`actual != 0`), lower it (children before parents) and wait for `actual == 0`:
  - `SYS_GP_OCLA` (`0x380700518`), `SYS_ST_OCLA` (`0x380700568`)
  - `GLOBAL_AUX_CTRL0` (`0x3807001a0`), `GLOBAL_AUX_CTRL1` (`0x3807001a8`)
  - `FPWM0` (`0x380700330`), `SIO_CPU` (`0x380700328`)
  - `ATC2`/`ATC3` (`0x4f8, 0x500, 0x3e8, 0x3f0, 0x2d8, 0x508, 0x510, 0x3f8, 0x400, 0x2e0`) if ON.
- **Verification:**
  - Record a bitmask of any domain that timed out waiting for `actual == 0` into PMU scratchpad. **PASS:** Stuck bitmask `== 0`.

### Step 3.4 — Shut Down USB Gadget/Host & Lower `ATC0` Domains
- **Operation:**
  1. Quiesce the USB controller (`usb_iodev_shutdown()` in `m1n1` or host suspend in OS). *(USB proxy disconnects here if not already cut in Step 1.2.)*
  2. Lower deepest first:
     - `ATC0_USB` (`0x3882800d0`)
     - `ATC0_USB_AON` (`0x3882800c8`) (unless keeping USB asleep-in-place)
     - `ATC0_COMMON` (`0x3807002c8`)
- **Verification:**
  - Read back `0x3882800d0`, `0x3882800c8`, `0x3807002c8`, and also re-check `0x3882800c0` (`DEBUG_SWITCH`), logging all four to PMU scratchpad.
  - **PASS:** All read actual state `[7:4] == 0`.

### Step 3.5 — Gen-4 `APCIE` PHY, `pcieclkgen` PLL, `AXI_EN`, and PCIe/`ANS` Domains
- **Operation:**
  - If the shared PCIe block (`0x2f0, 0x408, 0x410, 0x520, 0x560`) is ON:
    1. **PHY off** (`CTRL = 0x48f028000`, `RUN = 0x48f028004`, `PHY_IP = 0x48f040000`):
       - `CTRL |= BIT(27)` (`UP`), delay 10 µs.
       - `PHY_IP + 0x38 &= ~GENMASK(27, 26)`; `PHY_IP + 0x8c |= GENMASK(27, 24)`; delay 5 µs.
       - `CTRL |= BIT(4)` (`RESET`), delay 1 µs.
       - `CTRL &= ~BIT(1)` (`CLK1REQ`), poll `!(CTRL & BIT(3))` (`CLK1ACK == 0`), delay 1 µs.
       - `CTRL &= ~BIT(0)` (`CLK0REQ`), poll `!(CTRL & BIT(2))` (`CLK0ACK == 0`), delay 1 µs.
       - `CTRL &= ~BIT(27)` (`UP`), delay 10 µs.
       - `RUN &= ~BIT(4)`; `RUN &= ~BIT(0)`.
    2. **`AUS5` domains off inside an `UP` window:**
       - Confirm `!(CTRL & BIT(0))` (`CLK0REQ == 0`), set `CTRL |= BIT(27)` (`UP`), delay 10 µs, lower `ST0_AUS5` (`0x380700580`) and `ST0_AUS5_AON` (`0x380700578`), clear `CTRL &= ~BIT(27)`.
    3. **`pcieclkgen` PLLs off** (`CLK = 0x48d044000`):
       - `CLK = (CLK | GENMASK(4, 3)) & ~BIT(5)`.
       - `CLK |= BIT(1)`; `CLK &= ~BIT(0)`; poll `!(CLK & BIT(31))` (`BUSY == 0`).
       - `CLK |= BIT(2)`; `CLK = (CLK & ~BIT(1)) | BIT(0)`.
    4. **Disable AXI-to-AF bridges** (`0x48e000000`):
       - `0x48e000104 &= ~BIT(0)` (`AXI_EN0`)
       - `0x48e000108 &= ~BIT(0)` (`AXI_EN1`)
  - Lower in order: `APCIE_PHY_SW` (`0x560`), `APCIE_SYS_ST` (`0x520`), `APCIE_ST` (`0x410`), `APCIE_SYS_GP` (`0x408`), `APCIE_GP` (`0x2f0`), `ANS` (`0x300`), and wait for `ANS` actual state `== 0`.
- **Verification:**
  - Verify `CLK1ACK == 0`, `CLK0ACK == 0`, `pcieclkgen` `BUSY == 0`, `AXI_EN0/1` bit 0 `== 0`, and `ANS` (`0x380700300`) actual `[7:4] == 0`.
  - Log a pass/fail bitmask to PMU scratchpad. **PASS:** No timeouts and all PCIe + `ANS` domains read actual `== 0`.

### Step 3.6 — Lower the `PMP` Power Domain
- **Operation:** Lower `PMGR_PS` `PMP` (`0x380700598`) and wait for actual state `[7:4] == 0`. Do **not** force `PMS_SRAM` (`0x3807005a0`)—let it auto-gate.
- **Verification:**
  - Read `0x380700598` (`PMP`) and `0x3807005a0` (`PMS_SRAM`), log both to PMU scratchpad.
  - **PASS:** `0x380700598` reads actual `[7:4] == 0` (typically `0x0f0f0300` / `0x...00`) and `0x3807005a0` transitions to actual `0` on its own. If `0x380700598` stays stuck at `0xf`, either Step 2.3 (`0x380717ff8` bit 17) or Step 2.6 (PMP RTKit idle + ASC halt) failed.

### Step 3.7 — Arm Short `WD2` Safety Watchdog
- **Operation:**
  1. `0x3882b802c |= 0x20` (`AON_WDT_SLEEP`, RMW).
  2. `writel(0, 0x3882b000c)` (disable `WD0`).
  3. Arm `WD2`: `writel(0, 0x3882b002c)`, `writel(0, 0x3882b0020)`, `writel(secs * 24000000, 0x3882b0028)` (use e.g. 5 s, distinct from your 20 s RTC wake alarm!), `writel(1, 0x3882b002c)`.
  4. `writel(0, 0x3882b8008)` (`AON_AP_DEADLINE`).
- **Verification:**
  - Read back `0x3882b802c` (bit 5 set), `0x3882b002c` (`== 1`), and `0x3882b0020` (non-zero/counting).
  - **Negative control test (important!):** Confirm on a clean cold boot that deliberately skipping `WFI` (spinning in a loop) causes a hardware reset at exactly `secs` seconds with Abbey `0xf803 == 0xe3` (WD2 reset). If it doesn't, your test baseline is polluted.

---

## Phase 4: Memory Subsystem & Cluster Quiesce (the "Last Mile")

### Step 4.1 — Memory Controller (`AMCC`, `SoC-NI`, `MCC`, `mem_clk`) Step-Down
- **Operation:**
  1. **AMCC plane sleep bits** (4 planes: `0x220028000`, `0x220068000`, `0x2200a8000`, `0x2200e8000`, 64-bit registers):
     - Clear paired bits `2*pair + 1` and `2*pair + 2` one bit at a time (64-bit write + 64-bit readback after each clear) in `(plane, pair)` order: `(1,0), (2,2), (1,2), (0,1), (1,3), (0,0), (1,1), (2,3), (0,3), (2,1), (0,2), (2,0)`.
     - Then sweep and clear any remaining set bits in `[8:1]` on all 4 planes.
     - *(Note: on a cold boot without XNU's MCC init, these bits may already be `0` from iBoot—skip clearing bits that already read `0`.)*
  2. **SoC-NI tables** (`0x24f010000`..`0x254010000`, stride `0x1000000`):
     - Zero the exact number of 32-bit words per table:
       - NI 0 (`0x24f010000`): **15** words (`0x00..0x38`)
       - NI 1 (`0x250010000`): **16** words (`0x00..0x3c`)
       - NI 2 (`0x251010000`): **28** words (`0x00..0x6c`)
       - NI 3 (`0x252010000`): **30** words (`0x00..0x74`)
       - NI 4 (`0x253010000`): **21** words (`0x00..0x50`)
       - NI 5 (`0x254010000`): **14** words (`0x00..0x34`)
  3. **MCC / DCS channels** (all **8** channels: `base = 0x221000580 + ch * 0x200000`, `ch = 0..7`):
     - For each channel `0..7`: step down `+0x04` (`0x221000584`, enables) one set bit at a time (`val &= val - 1` + readback until `0`).
     - In 2 passes (`pass 0`: lanes `0, 1`; `pass 1`: lanes `2, 3`), for each channel `0..7`, if `+0x08` (`0x221000588`) has `BIT(4*n)` set:
       - Write back `readl(+0x100)` (`0x221000680`) and `readl(+0x0c)` (`0x22100058c`).
       - Set strobe `+0x08 |= BIT(16 + 4*n)`, then clear lane `+0x08 &= ~BIT(4*n)`.
  4. **Memory clock:** Write `0x00030000` to `0x380038000`.
  - **Do NOT write** CPU DVFS (`0x211e20020`/`0x210e20020`) or SoC/DCS perf states (`0x380024000`/`0x380025000`).
- **Verification:**
  - Confirm all 4 AMCC `+0x28000` words have bits `[8:1] == 0`, all 8 MCC `+0x584` words `== 0`, and all 8 MCC `+0x588` lane bits (`0, 4, 8, 12`) `== 0`.
  - Log a compact pass/fail byte to PMU scratchpad. **PASS:** All zeroed without SError.

### Step 4.2 — CPM Power Gates Around `PMC_VOTER_AP = 0`
- **Operation (exact sequence):**
  1. Set `BIT(31)` on both CPM gate words (`0x3807240a0` and `0x3807240a8`, RMW) — **repeat twice**.
  2. Read `0x38270c000` (`PMC_VOTER_AP`, agent 3), write `0` to `0x38270c000`, read `0x38270c004`.
  3. Set `BIT(31)` on `0x3807240a0` and `0x3807240a8` a **third time**.
- **Verification:**
  - Read `0x3807240a0`, `0x3807240a8` (bit 31 set), and `0x38270c000` (`== 0`).
  - **Last pre-commit scratchpad digest (do this right BEFORE Step 4.3!):** Log:
    1. Any still-ON word from the quiesce set (`0x2c8, 0x2d0, 0x2d8, 0x2e0, 0x290, 0x308, 0x2b8, 0x300, 0x310, 0x298, 0x2a0, 0x408`).
    2. Whether any armed `AON_WAKE` source is already pending (`status & ~mask`).
    3. `DEBUG_SWITCH` (`0x3882800c0`) actual state.
    - **PASS:** Quiesce-still-ON mask `== 0`, pending armed wake `== 0`, `DEBUG_SWITCH == 0`.

### Step 4.3 — Request CPU Complexes Off (`GPCE0`) & Clear `CLLT` Early-Wake
> **33 ms hardware deadline starts at the `GPCE0` write!** No slow logging or delays after this point.

- **Operation:**
  1. Clear bit 0 only (RMW `& ~1`) on `0x380780000` (E complex) and `0x380780004` (P complex).
  2. Clear `CLLT` early-wakeup bits `[17:16]`: RMW `0x380768050 &= ~0x30000`.
- **Verification:**
  - Read back `0x380780000` bit 0 `== 0`, `0x380780004` bit 0 `== 0`, and `0x380768050` bits `[17:16] == 0`. (Note: bit 4 `BUSY` on `0x380780004` is expected to stay `1` until the boot core enters deep `WFI`!)

---

## Phase 5: Commit (`AON_PST_COMMIT`), Post-Commit & Boot-Core `WFI`

### Step 5.1 — Final Cache Clean of Resume Mailbox / Stack
- **Operation:** Write the wake entry physical address to the resume mailbox, run `dc civac` on the mailbox + current stack + state struct, then `dsb sy`. (MMU/caches remain **ON**.)
- **Verification:** Checked after wake—if DRAM canary survives and wake trampoline executes, the PoC clean worked.

### Step 5.2 — Trigger the A2M Reconfig Engine (`AON_PST_COMMIT`)
- **Operation:** `writel(1, 0x3882d4000); dsb sy;`
- **Verification:**
  - In normal operation, proceed immediately to Step 5.3.
  - **Diagnostic probe (optional A/B):** Reading `0x3882d003c` immediately after commit shows the A2M engine state transition; if diagnosing a WD2 hang, a temporary diagnostic probe can pause 50 ms after commit (still well inside a 5 s WD2) and stamp `0x380780000`/`0x380780004` (E/P complex `BUSY` bit 4 and `ON` bit 0) + armed wake pending into PMU scratchpad before taking `WFI`.

### Step 5.3 — Mask All AIC Interrupts
- **Operation:** Write `0xffffffff` to every AIC mask-set register starting at `0x381014400` (all mask words).
- **Verification:** Verified together with Step 5.6 (`ISR_EL1` check—if `WFI` keeps returning, an unmasked IRQ/FIQ will show up in `ISR_EL1[8:6]`).

### Step 5.4 — (Optional) Post-Commit PMU RTC Wake Alarm
- **Operation:** (You can also arm the RTC alarm cleanly before Phase 3 to avoid SPMI traffic post-commit.) If arming here over polled `nub-spmi0` (`0x388714000`, USID `0x0e`):
  1. Write 4-byte compare target (`(now_48bit >> 16) + wake_delay_s`) to `0x2008`.
  2. Write `0x00` to `0x200e` (unmask RTC alarm IRQ).
  3. Write `0x41` to `0x2000` (enable alarm & clear stale event).
  4. **Mandatory cleanup:** Drain the SPMI RX FIFO (`+0x220`) after every write, clear `+0x620 = 1`, clear `+0x600..+0x61c`, and restore `+0x400 = 0x4` and `+0x420 = 0x02000001`.
- **Verification:**
  - Post-wake/post-reset: read Abbey `0x2000` (bit 1 = alarm event fired) and `0x2008..0x200b` (matches target compare value). On a real wake, `AON_WAKE` status word 4 bit 24 (`152 = NUB.SPMI0.SW3`) is set.

### Step 5.5 — Pre-`WFI` Settle Delay
- **Operation:** Busy-wait **3 ms** (`boot_wfi_delay_ms = 3`, using `CNTPCT_EL0` / `CNTFRQ_EL0`—no timer IRQs!).
- **Verification:** Verified by checking elapsed `CNTPCT_EL0` delta (`>= 72,000` ticks at 24 MHz).

### Step 5.6 — Arm Boot-Core Deep `WFI` & Enter `WFI` Loop
- **Operation (exact order on boot core P0):**
  1. **M5 core power-down gate:** `S3_5_C15_C1_6 |= 0x1c000000` (bits `[28:26]`).
  2. **Mask timers & PMU counters:**
     - `CNTP_CTL_EL0 = 2`, `CNTV_CTL_EL0 = 2`
     - `CNTP_CTL_EL02 = 2`, `CNTV_CTL_EL02 = 2` (when in EL2/VHE)
     - `PMCR0` (`S3_1_C15_C0_0`) `= 0`; `isb`.
  3. **Clear CoreSight `EDPRCR.CORENPDRQ`** on P0's external debug window (`0x211010000`, **MUST be mapped `Device-nGnRnE` / non-posted!**):
     - `writel(0xC5ACCE55, 0x211010fb0)` (`EDLAR` unlock)
     - `writel(0, 0x211010310)` (`EDPRCR = 0`; leaving `CORENPDRQ` set causes the core to only *emulate* power-down in `WFI`, preventing the P-complex from going down!)
  4. **Arm deep-sleep `WFI`:** `S3_5_C15_C6_2 |= (1ULL << 63) | 1ULL`; `isb`.
  5. **Enter `WFI` loop:**
     ```text
     loop:
         dsb sy
         isb
         wfi
         // Only reached if WFI returned spuriously!
         // Diagnostic: if (CNTPCT - t0 > 100 ms), log ISR_EL1[8:6] + firing timer/FIQ mask to PMU scratchpad
         ack AIC
         S3_5_C15_C1_1 = 1   // clear pending fast IPI
         goto loop
     ```
- **Verification (Two-part: during failure vs on success):**
  1. **If `WFI` is spuriously waking instead of holding:** Record `t0 = CNTPCT_EL0` before the loop. If execution returns from `wfi` after `> 100 ms`, write `ISR_EL1[8:6]` (bits: `A`, `I`, `F` pending) and a bitmask of which timer/PMU/IPI status bit is firing into PMU scratchpad `0x830a..0x830c` (once).
     - **If that note appears after WD2 reset:** Your boot core never stayed asleep in `WFI` because an unmasked FIQ/IRQ/IPI/timer kept kicking it out.
     - **If that note does NOT appear, yet WD2 still fired at `+5 s`:** The boot core *did* stay in `WFI`, meaning either the core only emulated power-down (`EDPRCR` / `C1_6` / `C6_2` / `pwrgate`), or the A2M Reconfig Engine stalled polling an external domain/coprocessor (`PMP`, `DEBUG_SWITCH`, `SMC`, `ANS`, `DCP*`, etc.).
  2. **On true S2R success (with 5 s `WD2` and 20 s RTC alarm):**
     - Machine stays dark/silent for **20 s** (past the 5 s `WD2` deadline—proving `WD2` was powered off by A2M!).
     - Wakes at **~20 s** on the RTC alarm (`Abbey 0x2000` bit 1 set, `AON_WAKE` source `152` set).
     - `Abbey 0xf803` is **not** `0xe3` (WD2 reset).
     - DRAM canary (outside loader heap) survived intact and your warm-wake trampoline ran!

---

## 6. Multi-Cycle S2R Hygiene (Avoiding Failure After ~8–15 Cycles)

### 6.1 RTKit `OSLOG` (EP `8`) and `SYSLOG` (EP `2`) Counter Acknowledgments
- **Failure mode:** S2R works for the first several cycles (typically ~8–15, or even cycle 2 on MTP), then `AP_POWER_STATE = 0x0201` (`SLEEP`) times out on `SMC`, `MTP`, or `DCP`, or the firmware asserts on a subsequent cycle.
- **Hardware/firmware cause:** RTKit coprocessors emit cumulative 32-bit log-write counters on **endpoint `8` (`OSLOG`)** with `bits [63:56] == 0x02` (`OSLOG_LOG`) and `bits [31:0]` = counter. While an `OSLOG_LOG` counter (or `SYSLOG` message on **endpoint `2`**) is unacknowledged, the firmware refuses to acknowledge `AP_POWER_STATE = 0x0201`.
- **Required handling:** Echo every incoming EP `8` (`bits [63:56] == 0x02`) and EP `2` log message verbatim back to the coprocessor both during runtime and inside the polled/noirq suspend window before sending `AP_POWER_STATE = 0x0201`.
- **Verification:** Run a 20+ cycle S2R soak test; **PASS** if every `AP_POWER_STATE = 0x0201` ACK completes promptly with zero timeouts.

### 6.2 Abbey PMU Boot Stage (`0xf801`) and Failed-Boot Counter (`0xf802`)
- **On every warm wake:** Restore Abbey `0xf801` from `0x50` back to `0x30` after SMC wake (`MBSE = 'waka'`).
- **On cold boot:** Zero Abbey `0xf802` (`boot_error_count` in `[3:0]` and `panic_count` in `[7:4]`, both 4-bit `0..15` counters) so repeated unclean test boots do not trigger recoveryOS.

