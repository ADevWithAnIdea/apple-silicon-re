# PMGR ADT `reg` Index Map (All Apple Silicon Mac SoCs)

Clean-room 1:1 mapping from `/arm-io/pmgr` (and `/arm-io/pmgr-child` on M6) ADT `reg[i]` index to hardware sub-block across every Apple Silicon Mac SoC at the pinned reference firmware versions.

## Graviton Naming Quick Reference

| Name in Tables | Hardware Block / Graviton Role |
| :--- | :--- |
| `pmgr_soc` / `pmgr_soc_ps` | SoC PMGR base (`pmgr_soc_base`) / power-state registers (`PS`) |
| `pmgr_aon` | Always-On (AON/mini) PMGR base (`pmgr_aon_base`) |
| `pwrgate` | SoC power-gate control (`pwrgate_base`) |
| `gpce` | CPU/cluster power-gate control (`gpce_base`) |
| `clkgen_soc` | SoC clock generator top (contains `clk_mux_base`, `soc_perf_reg`, `dcs_perf_reg`) |
| `clkgen_aon` | Always-On clock generator top (`ClkGenAON`) |
| `aon_wake_ctrl` | AON global AP controls (contains `aon_wake_mask_base` / `aon_wake_sts_base`) |
| `aon_pst` | AON power-state transition block (contains `aon_pst_commit`) |
| `dvfm_e` / `dvfm_p` (`dvfm_p0`, `dvfm_p1`, `dvfm_m0`, `dvfm_m1`) | Per-cluster CPU DVFM controller (`dvfm_e_base`, `dvfm_p_base`, etc.) |
| `pmc` | Power Management Controller (`pmc_voter_*`, `pmc_ch_base`, etc.) |
| `eacc_*` / `pacc_*` / `macc_*` / `*cpm_*` / `*cpuN_impl` | Per-cluster / per-core ACC power-control, debug, and implementation registers |
| `soc_tvm` / `soc_volman` / `soc_cllt` / `soc_pst` / `soc_dpe` / `soc_devc` | SoC thermal/voltage monitor, voltage manager, CLLT, power-state transition, DPE, and device control |
| `agx_*` / `ane*` / `dockfifo` / `pts_ptd` | GPU (`AGX`) PMGR/DVFM/clkgen, Neural Engine (`ANE`) clkgen/DPE, AON dock FIFO, PTS/PTD telemetry |

## Pinned Firmware Coverage

| Firmware Version | SoCs Covered |
| :--- | :--- |
| **Firmware 13.5 (`22G74`)** | `T8103` (M1), `T6000` (M1 Pro), `T6001`/`T6002` (M1 Max/Ultra), `T8112` (M2), `T6020` (M2 Pro), `T6021`/`T6022` (M2 Max/Ultra) |
| **Firmware 14.8.3 (`23J220`)** | `T8122` (M3), `T6030` (M3 Pro), `T6031`/`T6034` (M3 Max) |
| **Firmware 26.6.2 (`25G83`)** | `T8132` (M4), `T6040`/`T6041` (M4 Pro/Max), `T8140` (A18 Pro / MacBook Neo), `T8142` (M5) |
| **Firmware 27.3 (`26C62`)** | `T8142` (M5 — identical to 26.6.2), `T6050` (M5 Pro/Max), `T8152` (M6) |

## Firmware 13.5 (`22G74`)

### T8103 (M1)

Node: `/arm-io/pmgr` (`pmgr1,t8103`) — 54 total `reg` entries (`bridge-reg-index = 33`). Reference ADT: `j274ap`.

| Index | Device |
| ---: | :--- |
| 0 | `pmgr_soc` |
| 1 | `pmgr_aon` |
| 2 | `clkgen_soc` |
| 3 | `clkgen_aon` |
| 4 | `aon_wake_ctrl` |
| 5 | `ecpm_pwrctl` |
| 6 | `eacc_impl_window` |
| 7 | `ecpm_impl` |
| 8 | `ecpm_dbg` |
| 9 | `dvfm_e` |
| 10 | `ecpu0_impl` |
| 11 | `ecpu1_impl` |
| 12 | `ecpu2_impl` |
| 13 | `ecpu3_impl` |
| 14 | `pcpm_pwrctl` |
| 15 | `pacc_impl_window` |
| 16 | `pcpm_impl` |
| 17 | `pcpm_dbg` |
| 18 | `dvfm_p` |
| 19 | `pcpu0_impl` |
| 20 | `pcpu1_impl` |
| 21 | `soc_devc` |
| 22 | `pmp_ext_sw_gen` |
| 23 | `dockfifo` |
| 24 | `pcpu2_impl` |
| 25 | `pcpu3_impl` |
| 26 | `eacc_window` |
| 27 | `pacc_window` |
| 28 | `ane_dpe_sys` |
| 29 | `ane_dpe_lee` |
| 30 | `ane_dpe_cpms` |
| 31 | `soc_dpe` |
| 32 | `pms_asc` |
| 33..53 | *fabric bridge windows* (21 entries) |

### T6000 / T6001 / T6002 (M1 Pro / M1 Max / M1 Ultra)

Node: `/arm-io/pmgr` (`pmgr1,t6000` / `pmgr1,t6001`) — 241 total `reg` entries (`bridge-reg-index = 48`). Pro shares the exact Max index layout with 0-size placeholders at indices `3` and `6` (and unmapped ANE1 slots `44..45`). Ultra (`T6002`) repeats the same per-die map on die 1. Reference ADT: `j314cap`.

| Index | Device |
| ---: | :--- |
| 0 | `pmgr_soc` |
| 1 | `pmgr_aon` |
| 2 | `pmgr_soc_east` |
| 3 | `pmgr_soc_south` *(Max/Ultra only; 0-size placeholder on Pro)* |
| 4 | `clkgen_soc` |
| 5 | `clkgen_aon` |
| 6 | `clkgen_south` *(Max/Ultra only; 0-size placeholder on Pro)* |
| 7 | `aon_wake_ctrl` |
| 8 | `ecpm_pwrctl` |
| 9 | `ecpm_impl_ext` |
| 10 | `ecpm_impl` |
| 11 | `ecpm_dbg` |
| 12 | `dvfm_e` |
| 13 | `ecpu0_impl` |
| 14 | `ecpu1_impl` |
| 15 | `p0cpm_pwrctl` |
| 16 | `p0cpm_impl_ext` |
| 17 | `p0cpm_impl` |
| 18 | `p0cpm_dbg` |
| 19 | `dvfm_p0` |
| 20 | `p0cpu0_impl` |
| 21 | `p0cpu1_impl` |
| 22 | `p0cpu2_impl` |
| 23 | `p0cpu3_impl` |
| 24 | `p1cpm_pwrctl` |
| 25 | `p1cpm_impl_ext` |
| 26 | `p1cpm_impl` |
| 27 | `p1cpm_dbg` |
| 28 | `dvfm_p1` |
| 29 | `p1cpu0_impl` |
| 30 | `p1cpu1_impl` |
| 31 | `p1cpu2_impl` |
| 32 | `p1cpu3_impl` |
| 33 | `pmp_ext_sw_gen` |
| 34 | `soc_devc` |
| 35 | `dockfifo` |
| 36 | `mpmgr_aon` |
| 37 | `mpmgr_soc` |
| 38 | `mpmgr_clkgen_soc` |
| 39 | `ane_clkgen` |
| 40 | `agx_clkgen` |
| 41 | `pts_ptd` |
| 42 | `soc_dpe` |
| 43 | `ane_dpe_cpms` |
| 44 | `ane1_clkgen` *(Max/Ultra only; unmapped on Pro)* |
| 45 | `ane1_dpe_cpms` *(Max/Ultra only; unmapped on Pro)* |
| 46 | `soc_dpe_aux0` |
| 47 | `soc_dpe_aux1` |
| 48..240 | *fabric bridge windows* (193 entries) |

### T8112 (M2)

Node: `/arm-io/pmgr` (`pmgr1,t8112`) — 77 total `reg` entries (`bridge-reg-index = 45`). Reference ADT: `j413ap`.

| Index | Device |
| ---: | :--- |
| 0 | `pmgr_soc` |
| 1 | `pmgr_aon` |
| 2 | `clkgen_soc` |
| 3 | `clkgen_aon` |
| 4 | `aon_wake_ctrl` |
| 5 | `ecpm_pwrctl` |
| 6 | `eacc_impl_window` |
| 7 | `ecpm_impl` |
| 8 | `ecpm_dbg` |
| 9 | `dvfm_e` |
| 10 | `ecpu0_impl` |
| 11 | `ecpu1_impl` |
| 12 | `ecpu2_impl` |
| 13 | `ecpu3_impl` |
| 14 | `pcpm_pwrctl` |
| 15 | `pacc_impl_window` |
| 16 | `pcpm_impl` |
| 17 | `pcpm_dbg` |
| 18 | `dvfm_p` |
| 19 | `pcpu0_impl` |
| 20 | `pcpu1_impl` |
| 21 | `pcpu2_impl` |
| 22 | `pcpu3_impl` |
| 23 | `soc_devc` |
| 24 | `pmp_ext_sw_gen` |
| 25 | `dockfifo` |
| 26 | `ane_dpe_sys` |
| 27 | `ane_dpe_lee` |
| 28 | `ane_dpe_cpms` |
| 29 | `soc_dpe` |
| 30 | `pmgr_soc_ps` |
| 31 | `soc_volman` |
| 32 | `pwrgate` |
| 33 | `soc_pst` |
| 34 | `gpce` |
| 35 | `soc_tvm` |
| 36 | `aon_fuse` |
| 37 | `pmgr_aon_misc` |
| 38 | `aon_pst` |
| 39 | `pts_ptd` |
| 40 | `pmgr_soc_misc` |
| 41 | `soc_grce1` |
| 42 | `pacc_window` |
| 43 | `ane_dpe_ppt` |
| 44 | `soc_dpe_aux0` |
| 45..76 | *fabric bridge windows* (32 entries) |

### T6020 / T6021 / T6022 (M2 Pro / M2 Max / M2 Ultra)

Node: `/arm-io/pmgr` (`pmgr1,t6020` / `pmgr1,t6021`) — 73 total `reg` entries (`bridge-reg-index = 48`). Pro shares the exact Max index layout with 0-size placeholders at indices `3` and `6`. Ultra (`T6022`) repeats the same per-die map on die 1. Reference ADT: `j414cap`.

| Index | Device |
| ---: | :--- |
| 0 | `pmgr_soc` |
| 1 | `pmgr_aon` |
| 2 | `pmgr_soc_east` |
| 3 | `pmgr_soc_south` *(Max/Ultra only; 0-size placeholder on Pro)* |
| 4 | `clkgen_soc` |
| 5 | `clkgen_aon` |
| 6 | `clkgen_south` *(Max/Ultra only; 0-size placeholder on Pro)* |
| 7 | `aon_wake_ctrl` |
| 8 | `ecpm_pwrctl` |
| 9 | `ecpm_impl_ext` |
| 10 | `ecpm_impl` |
| 11 | `ecpm_dbg` |
| 12 | `dvfm_e` |
| 13 | `ecpu0_impl` |
| 14 | `ecpu1_impl` |
| 15 | `ecpu2_impl` |
| 16 | `ecpu3_impl` |
| 17 | `p0cpm_pwrctl` |
| 18 | `p0cpm_impl_ext` |
| 19 | `p0cpm_impl` |
| 20 | `p0cpm_dbg` |
| 21 | `dvfm_p0` |
| 22 | `p0cpu0_impl` |
| 23 | `p0cpu1_impl` |
| 24 | `p0cpu2_impl` |
| 25 | `p0cpu3_impl` |
| 26 | `p1cpm_pwrctl` |
| 27 | `p1cpm_impl_ext` |
| 28 | `p1cpm_impl` |
| 29 | `p1cpm_dbg` |
| 30 | `dvfm_p1` |
| 31 | `p1cpu0_impl` |
| 32 | `p1cpu1_impl` |
| 33 | `p1cpu2_impl` |
| 34 | `p1cpu3_impl` |
| 35 | `pmp_ext_sw_gen` |
| 36 | `soc_devc` |
| 37 | `dockfifo` |
| 38 | `mpmgr_aon` |
| 39 | `mpmgr_soc` |
| 40 | `mpmgr_clkgen_soc` |
| 41 | `ane_clkgen` |
| 42 | `agx_clkgen` |
| 43 | `soc_dpe` |
| 44 | `agx_pmgr` |
| 45 | `pts_ptd` |
| 46 | `soc_dpe_aux0` |
| 47 | `dvfm_cop` |
| 48..72 | *fabric bridge windows* (25 entries) |

## Firmware 14.8.3 (`23J220`)

### T8122 (M3)

Node: `/arm-io/pmgr` (`pmgr1,t8122`) — 79 total `reg` entries (`bridge-reg-index = 47`). Reference ADT: `j504ap`.

| Index | Device |
| ---: | :--- |
| 0 | `pmgr_soc` |
| 1 | `pmgr_aon` |
| 2 | `clkgen_soc` |
| 3 | `clkgen_aon` |
| 4 | `aon_wake_ctrl` |
| 5 | `ecpm_pwrctl` |
| 6 | `eacc_impl_window` |
| 7 | `ecpm_impl` |
| 8 | `ecpm_dbg` |
| 9 | `dvfm_e` |
| 10 | `ecpu0_impl` |
| 11 | `ecpu1_impl` |
| 12 | `ecpu2_impl` |
| 13 | `ecpu3_impl` |
| 14 | `pcpm_pwrctl` |
| 15 | `pacc_impl_window` |
| 16 | `pcpm_impl` |
| 17 | `pcpm_dbg` |
| 18 | `dvfm_p` |
| 19 | `pcpu0_impl` |
| 20 | `pcpu1_impl` |
| 21 | `pcpu2_impl` |
| 22 | `pcpu3_impl` |
| 23 | `soc_devc` |
| 24 | `pmp_ext_sw_gen` |
| 25 | `dockfifo` |
| 26 | `ane_dpe_sys` |
| 27 | `ane_dpe_lee` |
| 28 | `ane_dpe_cpms` |
| 29 | `soc_dpe` |
| 30 | `pmgr_soc_ps` |
| 31 | `soc_volman` |
| 32 | `pwrgate` |
| 33 | `soc_pst` |
| 34 | `gpce` |
| 35 | `soc_tvm` |
| 36 | `pmgr_aon_misc` |
| 37 | `aon_fuse` |
| 38 | `aon_pst` |
| 39 | `pts_ptd` |
| 40 | `pmgr_soc_misc` |
| 41 | `pacc_window` |
| 42 | `ane_dpe_ppt` |
| 43 | `soc_cllt` |
| 44 | `dvfm_cop` |
| 45 | `pmgr_debug_pwrctl` |
| 46 | `ane_dpe_aux` |
| 47..78 | *fabric bridge windows* (32 entries) |

### T6030 (M3 Pro)

Node: `/arm-io/pmgr` (`pmgr1,t6030`) — 71 total `reg` entries (`bridge-reg-index = 51`). Reference ADT: `j514sap`.

| Index | Device |
| ---: | :--- |
| 0 | `pmgr_soc` |
| 1 | `pmgr_aon` |
| 2 | `clkgen_soc` |
| 3 | `clkgen_aon` |
| 4 | `aon_wake_ctrl` |
| 5 | `ecpm_pwrctl` |
| 6 | `eacc_impl_window` |
| 7 | `ecpm_impl` |
| 8 | `ecpm_dbg` |
| 9 | `dvfm_e` |
| 10 | `ecpu0_impl` |
| 11 | `ecpu1_impl` |
| 12 | `ecpu2_impl` |
| 13 | `ecpu3_impl` |
| 14 | `ecpu4_impl` |
| 15 | `ecpu5_impl` |
| 16 | `pcpm_pwrctl` |
| 17 | `pacc_impl_window` |
| 18 | `pcpm_impl` |
| 19 | `pcpm_dbg` |
| 20 | `dvfm_p` |
| 21 | `pcpu0_impl` |
| 22 | `pcpu1_impl` |
| 23 | `pcpu2_impl` |
| 24 | `pcpu3_impl` |
| 25 | `pcpu4_impl` |
| 26 | `pcpu5_impl` |
| 27 | `pmgr_soc_ps` |
| 28 | `pwrgate` |
| 29 | `soc_volman` |
| 30 | `pmgr_soc_misc` |
| 31 | `soc_tvm` |
| 32 | `soc_pst` |
| 33 | `soc_cllt` |
| 34 | `gpce` |
| 35 | `pmgr_aon_misc` |
| 36 | `aon_fuse` |
| 37 | `aon_pst` |
| 38 | `soc_dpe` |
| 39 | `soc_devc` |
| 40 | `pts_ptd` |
| 41 | `dockfifo` |
| 42 | `ane_clkgen` |
| 43 | `agx_clkgen` |
| 44 | `agx_pmgr` |
| 45 | `pacc_window` |
| 46 | `ane_dpe_sys` |
| 47 | `ane_dpe_lee` |
| 48 | `ane_dpe_cpms` |
| 49 | `dvfm_cop` |
| 50 | `pmgr_debug_pwrctl` |
| 51..70 | *fabric bridge windows* (20 entries) |

### T6031 / T6034 (M3 Max 16-core / 14-core)

Node: `/arm-io/pmgr` (`pmgr1,t6031`) — 60 total `reg` entries (no bridge tail). `T6031` (`j514cap`) and `T6034` (`j514map`) have identical `reg` layouts.

| Index | Device |
| ---: | :--- |
| 0 | `pmgr_soc` |
| 1 | `pmgr_aon` |
| 2 | `pmgr_soc_east` |
| 3 | `clkgen_soc` |
| 4 | `clkgen_aon` |
| 5 | `aon_wake_ctrl` |
| 6 | `ecpm_pwrctl` |
| 7 | `ecpm_impl_ext` |
| 8 | `ecpm_impl` |
| 9 | `ecpm_dbg` |
| 10 | `dvfm_e` |
| 11 | `ecpu0_impl` |
| 12 | `ecpu1_impl` |
| 13 | `ecpu2_impl` |
| 14 | `ecpu3_impl` |
| 15 | `p0cpm_pwrctl` |
| 16 | `p0cpm_impl_ext` |
| 17 | `p0cpm_impl` |
| 18 | `p0cpm_dbg` |
| 19 | `dvfm_p0` |
| 20 | `p0cpu0_impl` |
| 21 | `p0cpu1_impl` |
| 22 | `p0cpu2_impl` |
| 23 | `p0cpu3_impl` |
| 24 | `p0cpu4_impl` |
| 25 | `p0cpu5_impl` |
| 26 | `p1cpm_pwrctl` |
| 27 | `p1cpm_impl_ext` |
| 28 | `p1cpm_impl` |
| 29 | `p1cpm_dbg` |
| 30 | `dvfm_p1` |
| 31 | `p1cpu0_impl` |
| 32 | `p1cpu1_impl` |
| 33 | `p1cpu2_impl` |
| 34 | `p1cpu3_impl` |
| 35 | `p1cpu4_impl` |
| 36 | `p1cpu5_impl` |
| 37 | `pmgr_soc_ps` |
| 38 | `pwrgate` |
| 39 | `soc_volman` |
| 40 | `pmgr_soc_misc` |
| 41 | `soc_tvm` |
| 42 | `soc_pst` |
| 43 | `soc_cllt` |
| 44 | `gpce` |
| 45 | `pmgr_aon_misc` |
| 46 | `aon_fuse` |
| 47 | `aon_pst` |
| 48 | `soc_dpe` |
| 49 | `soc_devc` |
| 50 | `pts_ptd` |
| 51 | `dockfifo` |
| 52 | `ane_clkgen` |
| 53 | `agx_clkgen` |
| 54 | `agx_pmgr` |
| 55 | `mpmgr_aon` |
| 56 | `mpmgr_soc` |
| 57 | `mpmgr_clkgen_soc` |
| 58 | `aon_wake_ctrl` |
| 59 | `dvfm_cop` |

## Firmware 26.6.2 (`25G83`)

### T8132 (M4)

Node: `/arm-io/pmgr` (`pmgr1,t8132`) — 49 total `reg` entries (no bridge tail). Reference ADT: `j604ap`.

| Index | Device |
| ---: | :--- |
| 0 | `pmgr_soc` |
| 1 | `pmgr_aon` |
| 2 | `clkgen_soc` |
| 3 | `clkgen_aon` |
| 4 | `aon_wake_ctrl` |
| 5 | `ecpm_pwrctl` |
| 6 | `ecpm_impl_ext` |
| 7 | `ecpm_impl` |
| 8 | `ecpm_dbg` |
| 9 | `dvfm_e` |
| 10 | `ecpu0_impl` |
| 11 | `ecpu1_impl` |
| 12 | `ecpu2_impl` |
| 13 | `ecpu3_impl` |
| 14 | `ecpu4_impl` |
| 15 | `ecpu5_impl` |
| 16 | `pcpm_pwrctl` |
| 17 | `pcpm_impl_ext` |
| 18 | `pcpm_impl` |
| 19 | `pcpm_dbg` |
| 20 | `dvfm_p` |
| 21 | `pcpu0_impl` |
| 22 | `pcpu1_impl` |
| 23 | `pcpu2_impl` |
| 24 | `pcpu3_impl` |
| 25 | `soc_devc` |
| 26 | `pmp_ext_sw_gen` |
| 27 | `dockfifo` |
| 28 | `ane_dpe_sys` |
| 29 | `ane_dpe_lee` |
| 30 | `ane_dpe_cpms` |
| 31 | `soc_dpe` |
| 32 | `pmgr_soc_ps` |
| 33 | `soc_volman` |
| 34 | `pwrgate` |
| 35 | `soc_pst` |
| 36 | `gpce` |
| 37 | `soc_tvm` |
| 38 | `pmgr_aon_misc` |
| 39 | `aon_fuse` |
| 40 | `aon_pst` |
| 41 | `pts_ptd` |
| 42 | `pmgr_soc_misc` |
| 43 | `pacc_window` |
| 44 | `ane_dpe_ppt` |
| 45 | `soc_cllt` |
| 46 | `dvfm_cop` |
| 47 | `agx_clkgen` |
| 48 | `pmc` |

### T6040 / T6041 (M4 Pro / M4 Max)

Node: `/arm-io/pmgr` (`pmgr1,t6041`) — 63 total `reg` entries (no bridge tail). `T6040` (`j614sap`) and `T6041` (`j614cap`) have identical `reg` layouts.

| Index | Device |
| ---: | :--- |
| 0 | `pmgr_soc` |
| 1 | `pmgr_aon` |
| 2 | `pmgr_soc_east` |
| 3 | `clkgen_soc` |
| 4 | `clkgen_aon` |
| 5 | `aon_wake_ctrl` |
| 6 | `ecpm_pwrctl` |
| 7 | `eacc_impl_window` |
| 8 | `ecpm_impl` |
| 9 | `ecpm_dbg` |
| 10 | `dvfm_e` |
| 11 | `ecpu0_impl` |
| 12 | `ecpu1_impl` |
| 13 | `ecpu2_impl` |
| 14 | `ecpu3_impl` |
| 15 | `p0cpm_pwrctl` |
| 16 | `p0acc_impl_window` |
| 17 | `p0cpm_impl` |
| 18 | `p0cpm_dbg` |
| 19 | `dvfm_p0` |
| 20 | `p0cpu0_impl` |
| 21 | `p0cpu1_impl` |
| 22 | `p0cpu2_impl` |
| 23 | `p0cpu3_impl` |
| 24 | `p0cpu4_impl` |
| 25 | `p0cpu5_impl` |
| 26 | `p1cpm_pwrctl` |
| 27 | `p1acc_impl_window` |
| 28 | `p1cpm_impl` |
| 29 | `p1cpm_dbg` |
| 30 | `dvfm_p1` |
| 31 | `p1cpu0_impl` |
| 32 | `p1cpu1_impl` |
| 33 | `p1cpu2_impl` |
| 34 | `p1cpu3_impl` |
| 35 | `p1cpu4_impl` |
| 36 | `p1cpu5_impl` |
| 37 | `pmgr_soc_ps` |
| 38 | `pwrgate` |
| 39 | `soc_volman` |
| 40 | `pmgr_soc_misc` |
| 41 | `soc_tvm` |
| 42 | `soc_pst` |
| 43 | `soc_cllt` |
| 44 | `gpce` |
| 45 | `pmgr_aon_misc` |
| 46 | `aon_fuse` |
| 47 | `aon_pst` |
| 48 | `soc_dpe` |
| 49 | `soc_devc` |
| 50 | `pts_ptd` |
| 51 | `dockfifo` |
| 52 | `ane_clkgen` |
| 53 | `agx_clkgen` |
| 54 | `agx_pmgr` |
| 55 | `mpmgr_aon` |
| 56 | `mpmgr_soc` |
| 57 | `mpmgr_clkgen_soc` |
| 58 | `aon_wake_ctrl` |
| 59 | `dvfm_cop` |
| 60 | `pmc` |
| 61 | `agx_clkgen` |
| 62 | `pmgr_soc_east_pwrgate` |

### T8140 (A18 Pro / MacBook Neo)

Node: `/arm-io/pmgr` (`pmgr1,t8140`) — 44 total `reg` entries (no bridge tail). Indices `28` and `37` both alias `gpce`. Reference ADT: `j700ap`.

| Index | Device |
| ---: | :--- |
| 0 | `pmgr_soc` |
| 1 | `pmgr_aon` |
| 2 | `clkgen_soc` |
| 3 | `clkgen_aon` |
| 4 | `aon_wake_ctrl` |
| 5 | `ecpm_pwrctl` |
| 6 | `eacc_impl_window` |
| 7 | `ecpm_impl` |
| 8 | `ecpm_dbg` |
| 9 | `dvfm_e` |
| 10 | `ecpu0_impl` |
| 11 | `ecpu1_impl` |
| 12 | `ecpu2_impl` |
| 13 | `ecpu3_impl` |
| 14 | `pcpm_pwrctl` |
| 15 | `pacc_impl_window` |
| 16 | `pcpm_impl` |
| 17 | `pcpm_dbg` |
| 18 | `dvfm_p` |
| 19 | `pcpu0_impl` |
| 20 | `pcpu1_impl` |
| 21 | `pmgr_soc_ps` |
| 22 | `pwrgate` |
| 23 | `soc_volman` |
| 24 | `pmgr_soc_misc` |
| 25 | `soc_tvm` |
| 26 | `soc_pst` |
| 27 | `soc_cllt` |
| 28 | `gpce` |
| 29 | `pmgr_aon_misc` |
| 30 | `aon_fuse` |
| 31 | `aon_pst` |
| 32 | `soc_dpe` |
| 33 | `soc_devc` |
| 34 | `pts_ptd` |
| 35 | `dockfifo` |
| 36 | `ane_clkgen` |
| 37 | `gpce` |
| 38 | `ane_dpe_sys` |
| 39 | `ane_dpe_lee` |
| 40 | `ane_dpe_cpms` |
| 41 | `pacc_window` |
| 42 | `agx_clkgen` |
| 43 | `pmc` |

## Firmware 27.3 (`26C62`)

### T8142 (M5)

Node: `/arm-io/pmgr` (`pmgr1,t8142`) — 54 total `reg` entries (no bridge tail). Identical between Firmware `26.6.2` and `27.3`. Reference ADT: `j704ap`.

| Index | Device |
| ---: | :--- |
| 0 | `pmgr_soc` |
| 1 | `pmgr_aon` |
| 2 | `clkgen_soc` |
| 3 | `clkgen_aon` |
| 4 | `aon_wake_ctrl` |
| 5 | `ecpm_pwrctl` |
| 6 | `ecpm_impl_ext` |
| 7 | `ecpm_impl` |
| 8 | `ecpm_dbg` |
| 9 | `dvfm_e` |
| 10 | `ecpu0_impl` |
| 11 | `ecpu1_impl` |
| 12 | `ecpu2_impl` |
| 13 | `ecpu3_impl` |
| 14 | `ecpu4_impl` |
| 15 | `ecpu5_impl` |
| 16 | `pcpm_pwrctl` |
| 17 | `pcpm_impl_ext` |
| 18 | `pcpm_impl` |
| 19 | `pcpm_dbg` |
| 20 | `dvfm_p` |
| 21 | `pcpu0_impl` |
| 22 | `pcpu1_impl` |
| 23 | `pcpu2_impl` |
| 24 | `pcpu3_impl` |
| 25 | `soc_devc` |
| 26 | `pmp_ext_sw_gen` |
| 27 | `dockfifo` |
| 28 | `ane_dpe_sys` |
| 29 | `ane_dpe_lee` |
| 30 | `ane_dpe_cpms` |
| 31 | `soc_dpe` |
| 32 | `pmgr_soc_ps` |
| 33 | `soc_volman` |
| 34 | `pwrgate` |
| 35 | `soc_pst` |
| 36 | `gpce` |
| 37 | `soc_tvm` |
| 38 | `pmgr_aon_misc` |
| 39 | `aon_fuse` |
| 40 | `aon_pst` |
| 41 | `pts_ptd` |
| 42 | `pmgr_soc_misc` |
| 43 | `pacc_window` |
| 44 | `ane_dpe_ppt` |
| 45 | `soc_cllt` |
| 46 | `dvfm_cop` |
| 47 | `pmc` |
| 48 | `agx_pmgr` |
| 49 | `agx_dvfm_clkgen` |
| 50 | `agx_dvfm_mgpu` |
| 51 | `agx_dfndr_dvfm_clkgen` |
| 52 | `agx_dfndr_dvfm_mgpu` |
| 53 | `eacc_window` *(present in ADT; unmapped)* |

### T6050 (M5 Pro / M5 Max)

Node: `/arm-io/pmgr` (`pmgr1,t6050`) — 60 total `reg` entries (no bridge tail). Compute die hosts two 6-core `M` clusters (`mcpm0`/`mcpm1`) and one 6-core `P` cluster (`pcpm`); graphics die (`gfx_die_*`) mirrors PMGR/AON/clkgen and hosts multi-partition GPU DVFM blocks. Identical across M5 Pro (`j714sap`/`k114sap`) and M5 Max (`j714cap`).

| Index | Device |
| ---: | :--- |
| 0 | `pmgr_soc` |
| 1 | `pmgr_soc_east` |
| 2 | `clkgen_soc` |
| 3 | `mpmgr_soc` |
| 4 | `mpmgr_clkgen_soc` |
| 5 | `soc_pst` |
| 6 | `soc_dpe` |
| 7 | `pts_ptd` |
| 8 | `pmc` |
| 9 | `pmgr_aon` |
| 10 | `clkgen_aon` |
| 11 | `mpmgr_aon` |
| 12 | `aon_wake_ctrl` |
| 13 | `dockfifo` |
| 14 | `aon_pst` |
| 15 | `ane_clkgen` |
| 16 | `mcpm0_pwrctl` |
| 17 | `mcpm0_impl` |
| 18 | `mcpm0_dbg` |
| 19 | `dvfm_m0` |
| 20 | `mcpu0_0_impl` |
| 21 | `mcpu0_1_impl` |
| 22 | `mcpu0_2_impl` |
| 23 | `mcpu0_3_impl` |
| 24 | `mcpu0_4_impl` |
| 25 | `mcpu0_5_impl` |
| 26 | `mcpm1_pwrctl` |
| 27 | `mcpm1_impl` |
| 28 | `mcpm1_dbg` |
| 29 | `dvfm_m1` |
| 30 | `mcpu1_0_impl` |
| 31 | `mcpu1_1_impl` |
| 32 | `mcpu1_2_impl` |
| 33 | `mcpu1_3_impl` |
| 34 | `mcpu1_4_impl` |
| 35 | `mcpu1_5_impl` |
| 36 | `pcpm_pwrctl` |
| 37 | `pcpm_impl` |
| 38 | `pcpm_dbg` |
| 39 | `dvfm_p` |
| 40 | `pcpu0_impl` |
| 41 | `pcpu1_impl` |
| 42 | `pcpu2_impl` |
| 43 | `pcpu3_impl` |
| 44 | `pcpu4_impl` |
| 45 | `pcpu5_impl` |
| 46 | `gfx_die_pmgr_soc` |
| 47 | `gfx_die_clkgen_soc` |
| 48 | `gfx_die_soc_dpe` |
| 49 | `gfx_die_pmgr_aon` |
| 50 | `gfx_die_clkgen_aon` |
| 51 | `agx_pmgr` |
| 52 | `agx_dvfm_mgpu0` |
| 53 | `agx_dvfm_mgpu1` |
| 54 | `agx_dvfm_mgpu2` |
| 55 | `agx_dvfm_mgpu3` |
| 56 | `agx_dfndr_dvfm_mgpu0` |
| 57 | `agx_dfndr_dvfm_mgpu1` |
| 58 | `agx_dfndr_dvfm_mgpu2` |
| 59 | `gfx_die_aon_wake_ctrl` |

### T8152 (M6)

Node: `/arm-io/pmgr-child` (`pmgr2,t8152`) — 64 total `reg` entries (no bridge tail; index-to-block mapping is self-described in the ADT `reg-maps` property). Identical across M6 Mac mini (`j873gap`), M6 MacBook Pro (`j804ap`), and M6 iMac (`j833ctap`).

| Index | Device |
| ---: | :--- |
| 0 | `pmgr_soc` |
| 1 | `pmgr_aon` |
| 2 | `clkgen_soc` |
| 3 | `clkgen_aon` |
| 4 | `aon_wake_ctrl` |
| 5 | `ecpm_pwrctl` |
| 6 | `ecpm_impl_ext` |
| 7 | `ecpm_impl` |
| 8 | `ecpm_dbg` |
| 9 | `dvfm_e` |
| 10 | `ecpu0_impl` |
| 11 | `ecpu1_impl` |
| 12 | `ecpu2_impl` |
| 13 | `ecpu3_impl` |
| 14 | `ecpu4_impl` |
| 15 | `ecpu5_impl` |
| 16 | `pcpm_pwrctl` |
| 17 | `pcpm_impl_ext` |
| 18 | `pcpm_impl` |
| 19 | `pcpm_dbg` |
| 20 | `dvfm_p` |
| 21 | `pcpu0_impl` |
| 22 | `pcpu1_impl` |
| 23 | `pcpu2_impl` |
| 24 | `pcpu3_impl` |
| 25 | `soc_devc` |
| 26 | `nub_spmi0` |
| 27 | `dockfifo` |
| 28 | `ane_dpe_sys` |
| 29 | `ane_dpe_lee` |
| 30 | `ane_dpe_cpms` |
| 31 | `soc_dpe` |
| 32 | `pmgr_soc_ps` |
| 33 | `soc_volman` |
| 34 | `pwrgate` |
| 35 | `soc_pst` |
| 36 | `gpce` |
| 37 | `soc_tvm` |
| 38 | `pmgr_aon_misc` |
| 39 | `aon_fuse` |
| 40 | `aon_pst` |
| 41 | `pts_ptd` |
| 42 | `pmgr_soc_misc` |
| 43 | `ane_dpe_ppt` |
| 44 | `soc_cllt` |
| 45 | `dvfm_cop` |
| 46 | `pmc_dvfm_if` |
| 47 | `agx_pmgr` |
| 48 | `agx_dvfm_clkgen` |
| 49 | `agx_dvfm_mgpu` |
| 50 | `agx_dfndr_dvfm_clkgen` |
| 51 | `agx_dfndr_dvfm_mgpu` |
| 52 | `psd` |
| 53 | `postoffice` |
| 54 | `agx_dvfm_aux` |
| 55 | `ane0_dpe_aux` |
| 56 | `ane1_dpe_aux` |
| 57 | `pcpu4_impl` |
| 58 | `pcpu5_impl` |
| 59 | `slew_rate_mtr_cluster_0` |
| 60 | `slew_rate_mtr_cluster_1` |
| 61 | `slew_rate_mtr_cluster_2` |
| 62 | `slew_rate_mtr_cluster_3` |
| 63 | `slew_rate_mtr_cluster_4` |

## Trailing Bridge Entries (M1–M3 Pro vs. M3 Max+)

On M1 through M3 Pro (`T8103`, `T6000`/`T6001`/`T6002`, `T8112`, `T6020`/`T6021`/`T6022`, `T8122`, and `T6030`), `/arm-io/pmgr` appends a variable-length tail of fabric bridge MMIO windows starting at `bridge-reg-index` (`reg[bridge-reg-index .. N-1]`) for applying bridge tunables when power domains transition. Starting with M3 Max (`T6031`/`T6034`) and continuing across M4, A18 Pro, M5, and M6, Apple changed how those tunables are applied and removed the trailing bridge entries from `/arm-io/pmgr`.
