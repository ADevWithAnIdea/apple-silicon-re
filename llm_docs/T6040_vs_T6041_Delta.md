# T6040 (M4 Pro) vs T6041 (M4 Max) — hardware/firmware delta

**Label:** clean-room — facts only, no implementation. Intended for adding T6040
support to gravity/bootloader and a T6040 device tree, using T6041 as the reference.

**Baseline:** macOS 26.6.2 (EmbeddedDeviceTrees-11156.160.23).

**Evidence used**

| Tag | Source |
|---|---|
| **[S]** | Unpopulated IPSW device trees for the same chassis on the same build: J614s vs J614c and J616s vs J616c. These are the cleanest SoC-only comparison, and the two pairs give identical deltas. |
| **[L]** | Live, iBoot-populated ADTs: T6040 J773s (Mac mini) and T6041 J616c (`~/gravity/adt-collection/26.6.2`). Also a redacted live T6040 J616s from adt-collection history (commit `796ece9`). It is good only for which nodes exist, because values, carveouts and segment ranges are zeroed. |
| **[2°]** | Secondary: claims from an independent implementation that we have *not* confirmed in our ADTs. Treat as hints. |

No live, unredacted ADT exists here for a T6040 laptop, or for any binned T6040 (12-core CPU or 16-core GPU).

---

## 0. Summary

T6040 is the T6041 die with part of it removed (the MIDR part name is "Brava *Chop*").
Every block that exists on T6040 sits at **the same physical address as on T6041**, uses
**the same ADT `compatible`**, and has the same register layout. The only chip-named
compatible that differs is the GPU (`gpu,t6040` vs `gpu,t6041`).

Many T6041 nodes already carry `t6040`/`t604x` compatibles (`apcie,t6040`,
`apciec,t6040`, `atc-phy,t6040`, `usb-drd,t6040`, `apple-processor-trace,t6040`,
`disp0,t604x`, …). T6040 carries the same strings, and its `arm-io`, `pmgr`, `mcc`, `clpc`,
`error-handler` and `soc-tuner` nodes say `…,t6041`.

What is **removed** on T6040:

| Removed | T6041 | T6040 |
|---|---|---|
| Memory controllers | 8 AMCC / 32 DCS channels | 4 AMCC / 16 DCS |
| P-cores (top bin) | 6 + 6 | 5 + 5 |
| GPU perf-state tables (cluster groups) | 4 | 2 |
| External display pipes | dcpext0–3 | dcpext0–2 at most (board-pruned further) |
| ProRes (`apr`) | apr0, apr1 | apr0 |
| Video encoder (`ave`) | ave0, ave1 | ave0 |
| Scaler | scaler0, scaler1 | scaler0 |

What is **different but not removed**:

- SoC PMICs.
- GPU, AVE and ACIO-PHY firmware images.
- ACIO PCI device ID.
- CPU P-state ladder length (19 vs 20).
- Some PMGR rail ladders.
- Tuning data: CLPC, PMP, error handler.

**Bootloader impact:** small. Nearly everything gravity does for T6041 is already driven
by the ADT. The T6040-specific items are in §14.

---

## 1. CPU / SMP

| | T6041 | T6040 |
|---|---|---|
| Cluster bases (E, P0, P1) | 0x210e00000, 0x211e00000, 0x212e00000 | **same** |
| `cpm-impl-reg` / `acc-impl-reg` per cluster | cluster + 0x40000 / + 0xF00000 | **same** |
| Cores (top bin) [L] | 4E + 6P + 6P = 16 | 4E + 5P + 5P = 14 |
| `/cpus p-core-count` | 12 | 10 |
| MIDR parts | 0x58 E / 0x59 P | 0x54 E / 0x55 P |
| E / P compatibles | apple,sawtooth / apple,everest | same |
| L2 per cluster | 4 MiB (E) | same |
| Spin-up / start offset, early UART (0x429200000) | — | same (gravity already groups T6040 with T6041) |

- **CPU numbering keeps the T6041 slots.** The T6040 ADT simply omits nodes:
  - `cpu9` (cpu-id 9, MPIDR 0x10105) and `cpu15` (cpu-id 15, MPIDR 0x10205) are absent.
  - All other cpu-ids, `reg` values and `enable_core` bits equal T6041's.
  - Same on J773s [L] and J616s [L].
- In gravity, SMP is indexed by `cpu-id`, and kboot prunes FDT CPU nodes whose slot is
  not alive, along with matching `cpu-map` entries and AIC affinities. So a T6040 FDT
  can carry the **full 16-slot T6041 `/cpus` + `cpu-map`** and the bootloader trims it.
  No bootloader change is needed.
  - Do **not** hard-delete core5 from the DT. Binned 12-core parts (4+4 P) will be missing
    other slots, and we have no ADT for them.
- `aic #main-cpus` is 12 on T6040 (16 on T6041), which is less than 14. Gravity doesn't
  consume it (AIC sizing comes from the hardware), so it's harmless, but don't trust
  that property for anything.

## 2. CPU frequency (cpufreq)

- **Same DVFS blocks.** Per-cluster performance controllers sit at cluster + 0x20000:
  0x210e20000, 0x211e20000, 0x212e20000.
- **Same ladder property names in `/arm-io/pmgr`:**

  | Cluster | Property |
  |---|---|
  | E | `voltage-states1-sram` |
  | P0 | `voltage-states5-sram` |
  | P1 | `voltage-states13-sram` |

  The non-`-sram` siblings use the same indices.
- **E ladder: identical.** 7 states: 1020, 1404, 1788, 2112, 2352, 2532, 2592 MHz.
- **P ladder: different length.**

  | | States | Shared lower states (MHz) | Upper states (MHz) |
  |---|---|---|---|
  | T6041 | **20** | 1260 … 3756 (12 identical states) | 3828, 3888, 3948, 3996, 4044, 4104, **4416, 4512** |
  | T6040 | **19** | same 12 | 3852, 3924, 3996, 4044, 4104, **4416, 4512** |

  - The top two (turbo) states are the same frequencies on both.
  - Voltages are fused per part and differ unit to unit. Read them; never tabulate them.
- **No register-level difference has been seen.** The same p-state request format applies
  to both. [2°] treats T6040/T6041 identically and leaves the firmware state in place.
- **Gravity status (shared with T6041, not a T6040 gap):**
  - bootloader `cpufreq.c` has no T6040/T6041 entry.
  - Linux `t6041-cpufreq.dtsi` has **20** placeholder P-OPPs (`opp-hz = 0`). Their comment
    says the bootloader fills them from the PMGR SRAM tables, but no such filler exists in
    gravity/bootloader (checked main and all branches).
- **When that filler is written, it must take the state count from the ADT.**
  - On T6040, the 20th P placeholder must be dropped (or the T6040 tree supplies 19).
  - "Last two P steps are turbo" then means levels 18–19, not 19–20.
  - The E table is unchanged.
- CLPC power and limiter constants differ (higher limits on T6041). This is data only and
  isn't consumed by gravity.

## 3. Memory controller (MCC / AMCC / DCS)

Both chips use `compatible = mcc,t6041`.

| Property | T6041 | T6040 |
|---|---|---|
| `amcc-count` | 8 | **4** |
| `amcc-enable-mask` | 0xff | **0xf** |
| `dcs-count-per-amcc` | 4 | 4 |
| `dcs-channel-enable-mask` | 0xffffffff | **0xffff** |
| `amcc-reg-idx` | 12 | 12 |
| `dcs-reg-idx` | 20 | **16** (the `reg` list is 20 entries shorter) |
| `socni-count` | 8 | 8 |
| `/chosen/lock-regs/amcc aperture-count` | 8 | **4** |
| AMCC apertures (2 MiB each) | 0x220000000, 0x222000000, … 0x22e000000 | **first four only**: 0x220000000–0x226000000 |
| `plane-count` / `plane-stride` | 4 / 0x40000 | same |
| Cache-status reg offset / mask | 0x2800 / 0x1f | same |
| `dram-base` | 0x100_0000_0000 | same |

- `active-mcc-bit-vector` on `sgx`, `isp0`, `ispRtb`, `ave0/1` and `avd0`: 0xff (T6041),
  **0xf** (T6040).
- MCC-config variant tables exist only on T6041. They are suffixed `-1c`, `-m1`, `-m2`,
  e.g. `dart-isp0 dapf-instance-0-*` and `cpu-debug-interface aft-instance-list-*`.
  T6040 has only the base table, and that base table is **byte-identical** to T6041's.
- Gravity's `mcc_init()` has no `mcc,t6041` case today, so MCC init fails on T6041 and
  would fail identically on T6040. If support is written against the ADT counts and
  indices (not a fixed 8 or a fixed DCS index), T6040 needs nothing extra.
- `sapt n-entries` and `table-address` follow installed DRAM size, not the chip.
- Error-handler `reg` and AMCC/NI metadata lists are shorter on T6040. Gravity doesn't use them.

## 4. GPU

| | T6041 | T6040 |
|---|---|---|
| `compatible` | gpu,t6041 | **gpu,t6040** |
| sgx / ASC / mailbox addresses | 0x288000000 / 0x28a600000 … | same (gravity's experimental `t6040-gpu.dtsi` already uses them) |
| `perf-state-table-count` | 4 | **2** (`perf-states2/3`, `perf-states-sram2/3` absent) |
| GPU frequency ladder (`voltage-states9-sram`) | 16 states | same frequencies |
| Per-cluster PMGR rails `voltage-states15/16(-sram)` | present | **absent** (only 9 and 14) |
| `gpu-supports-higher-mA` | absent | **present (1)** |
| Firmware UUID (`iop-gfx-nub0`) | 12977D4E-… | **5ADD620F-…**: different GPU firmware image |
| `active-mcc-bit-vector` | 0xff | 0xf |

- Gravity's generic G16+ GPU handoff sizes everything from the ADT:
  - cluster count from `perf-state-table-count`;
  - MCC mask forwarded as `apple,active-mcc-mask`;
  - firmware carveouts from the `gfx-*` properties.

  **No bootloader change.** Core count (20 vs 40) and per-chip init data are Linux-side.
  The G16S profile in gravity Linux exists and is experimental.
- Two extra `event-log-handler` interrupts on T6041 (1513, 1515) are absent on T6040.

## 5. DCP / display

**Aside from fewer instances, nothing in DCP differs.**

| | T6041 | T6040 |
|---|---|---|
| Internal `dcp` coprocessor | 0x402e00000 | same |
| `dart-dcp` / `dart-disp0` | 0x402340000 / 0x402300000 | same |
| DCP SID / disp SID / piodma SID / streams | 23 / 0 / 16 / 32 | same [2°; T6041 values L] |
| DCP firmware UUID (dcp and every dcpext) | 6CC9349E-D30B-33FB-B12B-8D6D38F9F1B3 | **same image** [L] |
| dcpext0 / 1 / 2 | 0x3a2e00000 / 0x602e00000 / 0x606e00000 | same addresses where present |
| dcpext3 + dispext3 + its DARTs (0x306e00000) | present | **absent** |
| `dp-audio0..4` | 5 | 5 |
| `display-crossbar0 ufp-count` | 8 | **6** (endpoint list still names dispext3) |

- The static DT lists dcpext3/dispext3 on T6040 too. **iBoot deletes it at boot** [S vs L].
- **Which dcpext survive depends on the board**, because iBoot prunes per board:

  | Board | Surviving display nodes | Source |
  |---|---|---|
  | J773s (Mac mini, headless) | dcpext0, 1, 2; no `dcp`/`disp0` | [L] |
  | J616s (MBP 16) | `dcp` + dcpext0, dcpext1; **no dcpext2** | [L, redacted ADT] |
  | J614s (MBP 14) | `dcp` + dcpext1, dcpext2; **no dcpext0**; HDMI on dcpext2 | [2°] |
  | T6041 J616c | `dcp` + dcpext0–3; HDMI on dcpext0 (as in gravity `t6041-hdmi.dtsi`) | [L] |

  So **a T6040 board DT cannot reuse T6041's dcpext→port assignment wholesale**. The HDMI
  pipe on J614s is a different instance.
- **Carveouts.** Gravity's T6041 display carveout table uses region-id 49, 50, 57, 94, 95
  and 157, plus dcpext pairs 73/74, 88/89, 111/112 and 119/120.
  - On T6040, 119/120 (dcpext3) never exist.
  - Same DCP firmware, so laptop T6040 should have the same internal-DCP regions.
    **Unverified**: the J773s has none of them (no panel), and the J616s ADT has its
    carveouts redacted.
- Gravity selects the display reservation tables, and the dcpext reservation, by **root
  FDT compatible `apple,t6041`** (two places in `kboot.c`). A T6040 tree needs the same
  treatment under its own root compatible.
- `vram` size, `dcp0-sac-controller` lcd entries, panel clocks and `clock-frequencies`
  indices 7 and 214 follow the panel. They're board properties, not chip properties.

## 6. ISP

- **Heap top: same.** On this firmware it's 0x2000000 (32 MiB).
  - Heap top is set by the ISP firmware layout, not the die.
  - T6040 and T6041 share the H16 ISP block, ISP compatible and OS ISP firmware.
  - Gravity already maps `T6040 … T6041` to 0x2000000, so no change is needed.
- IOVA base is 0x100_0000_0000 on both (already covered by gravity's range check).
- [S] Static `isp0` nodes are identical except `active-mcc-bit-vector` (0xf vs 0xff) and
  the T6041-only DAPF variant tables (§3).
- **Verify on the first T6040 laptop boot:** the ADT's last ISP segment must end below
  0x2000000. Gravity already checks this at runtime. Our J616s ADT has the ISP segments
  redacted.
- [2°] T6040 ISP version register reads 0x100003. The firmware requests a 0x6500000 extra
  heap (26.6.1 image). Gravity doesn't need either.
- The Mac mini (J773s) has no `isp0`. That's chassis, not chip.

## 7. Media engines

| Block | T6041 | T6040 | Notes |
|---|---|---|---|
| AVD (decode) | avd0 | avd0 | identical except MCC mask |
| AVE (encode) | ave0, ave1 | **ave0 only** | ave1 deleted by iBoot. **AVE firmware differs** (UUID D3E4190D… vs 7607E3B4…; last segment 0x12c000 vs 0x130000) |
| ProRes | apr0, apr1 | **apr0 only** | apr1 not even in the static DT. PMGR lacks `PRORES`, `PRORES-V`, `PRORES-DART`, `PRORES-SOC-VNOM`, `PRORES-SOC-VMAX` |
| Scaler | scaler0, scaler1 | **scaler0 only** | — |
| JPEG | jpeg0, jpeg1 | jpeg0, jpeg1 | same |
| ANE | ane0 | ane0 | **same firmware** (UUID C6A722AA…) |

- **Gravity hazard:** kboot reserves ASC firmware for any FDT `ave1` node and **aborts if
  the ADT has no `/arm-io/ave1`**. A T6040 tree must not contain an `ave1` node or alias.
  Absent `dcpext3` is tolerated, because dcpext reservation errors are ignored.
- DART `dart-id` numbers are compacted on T6040 (fewer DARTs, e.g. dart-scaler0 22 vs 27).
  Anything keyed on dart-id must read it from the ADT. Gravity's SPTM code already does.

## 8. PMGR / power / clocks

- **Same PMGR register layout and device table** [S][L]. The T6040 table only lacks the
  five `PRORES*` entries (§7).
  - Power-state words for absent memory channels still exist in the table: AMCC 4–7 and
    12–15, DCS 4–7 and 12–15 [2°]. **Leave them alone** (disabled).
  - Gravity's T6041 Linux PMGR description has no such domains, so nothing to change.
- **Rail ladders that differ** (beyond per-part voltages):
  - `voltage-states15/16(-sram)` exist only on T6041 (GPU cluster groups 2–3).
  - `voltage-states28`: top state is 2004 MHz on T6040 (its 4th entry repeats the 3rd)
    vs 2400 MHz on T6041.
  - `voltage-states29`: 534/801/1068/1068 MHz on T6040 vs 557/780/975/1300 MHz on T6041.
- `/arm-io clock-frequencies` has the same length (225) and the same indexing.
  - Values differ only for clocks of idle, absent or board-specific blocks:
    indices 7 and 214 (panel), and 119–121 (24 MHz on T6040).
- **PMP:** same firmware UUID (B3AD30D6…). The bandwidth-threshold sets differ:
  - T6041 has extra `*-m` variants;
  - T6040 has `ane-*-dcs-bw-*`, `dvfs-domain-afc-bin` and `afc-turbo-enable`.

  Gravity forwards these generically, so no change.

## 9. PMIC / SPMI

| | T6041 | T6040 |
|---|---|---|
| SoC-rail PMUs | chapel ×2 (USID 0xb), spitfire, portier ×5 across `nub-spmi0..4` | **abbey ×3** (USID **0xe**) on `nub-spmi0..2` |
| Main PMU (on `nub-spmi0`) | chapel @ 0xb | **abbey @ 0xe** |

- The main PMU's `info-*` register offsets are **identical**:

  | Item | Offset |
  |---|---|
  | `rtc` | 0x2002 |
  | RTC scratchpad / clock offset | 0x2100, length 6 |
  | Alarm | 0x2000 / 0x2008 |
  | IRQ mask | 0x200e |
  | Legacy scratchpad | 0xf800 |
  | Fault shadow | 0x867b, length 0x10 |
  | SOCD scratchpad | 0x8b00, length 0x1800 |

  Only the fault-name table, the fault-log location and the LPM scratch entries (abbey
  only) differ. A future PMU RTC/NVMEM node needs only the USID changed.
- USB-PD controllers (`nub-spmi-a0/a1`, sn201202x) are identical within a chassis. Gravity
  only uses these on T6041 today, so nothing to change.

## 10. USB / Type-C / ATC / USB4 / PCIe

- ATC PHY, DWC3, dpxbar, apcie and apciec: **same compatibles, addresses and tunable
  names**. The T6041 laptops already use the `t6040` strings, and gravity already handles
  `atc-phy,t6040` and `apcie,t6040`.
- ACIO (USB4 NHI) `vid-did`: **0x200e05ac** (T6040) vs **0x200f05ac** (T6041). Gravity
  matches by DT compatible, not PCI ID, so this matters only to anything that keys on the
  ID.
- ACIO-PHY coprocessor firmware differs (UUID A42150FC… vs 4D1A663B…).
- Port count, front hub, 10GbE and SD reader are chassis features.

## 11. NVMe / ANS, SIO, AOP, SEP, SMC, MTP, PMP DART

- **ANS:** same register layout (M4-style secure BAR); only board tuning differs.
- **SIO:** same firmware (AFE8C8BD…).
- **AOP:** same firmware within the compared boards; segment sizes are board-dependent.
- **SEP, SMC:** no SoC delta.
- **MTP:** present on laptops only.
- **`dart-pmp`:** has only DART + PS_PROT entries (no DAPF) on **both** chips. That's not a
  T6040 delta, and gravity already parses the `instance` list.
- **Firmware images, shared vs per-chip:**
  - Same on both: DCP, ANE, PMP, SIO, AOP.
  - Different: GPU, AVE, ACIO-PHY.

## 12. Things that look different but are board/chassis

`vram`, carveout sizes (DRAM, panel), `sapt`, `timesync`, ANS `msp-bfh-params`,
`gpio0 no-restore-gpio-pins`, `aon-ptd`, `i2c*`/`spi*` children, HPM count, MTP GPIO
function names (`function-afe-reset`, `function-stm-reset`), `product/*`.

## 13. Open questions (need a live, unredacted T6040 laptop ADT)

1. Exact dcpext set and port routing on J614s (the "no dcpext0, HDMI on dcpext2" claim is [2°]).
2. Display carveout region-ids on a T6040 laptop (expected to equal T6041's minus 119/120).
3. ISP segment end on J614s/J616s (< 0x2000000 expected).
4. Binned 12-core CPU (which cpu-id slots disappear) and 16-core GPU (perf-state tables,
   rail count).

## 14. Bootloader checklist for T6040

**Already T6040-aware in gravity:** SoC ID / early UART, MIDR table, SMP start offset, ISP
heap top / IOVA base, HV power-register guard, PCIe (`apcie,t6040`), ATC (`atc-phy,t6040`).

**Needs T6040 handling:**

- **Display reservations.** They are keyed on root compatible `apple,t6041` in two places
  in `kboot.c`. T6040's root compatible needs the same table (same DCP firmware), and the
  same opt-in for dcpext firmware reservation.

**Device-tree constraints the bootloader imposes:**

- No `ave1` node/alias (fatal reservation otherwise).
- `dcpext3`, `apr1` and `scaler1` should simply not be described.
- Keep the 16-slot CPU layout and let pruning trim it.

**Shared T6041/T6040 gaps** (fix once, for both; just don't hard-code T6041 counts):

- `mcc,t6041` MCC init: 4 vs 8 AMCC, DCS reg index 16 vs 20.
- cpufreq cluster table.
- CPU OPP filler: 19 vs 20 P-states, turbo flags on the last two.
