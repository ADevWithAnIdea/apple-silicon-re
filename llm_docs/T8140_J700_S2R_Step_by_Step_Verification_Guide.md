# A18 Pro / MacBook Neo (`t8140` / J700) Suspend-to-RAM: Step-by-Step Sequence & Verification Guide

**Target:** Apple A18 Pro (`t8140`), MacBook Neo (`J700`), macOS 26.6.2 firmware environment.  
**Scope:** Complete hardware suspend-to-RAM (S2R) entry sequence from boot prerequisites through the boot core's final `WFI`, with a concrete hardware verification check for every step.

> **Key hardware differences vs. M5 (`t8142` / J813):**
> - Primary PMU is **`pmu,baku`** (not Abbey) on **SPMI Gen 3** (`+0x00/+0x04/+0x08/+0x40/+0x80`, not Gen 4). Legacy scratchpad is at `0xf700` (boot stage **`0xf701`**), RTC is at **`0xf800..0xf80e`**, and general scratchpad is **4 KiB** (`0x8000`–`0x8fff`).
> - CPU layout is **6 cores** (4 E-cores `Sawtooth` + 2 P-cores `Everest`; boot core P0 = bit 4 in `CPU_START_STOP`).
> - Includes an **AVE video-encoder cluster** (`0x300780008`), **`pmc-dcp`** count register (`0x3028a9c14`), **3 MCC channels** (no `SoC-NI` zeroing), **`PTD`**, **3 parked clock muxes**, **DVFM parking**, **non-Gen4 `APCIE`**, and **AMCC error-enable masking** (`+0x25000`).
> - Does **not** require `S3_5_C15_C1_6[28:26]`, CoreSight `EDPRCR = 0`, `AON_WDT_SLEEP` (`0x20`), `PS_AUTO_ENABLE` boot-auto replay, `ps_wr_dis` unlocks, or lowering the `PMP` power domain (though PMP and SIO **firmware** must still be idled/stopped).

---

## 0. Persistent Diagnostics: Baku PMU Scratchpad & Watchdog Forensics

Once USB-C / `ATC0` is torn down (in Phase 1 if a debug link must be cut on the same port, or in Phase 3 otherwise), live console output stops. Use the primary Baku PMU's non-volatile scratchpad over polled `nub-spmi0` (`0x308714000`, USID `0x0e`). These bytes survive **both** a watchdog (`WD2`) reset and a real S2R warm wake.

### 0.1 Available Scratchpad Space (J700 macOS 26.6.2 ADT)
| PMU / Bus | Bank | Address Range | Size | Usage Rules |
|---|---|---|---|---|
| `pmu-main` (`pmu,baku`, `nub-spmi0`, USID `0x0e`) | Main scratchpad (`info-scrpad`) | `0x8000` – `0x8fff` | 4,096 B (`0x1000`) | Leave `0x8000`–`0x8307` (boot/PMU) and `0x8f80`–`0x8fff` (`lpm_log` `0x8f80` / `lpm_ctrl` `0x8fdc`) untouched. **`0x8308`–`0x87ff` (1,272 B)** is free. `0x8800`–`0x8eff` is `socd` (`0x700` B diagnostic crash buffer). |
| `pmu-main` (`pmu,baku`, `nub-spmi0`, USID `0x0e`) | Legacy scratchpad (`info-leg_scrpad`) | `0xf700`+ | Reserved | `0xf701` = boot stage (`0x50` for S2R, `0x30` normal), `0xf702` = panic counter, `0xf703` = reset reason. Do not use for logging. |

### 0.2 Safe Polled SPMI Gen-3 Write Protocol (`nub-spmi0` @ `0x308714000`)
`t8140`'s SPMI controllers (`nub-spmi0` at `0x308714000`, `nub-spmi-a0` at `0x308908000`) use the **Gen 1/3 register layout**:
- `SPMI_STATUS`: `+0x00` (`RX_EMPTY` = **bit 24**)
- `SPMI_CMD`: `+0x04`
- `SPMI_REPLY`: `+0x08`
- `SPMI_NOTIFY_ENABLE`: `+0x40` (reply IRQ = **bit 0**)
- `SPMI_NOTIFY_ACK`: `+0x80`

For every polled register write:
1. Save `SPMI_NOTIFY_ENABLE` (`+0x40`) and clear bit 0 (`enable & ~1`).
2. Drain any stale words from `SPMI_REPLY` (`+0x08`) while `SPMI_STATUS` (`+0x00`) bit 24 (`RX_EMPTY`) is `0`.
3. Write command word to `SPMI_CMD` (`+0x04`): `((reg16 << 16) | (1 << 15) | (usid << 8) | (0x30 | (len - 1)))`, followed by the data word(s) to `+0x04`.
4. Poll `+0x00` until bit 24 (`RX_EMPTY`) becomes `0`, then **read `+0x08` (`REPLY`)** to drain the response FIFO.
5. Write `1` to `SPMI_NOTIFY_ACK` (`+0x80`) and restore `+0x40`.

> **Timing rule:** Log freely in Phases 1–4 *before* clearing `GPCE0` (`0x300780000`/`+4`). After `GPCE0` is cleared, the A2M Reconfig Engine enforces a **~33 ms** deadline for all cores to reach deep `WFI`—keep any post-`GPCE0` scratchpad writes to a few bytes.

### 0.3 Recommended Scratchpad Layout (`0x8308`–`0x87ff`)
- `0x8308`: Magic (`0xa5`)
- `0x8309`: Last completed step ID (`0x01`..`0x6f`)
- `0x830a`..`0x830f`: Step-specific status/error flags and bitmasks
- `0x8310`..`0x87ff`: Compact binary trace records (`[step_id, sub_code, u32_val]`), read and cleared on the next boot.

---

## Boot Prerequisites (Before Suspend Begins)

### Step 0.1 — Arm Core/Cluster Power-Gate Wake Bits
- **Registers:** `PMGR_PWRGATE` base `0x300724000`:
  - `0x300724000` (E-cluster wake gate): RMW `|= BIT(31)`
  - `0x300724040` (P-cluster / boot core P0 wake gate): RMW `|= BIT(31)`
- **Verification:**
  - Read back `0x300724000` and `0x300724040`.
  - **PASS:** Bit 31 (`0x80000000`) reads back `1` in both registers.

### Step 0.2 — Arm Baku PMU RTC Wake Alarm (Before Phase 3)
On `t8140`, there is **no** post-commit SPMI RTC write—arm the Baku RTC wake alarm cleanly before Phase 3 so there is zero SPMI traffic near `AON_PST_COMMIT`.
- **Registers on `pmu-main` (`nub-spmi0`, USID `0x0e`, base `0xf800`):**
  - `0xf802..0xf807` (6 bytes, LE): 48-bit RTC counter (top 32 bits = whole seconds, `now_sec = counter >> 16`)
  - `0xf808..0xf80b` (4 bytes, LE): 32-bit alarm compare target (`now_sec + wake_delay_s`)
  - `0xf80c` (1 byte): alarm event status (**bit 0** = `0x01`, write-1-to-clear!)
  - `0xf80e` (1 byte): alarm IRQ mask (**bit 0**: `1` = masked, `0` = unmasked)
  - `0xf800` (1 byte): alarm control (**bit 6** = `0x40` = alarm armed/enabled)
- **Operation:**
  1. Mask & clear any stale alarm: write `0x01` to `0xf80e` (mask), clear `0x40` in `0xf800`, write `0x01` to `0xf80c` (ack event).
  2. Read 6-byte counter from `0xf802`, compute `target_sec = (counter >> 16) + wake_delay_s` (e.g., `+20 s`, distinct from a `5 s` `WD2`), write 4-byte `target_sec` to `0xf808`.
  3. Clear `0xf80c` (`write 0x01`), unmask `0xf80e` (`clear bit 0`), and set bit 6 (`0x40`) in `0xf800`.
- **Verification:**
  - Read back `0xf808..0xf80b` == `target_sec`, `0xf800` bit 6 == `1`, `0xf80e` bit 0 == `0`, and `0xf80c` bit 0 == `0`.
  - **PASS:** Alarm armed cleanly with no stale event latched.

---

## Phase 1: Pre-Quiesce Platform Preparation

### Step 1.1 — Arm Guard Watchdog & Power Off AVE Complex
1. **Guard `WD2` (optional for bringup):** Arm `WD2` (`0x3082b0020`..`0x2c`) with a 30–60 s timeout so hangs in Phases 1–2 recover automatically.
2. **Power down AVE video-encoder cluster (`0x300780008`):**
   - Ensure encoder domains `VENC0_SYS` (`0x300700240`) and `VENC1_SYS` (`0x300700248`) are OFF (`actual == 0`) first (the AVE cluster will not turn off while either domain is on).
   - Write `BIT(5)` (`0x20`, clears iBoot's leftover `CLUSTER_UP_DONE` flag while requesting target `0`) to `0x300780008`, and poll `0x300780008` until it reads `0` (timeout 5 ms).
- **Verification:**
  - Read `0x300700240`, `0x300700248` (actual `[7:4] == 0`), and `0x300780008` (`== 0`).
  - **PASS:** AVE cluster reads `0x00000000`.

### Step 1.2 — Check and Handle USB-C Debug Link & Port Controllers (`HPM`)
- **Hardware:** `nub-spmi-a0` at `0x308908000` (SPMI Gen-3 offsets `+0x00/+0x04/+0x08/+0x40/+0x80`); PD controllers (`SN201202x`): `hpm0` (left-rear, debug port) at USID **`0x0c`**, `hpm1` (left-front) at USID **`0x0a`**.
- **Check `DEBUG_SWITCH` first:** Read AON PMGR `0x3082800b0` (`DEBUG_SWITCH`, actual state in `bits [7:4]`).
  - If `0x3082800b0` bits `[7:4] != 0`, an active USB-C VDM debug link is holding the debug switch and debug domains ON (lowering `ATC0_*` will **not** drop it).
  - **Cutting a live debug link (MUST happen BEFORE Step 1.3 `MBSE = 'slpw'`):**
    1. On `hpm0` (USID `0x0c` over `nub-spmi-a0`): send SPMI `WAKEUP` (`0x13`), select page `0x08` (`CMD1` via `ZERO_WRITE 0x80` with `page << 8`, polling `EXT_READ(1)` at `0x00` until `(val & 0xff) == 0x08`), then `EXT_WRITE(4)` at `0x20` (`DATA`) with cold-reset command `0x64696147` (`'Gaid'`).
    2. Wait for the PD contract to drop and re-establish (poll page `0x3f` `POWER_STATUS` bit 0 = connected & bits `[3:2] == 3` PD mode, up to 1.5 s; retry up to 3 times if needed).
    3. Poll/drain the SMC outbox until quiet (prevents the SMC from recording the port reset as a cable-unplug wake event once warned!).
- **Put both port controllers into S3 (`SSPS = 3`, no `USBw` on J700):**
  For each HPM (`0x0c` and `0x0a`):
  1. SPMI `WAKEUP` (`0x13`).
  2. Select page `0x09` (`DATA1`), `EXT_WRITE(1)` at `0xa0` with `0x03` (`S3`).
  3. Select page `0x08` (`CMD1`), `EXT_WRITE(4)` at `0xa0` with `0x53505353` (`'SSPS'`).
  4. Poll page `0x08` (`CMD1`) register `0x20` (re-selecting page `0x08` before each read, 1 ms spacing, up to 100 ms) until `0x00000000`.
  5. Send SPMI `SLEEP` (`0x11`).
- **Verification:**
  - **HPM `SSPS`:** Page `0x08` reads `0x00000000` on both `hpm0` and `hpm1`.
  - **Debug switch:** Read `0x3082800b0` and log to Baku scratchpad. **PASS:** `(val >> 4) & 0xf == 0`.

### Step 1.3 — Warn the SMC (`MBSE = 'slpw'`)
- **Operation:** Over SMC (`0x30c600000`, mailbox `0x30c608000`, ep `0x20`), write 32-bit key `MBSE` = `0x736c7077` (`'slpw'`).
  - If a debug link was cut in Step 1.2, poll the SMC outbox for ~200 ms after `'slpw'` so late port messages drain.
  - On J700, `WKTP` and `pmVC` are not needed.
- **Verification:**
  - SMC returns status `0` for `MBSE = 'slpw'` with no SMC fault/crash. Log result to Baku scratchpad.

### Step 1.4 — Hold / Park Secondary CPUs
- **Operation:** (Full OS / SMP only; skip if the 5 secondary cores were never booted.) Park all 5 secondary cores (4 E-cores + P1) in a holding pen with IRQs masked so only boot core P0 mutates MMIO from here on.
- **Verification:**
  - All 5 secondary cores set their coherent "held" flag (or in a single-core harness, confirm E0..E3 and P1 PMGR PS actual state `[7:4] == 0`).

---

## Phase 2: Coprocessor Quiesce & PMGR Domain Matching

Order: `Stray check -> Displays (DISPEXT0 -> DISP) -> SEP (last abort point) -> GPU -> Wake masks & PMGR match -> Cluster-DCS ACK -> ANS / SIO / PMP -> SMC final sleep`.

### Step 2.1 — Lower Any Stray Media/GPU Domains
- **Operation:** Ensure stray domains that XNU panics on if left ON are powered down (`actual == 0`):
  - `AVD_SYS` (`0x300700270`), `VENC0_SYS` (`0x300700240`), `VENC1_SYS` (`0x300700248`), `GFX` (`0x3007001f0`), `JPG` (`0x300700230`), `ANE_SYS` (`0x300700290`), `ISP_SYS` (`0x300700268`), `PRORES` (`0x300700250`).
- **Verification:**
  - Read all 8 registers; **PASS** if every word has actual `[7:4] == 0`.

### Step 2.2 — Quiesce Display Coprocessors (`DISPEXT0`, then `DISP`)
Display goes down *before* GPU, in order: **`DISPEXT0` -> `DISP` (internal)**.
- **Hardware:**
  - `DISPEXT0`: ASC `0x416e00000`, `CPU = 0x300700328`, `FE = 0x300700320`, `SYS = 0x300700288`.
  - `DISP` (internal): ASC `0x412e00000`, mailbox `0x412e08000`, `CPU = 0x300710000`, `FE = 0x300700318`, `SYS = 0x300700280`.
  - `pmc-dcp`: `0x3028a9c14` (tracks count of active DCPs; must reach `0`).
- **Operation (for `DISPEXT0` first, then `DISP`):**
  1. Quiesce/idle its RTKit firmware (`IOP_PWR_STATE = 0x0201` / `AP_PWR_STATE = 0x0201`, drain replies).
  2. If ASC `CPU_CTRL` (`+0x44`) bit 4 (`RUN`) is set, write `0` to `+0x44` twice.
  3. Decrement `pmc-dcp` (`0x3028a9c14`): write `1` after stopping `DISPEXT0`, then `0` after stopping `DISP`.
  4. For internal `DISP` (`0x300710000`): clear `PS_AUTO_ENABLE` (bit 28) if set, then write its retention words in `PMGR_PWRGATE`:
     - `0x300724c8c = 3`
     - `0x300724cd0 = 0`
  5. Lower `CPU` -> `FE` -> `SYS` and wait for actual `[7:4] == 0`.
- **Verification:**
  - Read `0x3028a9c14` (`== 0`), both ASC `+0x44` registers (bit 4 `RUN == 0`), and all 6 PS words (`0x328, 0x320, 0x288, 0x10000, 0x318, 0x280`).
  - **PASS:** `pmc-dcp == 0`, both `RUN == 0`, and all 6 PS words read actual `[7:4] == 0` with `PS_BUSY` (bit 11) `== 0`.

### Step 2.3 — Sleep SEP (Last Safe Abort Point)
- **Hardware:** SEP at `0x282600000`, mailbox `0x282608000`, `PMGR_PS` `SEP` = `0x300700c00` (depends on `GPIO` `0x300700120` staying ON while SEP reads its mailbox!).
- **Operation:** After SEP boot handshake is complete, send SEP control Sleep (`cntl` opcode `0x0c`, param `2`) and wait for SEP ACK / idle. Do **not** power off `0x300700120` (`GPIO`) before SEP finishes, and do **not** manually lower `0x300700c00` (`SEP`).
- **Verification:**
  - Confirm SEP acknowledged the sleep message with no fault code and its mailbox is idle. Log status to Baku scratchpad.

### Step 2.4 — Quiesce GPU (If Powered/Booted)
- **Operation:** If the GPU firmware (`0x482600000`) was brought up, stop it now *while PMP is still running* so GPU can withdraw its PMP vote cleanly.
- **Verification:**
  - GPU ASC `RUN` bit `== 0` and `PMGR_PS` `GFX` (`0x3007001f0`) actual `[7:4] == 0`.

### Step 2.5 — Baku Boot Stage, SPMI Masking, Wake Masks & PMGR Domain Matching
1. **Zero WDT0/WDT1 counters:** `writel(0, 0x3082b0000)` (`WD0_COUNT`), `writel(0, 0x3082b0010)` (`WD1_COUNT`).
2. **Baku sleep boot stage:** Write **`0x50`** to `pmu-main` (`nub-spmi0`, USID `0x0e`) register **`0xf701`**.
3. **Park SPMI Gen-3 notify enables:**
   - Write **`0x02000001`** to `SPMI_NOTIFY_ENABLE` (`+0x40`) on **both** `nub-spmi0` (`0x308714040`) and `nub-spmi-a0` (`0x308908040`).
4. **Configure `AON_WAKE` (`0x308004000`, 8 words):**
   - Masks at `+0x08..+0x24` (**inverted: `0` = enabled/unmasked, `1` = masked**; word 7 valid bits `[20:0]` = `0x1fffff`):
     - Start with all masked (`0xffffffff`, word 7 = `0x1fffff`).
     - Unmask (clear bits for) only the desired wake sources:
       - `131` (word 4 bit 3): `NUB.SPMI0.SW3` (Baku PMU RTC / power button)
       - `70` (word 2 bit 6): `ATC0_PMGR_USB_WAKEUP`
       - `145` (word 4 bit 17): `SMC.CPUWakeupAP`
       - `165` (word 5 bit 5): `SMC.OutboxNotEmpty`
       - `80` (word 2 bit 16): `MTP.DOCK.CHANNELS.AP0.IRQ`
       - `99` (word 3 bit 3): `MTP.OUTBOX.N.EMPTY_IRQ`
   - Clear all 8 status words at `+0x28..+0x44` (write `0xffffffff`).
5. **Match PMGR power domains (`0x300700000` and `0x308280000`):**
   - **Raise SoC `ps_macos_on` (10 words, raise to target `0xf` with `AUTO_ENABLE` clear if not already `0xf`):**
     `0x2f0, 0x2f8, 0x358, 0x360, 0x368, 0x370, 0x378, 0x380, 0x388, 0x118`
   - **Lower SoC `ps_macos_off` (49 words, highest first, if currently ON):**
     `0x4060, 0x4058, 0x4050, 0x4048, 0x4040, 0x4038, 0x4030, 0x4028, 0x4020, 0x4018, 0x4010, 0x4008, 0x4000, 0x398, 0x390, 0x350, 0x348, 0x340, 0x338, 0x330, 0x308, 0x2e8, 0x2e0, 0x2d8, 0x2d0, 0x2c8, 0x2c0, 0x2b8, 0x2b0, 0x298, 0x290, 0x270, 0x268, 0x250, 0x248, 0x240, 0x238, 0x230, 0x1a0, 0x190, 0x188, 0x180, 0x170, 0x160, 0x158, 0x150, 0x148, 0x140, 0x108`
   - **Lower AON `ps_aon_macos_off` (4 words at `0x308280000 + off`, if ON):**
     `0x8028, 0x4140, 0x40f8, 0x80`
   - **Clear `AUTO_ENABLE` on AOP SPMI AON words (`ps_aon_macos_no_auto`):**
     `0x308284078`, `0x308284080`: RMW `val & ~(BIT(28) | 0x300)` (stays ON, auto-gating off).
6. **Acknowledge leftover `cluster-dcs` done flag:**
   - Read `0x300780010`; if bit 5 (`CLUSTER_UP_DONE`, `0x20`) is set, write the read value back to `0x300780010`.
- **Verification:**
  - Read Baku `0xf701` == `0x50`.
  - Read `0x308714040` == `0x02000001` and `0x308908040` == `0x02000001`.
  - Read all 8 `AON_WAKE` status words (`0x308004028..0x44`) ANDed with `~mask`: **PASS** if `0` (no armed wake source is already pending!).
  - Confirm all 10 `ps_macos_on` words read actual `0xf`, all 49 `ps_macos_off` + 4 `ps_aon_macos_off` words read actual `0x0`, and `0x300780010` bit 5 is `0`.

### Step 2.6 — Quiesce Remaining Peer Coprocessors (`ANS`, `SIO`, `PMP`)
Leaving `PMP` or `SIO` firmware running at commit causes a `WD2` reset ~5.5 s later!
1. **`ANS` (NVMe, ASC `0x389600000`, mailbox `0x389608000`):**
   - If ASC `CPU_CTRL` (`+0x44`) bit 4 (`RUN`) is set: send RTKit sleep (`IOP_PWR_STATE = 0x01` / `AP_PWR_STATE = 0x0201`), wait for ACK, write `0` to `+0x44`.
2. **`SIO` (DMA controller, ASC `0x385e00000`):**
   - If running: send RTKit sleep/idle handshake, wait for ACK, halt ASC (`+0x44 = 0`). (Do **not** lower `SIO_CPU` power domain—only its `AUTO_ENABLE` bit is cleared in Step 4.4.)
3. **`PMP` (LAST peer coprocessor! regs `0x300500000`, ASC `0x300e00000`, mailbox `0x300e08000`):**
   - Send RTKit sleep/idle handshake over `0x300e08000` (polled), wait for ACK, disable mailbox receive, and halt PMP's ASC (`0x300e00044 = 0`).
   - Unlike M5 (`t8142`), `t8140` leaves `PMP`'s PMGR power domain ON (only its firmware is idled/halted).
- **Verification:**
  - Confirm RTKit idle ACKs succeeded for `ANS`, `SIO` (if booted), and `PMP`.
  - Read `0x389600044`, `0x385e00044`, and `0x300e00044`: **PASS** if bit 4 (`RUN`) is `0` on all three. Log results to Baku scratchpad.

### Step 2.7 — Put the SMC to Sleep (LAST Coprocessor of All)
- **Operation (exact order and delays):**
  1. Write SMC key `MBSE` = `0x736c7061` (`'slpa'`, sleep arm) over endpoint `0x20`.
  2. **Delay 6 ms** (`SMC_SLEEP_ARM_MS`).
  3. Send RTKit `AP_POWER_STATE = 0x0201` (`SLEEP`, msg0 = `0x00b0000000000201`, ep `0`) to SMC mailbox `0x30c608000` and poll until ACK `0x00b0000000000201` returns.
  4. **Delay 30 ms** (`SMC_SLEEP_IDLE_MS`) after the ACK arrives.
- **Verification:**
  - Verify `MBSE = 'slpa'` status == `0`, RTKit `0x00b0000000000201` ACK received, and both delays (6 ms + 30 ms) completed. Log status to Baku scratchpad.

---

## Phase 3: Secondary Stop Bits, Late I/O Teardown, `PS_UNLATCH` & `WD2`

From here on, **IRQs/FIQs/SErrors are masked (`DAIF = 0xf`)**, the **MMU and caches remain ON**, and execution is on boot core P0.

### Step 3.1 — Write Secondary Cores' Stop Bits in `CPU_START_STOP`
- **Operation:** (Full OS / SMP only; skip if the 5 secondaries were never started.)
  - Write the stop bits for the 5 parked secondary cores in `CPU_START_STOP` (`0x300734000`, E0..E3 = bits `0..3`, P1 = bit `5`; **never set bit 4 for boot core P0**).
  - Note: Unlike M5 (`t8142`), on `t8140` the parked secondaries remain held until Step 5.4 (right after `AON_PST_COMMIT = 1` + AIC mask), when they are released into deep `WFI`.
- **Verification:**
  - Read `0x300734000` and verify boot core bit 4 is `0`.

### Step 3.2 — Shut Down USB & Lower `ATC0` Domains
- **Operation:**
  1. Quiesce the USB controller (`usb_iodev_shutdown()` or host suspend). *(USB proxy disconnects here if not already cut in Step 1.2.)*
  2. Lower deepest first (all in SoC PMGR `0x300700000` on `t8140`!):
     - `ATC0_USB` (`0x3007003f0`)
     - `ATC0_COMMON` (`0x3007003e8`)
     - `ATC0_USB_AON` (`0x3007003e0`) (unless keeping USB asleep-in-place)
- **Verification:**
  - Read back `0x3007003f0`, `0x3007003e8`, `0x3007003e0`, and re-check `0x3082800b0` (`DEBUG_SWITCH`), logging all four to Baku scratchpad.
  - **PASS:** All read actual `[7:4] == 0`.

### Step 3.3 — Non-Gen4 `APCIE` PHY, `clkgen`, `AXI_EN`, and PCIe/`ANS` Domains
- **Hardware (`t8140` `pcie0`):**
  - `phy-block`: `0x397000000` (`PHY_CTRL` = `+0x8000`, `PHY_RUN` = `+0x8004`)
  - `clkgen`: `0x395044000` (`CLK_CTRL` = `+0x0`)
  - `axi2af`: `0x396000000` (`AXI_EN0` = `+0x104`, `AXI_EN1` = `+0x108`)
- **Operation (critical auto-PM rule: clear `AUTO_ENABLE` and wait ON before MMIO!):**
  1. On `APCIE_SYS_ST` (`0x3007003a0`), `APCIE_SYS_GP` (`0x3007002a0`), and `APCIE_PHY_SW` (`0x3007003c0`): if `AUTO_ENABLE` (bit 28) is set, clear bit 28 & flags `0x300` and poll until actual `[7:4] == target` (prevents an auto-gated domain from faulting mid-MMIO or latching `PS_BUSY` when lowered!).
  2. **PHY off** (if `APCIE_PHY_SW` and `APCIE_SYS_ST` are ON):
     - `CTRL` (`0x397008000`) `|= BIT(4)` (`RESET`)
     - `CTRL &= ~BIT(1)` (`CLK1REQ`), poll `!(CTRL & BIT(3))` (`CLK1ACK == 0`)
     - `CTRL &= ~BIT(0)` (`CLK0REQ`), poll `!(CTRL & BIT(2))` (`CLK0ACK == 0`)
     - `CTRL &= ~BIT(27)` (`UP`)
     - `RUN` (`0x397008004`) `&= ~BIT(4)`; `RUN &= ~BIT(0)`
  3. Lower `APCIE_PHY_SW` (`0x3007003c0`).
  4. **`clkgen` off** (if `APCIE_SYS_ST` is ON, `CLK = 0x395044000`):
     - `CLK &= ~BIT(5)` (`RUN`)
     - `CLK |= BIT(1)` (`OFF`), poll `!(CLK & BIT(31))` (`BUSY == 0`)
     - `CLK |= BIT(2)` (`OFF2`)
  5. Lower `APCIE_SYS_ST` (`0x3007003a0`), then `APCIE_ST` (`0x300700310`).
  6. **Disable AXI-to-AF bridges** (if `APCIE_SYS_GP` is ON):
     - `0x396000104 &= ~BIT(0)` (`AXI_EN0`)
     - `0x396000108 &= ~BIT(0)` (`AXI_EN1`) *(lowering `APCIE_SYS_GP` with these set latches a receive link error in SoC NI 1!)*
  7. Lower `APCIE_SYS_GP` (`0x3007002a0`), `APCIE_GP` (`0x300700258`), and `ANS` (`0x300700278`), and wait for `ANS` actual `[7:4] == 0`.
- **Verification:**
  - Verify `CLK1ACK == 0`, `CLK0ACK == 0`, `clkgen` `BUSY == 0`, `AXI_EN0/1` bit 0 `== 0`, and `ANS` (`0x300700278`) actual `[7:4] == 0`. Log pass/fail bitmask to Baku scratchpad.

### Step 3.4 — Arm Short `WD2` Safety Watchdog
- **Operation (`t8140` does NOT write `AON_WDT_SLEEP`):**
  1. Disable `WD0`: `writel(0, 0x3082b000c)`.
  2. Arm `WD2`: `writel(0, 0x3082b002c)`, `writel(0, 0x3082b0020)`, `writel(secs * 24000000, 0x3082b0028)` (e.g., 5 s), `writel(1, 0x3082b002c)`.
  3. Clear `AON_AP_DEADLINE`: `writel(0, 0x3082b8008)`.
- **Verification:**
  - Read `0x3082b002c == 1` and verify `0x3082b0020` is counting at 24 MHz.
  - **Negative control test:** Confirm on a clean cold boot that spinning without `WFI` resets the SoC at `secs` seconds with Baku `0xf703` showing a WD2 reset.

### Step 3.5 — Poll `ps_still_on` & Clear Latched `PS_BUSY` (`PS_UNLATCH`)
1. **Wait for `ps_still_on` domains (10 words at `0x300700000 + off`) to reach actual `== 0`:**
   `0x3e8` (`ATC0_COMMON`), `0x280` (`DISP_SYS`), `0x288` (`DISPEXT0_SYS`), `0x278` (`ANS`), `0x270` (`AVD_SYS`), `0x240` (`VENC0_SYS`), `0x248` (`VENC1_SYS`), `0x1f0` (`GFX`), `0x230` (`JPG`), `0x2a0` (`APCIE_SYS_GP`).
2. **Unlatch any stuck `PS_BUSY` (bit 11) on `M2A_1B`'s 41 polled PS words:**
   - Offsets (`0x300700000 + off`):
     `0xc008, 0xc010, 0xc000, 0x290, 0x270, 0x8038, 0x8030, 0x8048, 0x8040, 0x8028, 0x248, 0x8010, 0x8008, 0x8020, 0x8018, 0x8000, 0x240, 0x4038, 0x4030, 0x4028, 0x4040, 0x4060, 0x4058, 0x4050, 0x4048, 0x4018, 0x4010, 0x4008, 0x4000, 0x268, 0x1f0, 0x298, 0x238, 0x3b8, 0x3b0, 0x328, 0x288, 0x308, 0x3a0, 0x2a0, 0x278`
   - For any word that has `actual == 0`, `target == 0`, and `PS_BUSY` (`BIT(11)`) still set after 1 ms:
     - Write `off = val & ~(BIT(28) | 0x300 | BIT(11) | BIT(12) | DEV_DISABLE)` ORed with `PS_UNLATCH` (`BIT(12)`).
     - Poll until `!(val & BIT(11))`, then write `off` (clearing `BIT(12)`).
- **Verification:**
  - Log count of any `ps_still_on` word still non-zero and any `ps_engine_polled` word whose `BIT(11)` stayed stuck after unlatching to Baku scratchpad.
  - **PASS:** Both counts `== 0`.

---

## Phase 4: Perf States, Memory, Clusters & Clocks (the "Last Mile")

### Step 4.1 — Step Down SoC Perf State, PMC Voters, DCS Perf State & 3 MCC Channels
1. **SoC perf state (`0x300058000`):**
   - Check if `((val & (BIT(31) | GENMASK(11, 8))) == (3 << 8))`. If not, write `3` to `0x300058000` and poll until not busy (`BIT(31) == 0`) and state `[11:8] == 3`.
2. **All 4 PMC voters & DCS perf state (`0x302800000`, `0x30005c000`):**
   - For `agent = 0..3`: if `readl(0x302800000 + agent * 0x4000) != 0`, write `0`.
   - Poll `DCS` (`0x30005c000`) until not busy (`BIT(31) == 0`) and state `[11:8] == 4`.
   - If it did not land at `4` on its own: read current state `[11:8]`; if `> 6`, write `6` and poll settled at `6`; if `> 4`, write `4` and poll settled at `4`.
3. **MCC step-down (all 3 channels: `base = 0x220400580, 0x220600580, 0x220800580`):**
   - For each channel `0..2`: step down `+0x04` (`MCC_ENABLES`) one set bit at a time (`val &= val - 1` + readback until `0`).
   - In 2 passes (`pass 0`: lanes `0, 1`; `pass 1`: lanes `2, 3`), for each channel `0..2` and lane `n`:
     - Write back `readl(+0x0c)` (`MCC_LANES_MASK`).
     - Strobe `+0x08 |= BIT(16 + 4*n)`, then clear `+0x08 &= ~BIT(4*n)`.
- **Verification:**
  - Read `0x300058000` (`[11:8] == 3, bit 31 == 0`), `0x30005c000` (`[11:8] == 4, bit 31 == 0`), and all 3 MCC `+0x04` (`== 0`).
  - Log a compact pass/fail byte to Baku scratchpad. **PASS:** SoC == 3, DCS == 4 (the A2M engine's very first step polls DCS == 4 and stalls until WD2 if it isn't!), all 3 MCC enables == 0.

### Step 4.2 — CPM Power Gates, `PTD`, and `PMC_VOTER_0`
- **Operation (exact sequence):**
  1. Write `BIT(31)` (`0x80000000`) to `0x300724060` (`pwrgate_cpm[0]`) and `0x300724068` (`pwrgate_cpm[1]`) — **repeat twice**.
  2. Zero both 64-bit `PTD` words: `writeq(0, 0x3003d0bc8)` (`PTD_A`) and `writeq(0, 0x3003d0bd0)` (`PTD_B`).
  3. **Twice in a row:** `readl(0x302800000)` -> `writel(0, 0x302800000)` -> `readl(0x302800004)`.
  4. Write `BIT(31)` to `0x300724060` and `0x300724068` a **third time**.
- **Verification:**
  - Read `0x300724060`, `0x300724068` (bit 31 set), `0x302800000` (`== 0`).
  - **Last pre-commit scratchpad digest (do this right BEFORE Step 4.3!):** Log `DEBUG_SWITCH` (`0x3082800b0`), armed `AON_WAKE` pending (`status & ~mask`), and `DCS` state (`0x30005c000`). **PASS:** `DEBUG_SWITCH == 0`, pending armed wake `== 0`, `DCS == 4`.

### Step 4.3 — Drop Clusters (`AVE`, `E`, `P`)
> **33 ms hardware deadline starts when E/P clusters are cleared!** No slow logging or delays after this point.

- **Operation:**
  1. Write `0` to `0x300780008` (`CLUSTER_AVE`) and poll until `0` (timeout 5 ms).
  2. Write `0` to `0x300780000` (E complex) and `0x300780004` (P complex).
- **Verification:**
  - `0x300780008 == 0`; `0x300780000` and `0x300780004` bit 0 == `0`.

### Step 4.4 — `SIO_CPU` Auto-Disable, Clock Mux Park, `CLLT`, `DVFM` Park & `AMCC` Error Mask
- **Operation (exact order):**
  1. **`SIO_CPU`:** RMW `0x3007002a8 &= ~BIT(28)` (clear `PS_AUTO_ENABLE`).
  2. **Park 3 clock muxes (`clk-mux` base `0x300040034`):**
     - Write `0x80100000` in order: `0x300040038` (`+0x4`), `0x30004003c` (`+0x8`), `0x300040034` (`+0x0`).
  3. **Clear `CLLT` (`0x300768000`):**
     - `+0x30 &= ~0xff`
     - `+0x34 &= ~0xff`
     - `+0x3c &= ~0x30000` (bits `[17:16]`)
  4. **Park `DVFM` (`dvfm-e` = `0x210e70000`, `dvfm-p` = `0x211e70000`, 64-bit registers):**
     - Write `0` to `0x210e70178` (`E DVFM_CTL`) and `0x211e70178` (`P DVFM_CTL`).
     - Clear `BIT(63)` (`DVFM_ENABLE`) on `+0x140` (E then P), then `+0x160` (E then P).
     - Clear `BIT(63)` on E `+0x190`, E `+0x198`, then P `+0x190`, P `+0x198`.
  5. **Mask `AMCC` error enables (mandatory! Any pending enabled error bounces sleep within 20 ms):**
     - Across all 4 planes (`base = 0x220025000, 0x220065000, 0x2200a5000, 0x2200e5000`):
       - `base + 0x0 &= ~BIT(25)` (`DSID_AGE_OUT`)
       - `base + 0x8 &= ~BIT(8)` (`UNEXP_RT_HIT`)
- **Verification:**
  - Read back `0x3007002a8` bit 28 == `0`, `CLLT` cleared bits == `0`, `DVFM` `+0x178 == 0` and bit 63 == `0` on all 8 words, and all 4 `AMCC` planes have bit 25 (`+0x0`) and bit 8 (`+0x8`) == `0`. (If debugging an instant 20 ms bounce, double-check step 5 first!)

---

## Phase 5: Commit (`AON_PST_COMMIT`), AIC Mask & Deep `WFI`

### Step 5.1 — Final Cache Clean of Resume Mailbox
- **Operation:** Write the resume entry physical address to the resume mailbox, run `dc civac` on the mailbox (and any wake-read stack/state), then `dsb sy`. **Keep MMU and caches ON** (`SCTLR_EL2` / `SCTLR_EL1` bits `M` and `C` remain `1`).
- **Verification:** Verified on warm wake (DRAM canary intact + resume stub entered).

### Step 5.2 — Trigger the A2M Reconfig Engine (`AON_PST_COMMIT`)
- **Operation:** `writel(1, 0x3082d4000); dsb sy;`
- **Verification:** Proceed immediately to Step 5.3 (stay well inside the 33 ms window).

### Step 5.3 — Mask All AIC Interrupts
- **Operation:** Write `0xffffffff` to every AIC3 mask-set word starting at `0x301014400` so no pending IRQ can break a core out of `WFI`.
- **Verification:** Verified via the `WFI` return diagnostic in Step 5.5 (`ISR_EL1[8:6]`).

### Step 5.4 — Release Parked Secondary Cores into Deep `WFI`
- **Operation:** (Full OS / SMP only; skip if secondaries were never booted.) Release the 5 parked secondary cores so each masks `CNTP_CTL_EL0` / `CNTV_CTL_EL0` (`= 2`), sets `S3_5_C15_C6_2 |= BIT(63) | BIT(0)`, and enters its `wfi` loop.
- **Verification:** Secondary cores do not touch shared memory after release; E-cluster (`0x300780000`) powers down cleanly.

### Step 5.5 — Arm Boot-Core Deep `WFI` & Enter `WFI` Loop
- **Operation (on boot core P0):**
  1. Mask arch timers: `CNTP_CTL_EL0 = 2`, `CNTV_CTL_EL0 = 2`.
  2. Arm deep-sleep `WFI`: `S3_5_C15_C6_2 |= (1ULL << 63) | 1ULL`; `isb`.
     *(No `S3_5_C15_C1_6` or CoreSight `EDPRCR` writes are required on `t8140`.)*
  3. Enter the `WFI` loop:
     ```text
     loop:
         dsb sy
         isb
         wfi
         // Only reached on spurious wakeup!
         // Diagnostic: if (CNTPCT - t0 > 100 ms), log ISR_EL1[8:6] to Baku scratchpad 0x830a once
         ack AIC
         S3_5_C15_C1_1 = 1   // clear pending fast IPI
         goto loop
     ```
- **Verification (Failure vs. Success):**
  1. **If `WFI` keeps returning:** Record `t0 = CNTPCT_EL0` before the loop; if it returns after `> 100 ms`, stamp `ISR_EL1[8:6]` (`A`/`I`/`F` pending) to Baku scratchpad `0x830a` once.
     - **If stamped after reset:** An unmasked timer/IRQ/FIQ/IPI kept pulling P0 out of `WFI`.
     - **If NOT stamped, yet `WD2` reset at `+5 s`:** P0 held `WFI`, so the A2M engine stalled on a domain, `DCS != 4`, `PMP`/`SIO` firmware still running, `DEBUG_SWITCH != 0`, or an unlatched `PS_BUSY` word.
  2. **If sleep bounces almost immediately (~20 ms–200 ms):** Check `AON_WAKE` status (`0x308004028..0x44`) on reconnect, confirm `AMCC` error enables (`+0x25000` bit 25 & `+0x25008` bit 8) were masked across all 4 planes, and confirm no SMC/HPM port-reset event was left un-drained before `MBSE = 'slpw'`.
  3. **On true S2R success (with 5 s `WD2` and 20 s Baku RTC alarm):**
     - Machine stays dark/silent past the 5 s `WD2` deadline and wakes cleanly at **~20 s**.
     - `Baku 0xf80c` bit 0 is `1` (RTC alarm fired) and `AON_WAKE` status word 4 bit 3 (`131 = NUB.SPMI0.SW3`) is set.
     - `Baku 0xf703` is **not** a `WD2` reset.
     - DRAM canary survived intact and your warm-wake trampoline ran.

---

## 6. Multi-Cycle S2R Hygiene (Avoiding Failure After ~8–15 Cycles)

Getting one S2R cycle to work does not guarantee repeated cycles will hold. Three housekeeping rules prevent progressive multi-cycle failures:

### 6.1 RTKit `OSLOG` (EP `8`) and `SYSLOG` (EP `2`) Counter Acknowledgments
- **Failure mode:** S2R succeeds for the first ~8–15 cycles, then `AP_POWER_STATE = 0x0201` (`SLEEP`) suddenly times out on `SMC`, `MTP`, or `DCP` (or the coprocessor asserts on the next cycle).
- **Hardware/firmware cause:** RTKit coprocessors track log writes with a cumulative 32-bit counter and periodically send a message on **RTKit endpoint `8` (`OSLOG`)** with `bits [63:56] == 0x02` (`OSLOG_LOG`) and `bits [31:0]` carrying the write counter. The firmware holds further notifications and **refuses to acknowledge `AP_POWER_STATE = 0x0201`** until the AP echoes that exact 64-bit message back on endpoint `8`. The same blocking behavior applies to unacknowledged `SYSLOG` messages on **endpoint `2`**.
- **Required handling:**
  1. During normal runtime, whenever any RTKit coprocessor sends an EP `8` message with `bits [63:56] == 0x02`, immediately echo the **exact same 64-bit `msg0`** back on EP `8` (even if log buffers are unused or unmapped).
  2. During the polled/noirq suspend window right before `AP_POWER_STATE = 0x0201`, drain and echo any incoming EP `8` (`OSLOG_LOG`) or EP `2` (`SYSLOG`) messages immediately—never defer their echoes until after wake.
- **Verification:** Run a 20+ cycle S2R soak test while logging echoed EP `8` messages; **PASS** if every `AP_POWER_STATE = 0x0201` ACK completes in `< 5 ms` with zero timeouts across all cycles.

### 6.2 Baku PMU Boot Stage (`0xf701`) and Failed-Boot Counter (`0xf702`)
- **On every warm wake:** Restore Baku `0xf701` (`info-leg_scrpad + 1`) from `0x50` (asleep) back to `0x30` (OS running) after SMC wake (`MBSE = 'waka'`), so a subsequent crash or hard power-off is not misclassified by iBoot.
- **On cold boot:** Zero Baku `0xf702` (`info-leg_scrpad + 2`, which holds two 4-bit `0..15` counters: `boot_error_count` in `[3:0]` and `panic_count` in `[7:4]`). Warm S2R wakes bypass iBoot and do not increment `0xf702`, but repeated unclean test boots without zeroing it will eventually drop the machine into recoveryOS.

