# Unhandled S2R ADT Signals and `T8140` Quirks

High-level clean-room reference covering:
1. S2R-relevant Apple Device Tree (ADT) properties that Graviton does **not** yet parse, and
2. Which S2R behaviors are genuinely unique to `T8140` (A18 Pro) versus normal M4 → M5 generational shifts.

---

## 1. Unhandled ADT Signals Affecting S2R

### Power Manager & Power Controller (`/arm-io/pmgr`, `/arm-io/pmgr-child`)

| ADT Property / Node | What It Signals for S2R |
| :--- | :--- |
| `compatible` (`pmgr2,*`) & `/arm-io/pmgr-child` | Signals 2nd-gen PMGR (`M6`), where register banks move under `/arm-io/pmgr-child` with redesigned complex sequencing. |
| `pmc` | Indicates presence of the central Power Management Controller (PMC) voter block (`M4`+, `A18 Pro`). Absent on `M1`–`M3`, which step performance states directly in PMGR without PMC voters. |
| `voter-rail-data` & `voter-agent` | Defines the number and identity of PMC voltage/performance rails (e.g., 3 rails `DCS`/`SOC`/`DISP` on base `M4` and `M5` vs. 4 rails on `M4 Pro/Max`, `M5 Pro/Max`, and `T8140`) and participating voter agents. |
| `soc-clusters` & `cluster-agent` | Lists which clusters occupy `GPCE0` power-gate slots and require PMC cluster handshakes. Base `M4`/`M5` list only the 2 CPU clusters (`EACC`, `PACC0`); multi-cluster Pro/Max and `T8140` add extra clusters (`PACC1`, `DISP_*`, or `AVE`/`DCS`), shifting or repurposing `GPCE0` slots. |
| `pwrgateretention-workaround` | Signals silicon requiring explicit power-gate retention writes before lowering affected display/domain power states (`M4 Pro/Max`, `T8140`). |
| `retention_config_ff` & `retention_config_mem` | Replaces the hardcoded retention workaround on `M5`+, declaring per-domain flip-flop and memory retention values directly in the ADT. |
| `dcs-perf-state-hacks` | Signals memory-controller (`DCS`) performance-state transition quirks during suspend/quiesce (`T8140`). |
| `axi2af-hack` | Signals an AXI-to-fabric link-teardown workaround checked during sleep entry (`M4` family and `T8140`; removed on `M5`+). |
| `ap-wake-sources` | Defines the valid Always-On wake interrupt mask words. |
| `bridge-reg-index` & `device-bridges` | Signals the trailing fabric-bridge MMIO windows on `M1`–`M3 Pro` that require tunable re-application on domain power-up (removed starting on `M3 Max`+). |

### Board, PMU, GPIO, CPU Topology & Next-Gen Coprocessor Deltas

| ADT Property / Node | What It Signals for S2R |
| :--- | :--- |
| `/arm-io/nub-spmi0/pmu-*` (or `spmi-*`) `compatible` | Identifies the main PMU family (`Baku` vs. `Abbey` vs. earlier PMUs), determining boot-stage scratchpad addressing, RTC alarm handling, and whether an explicit PMU suspend command is required (`M1`–`M3`). |
| `/arm-io/nub-spmi-a1`..`a2` & `hpm*` (`usbc,sn201202x,spmi`) | Reveals additional SPMI USB-C PD controller buses beyond `nub-spmi-a0` on 4-port laptops (`a1`) and Ultra desktops (`a2`) that must be parked into S3 and re-armed for wake. |
| `/arm-io/apcie*/pci-bridge0` `function-perst` | Identifies the board's PCIe `PERST#` GPIO pin (held across warm-wake GPIO restore; distinct from `function-reset`). |
| `/arm-io/gpio0` `no-restore-gpio-pins` | Lists board-specific non-AON GPIO pins that must be skipped during warm-wake register restore. |
| `/cpus/cpuN` `cluster-id` & `cluster-type` | Identifies CPU cluster layout and core classes (`E`, `M`, `P`) needed for multi-cluster parking and `MPIDR_EL1` core-ID matching without hardcoded chip-ID checks. |
| `iop,ascwrap-v8` & `dart,gen3` (`M6`) | Signals `M6`-generation channelized `reg[2]` coprocessor mailboxes and Gen-3 SEP IOMMU TLB invalidation. |

---

## 2. Genuine `T8140` (A18 Pro) S2R Quirks

When comparing `T8140` against `M5` (`T8142`), many apparent differences are **not** `T8140` quirks — they are normal **M4 → M5 generational changes** where `T8140` uses M4-era peripherals:
- **Generational (shared by M4 and `T8140`, changed on M5):** `PMC v1` (including the per-rail channel state table removed in M5's `PMC v2`), `wdt-version = 2` (vs. `3` on M5), `SPMI Gen-3` (vs. `Gen-4`), and pre-`ST0_AUS5` Gen-4 APCIE PHY/RC layout.
- **Shared errata (not `T8140`-only):** The internal display power-gate retention workaround (`pwrgateretention-workaround`) is also shared with `M4 Pro/Max` (later generalized into `retention_config_*` on `M5`+).

The behaviors below are **genuinely specific to `T8140`** (stemming from its mobile SoC lineage):

1. **Five-cluster `GPCE0` layout including `AVE`:**
   Unlike base `M4` and `M5` (2 `soc-clusters`: `EACC`, `PACC0`), `T8140` places **5** clusters in `GPCE0` (`EACC`, `PACC`, `AVE`, `DISP`, `DCS`). The slot used for `GPCE0` engine initialization on base `M4`/`M5` instead controls `AVE` on `T8140`, so `T8140` must skip that engine-init write and explicitly manage/restore `AVE` across S2R.
2. **Fourth PMC voter rail (`AVE`) and dual-agent PMC quiesce:**
   `T8140` adds a 4th `AVE` rail to `PMC v1` (4 rail entries instead of base `M4`'s 3) and requires quiescing two voter agents plus static voter interfaces on suspend, whereas `M4` and `M5` base/Pro/Max use a single-agent AP quiesce (or `PMC v2` state transitions).
3. **`PS_PMP` stays powered on across S2R:**
   `T8140` quiesces and halts the PMP coprocessor firmware over its mailbox IPC, but leaves the PMP power domain powered on rather than lowering `PS_PMP` as `M5` does. Combined with 4-rail `PMC v1`, this requires explicitly pulsing and stepping down the PMC voter and rail-channel registers from the AP.
4. **Mobile PMU & USB-C HPM pairing:**
   `T8140` pairs a mobile-class PMU (`Baku`, with its own boot-stage/scratchpad layout and no Mac-style SMC `pmVC` handshake) and `ACE2`-class HPMs, whereas even `M4` already moved to `Abbey` + `ACE3` like `M5`.
5. **`DCS` transition & `PS_BUSY` unlatch quirks:**
   `T8140` carries `dcs-perf-state-hacks` and requires explicit `PS_BUSY` unlatching on polled power-state registers if a lowered domain latches busy before the sleep commit sequence.
6. **Extra `PMGR_PWRGATE` retention pairs in live traces:**
   Beyond the single display retention pair declared by `pwrgateretention-workaround`, the 6 additional retention register pairs seen on `T8140` reflect dynamic per-domain retention teardowns specific to `T8140`'s active media/peripheral domains rather than an M4 → M5 generational difference.
