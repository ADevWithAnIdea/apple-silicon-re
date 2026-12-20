# MT7932 6 GHz Hardware / Firmware Interface Delta vs. Gravity Linux

**Target:** Gravity Linux `drivers/net/wireless/mediatek/mt76/mt7932/` (branch `origin/bits/082-neo-wifi`, commit `cda11418bc87`)
**Scope:** Wire-protocol, RF calibration, regulatory, TX power, HE/6 GHz capability, QoS, and security deltas between Gravity's current MT7932 driver and what the MT7932 hardware and runtime firmware expect, with emphasis on 6 GHz stability and performance.

---

## Summary Table

| # | Severity | Hardware / Firmware Feature (`X`) | Current Gravity Behavior (`Y`) | Required Hardware Behavior (`Z`) |
|---|---|---|---|---|
| 1 | **Critical** | Regulatory domain channel flags (`CMD 0x0F`) | Maps `NO_IR` to `BIT(8)` (`0x100`) and strips BW flags; sets header `BIT(0)` for all DFS regions | `BIT(8)` is **`NO_160MHZ`**, not passive/`NO_IR`; send `BIT(3)` DFS, `BIT(4)\|BIT(5)` no-40, `BIT(7)` no-80, `BIT(8)` no-160; header `BIT(0)` is FCC-only |
| 2 | **Critical** | 6 GHz TX power limits, power mode, TPE & legacy tables (`CMD 0x5D`, `CMD 0x95`) | Sends only 59 primary 20 MHz channels at flat 10 dBm ceiling; hardcodes byte 1 = `0x0A` (SP mode + zeroed 1SS bitmap); omits TPE, unsupported-rate bitmap, VLP, SAR/SDB, and `CMD 0x95` | Send all **110** 6 GHz channels (ch 2 + 59 primary + 50 wide-BW centers); encode 6 GHz power mode (`0=SP, 1=LPI, 2=VLP`) in byte 1 bits `[6:4]`; send per-rate curve, TPE sub-table `3`, unsupported-rate sub-table `5`, and `CMD 0x95` |
| 3 | **Critical** | One-time RF calibration (`CMD 0xD6` / `EVENT 0xD7`) | Kills the radio permanently on `EVENT 0xD7`; truncates scan preload to GROUP blocks only; disables 6 GHz ch 233 & 5 GHz ch 181 | Service `EVENT 0xD7` asynchronously with Group+Info+DPD via `CMD 0xD6`; use preload action `10` / module `3` to send full Group+Info+DPD without asserting; remap DPD ch 233 -> 227 and ch 181 -> 175 |
| 4 | **Critical** | BSS configuration (`CMD 0x12`) | Leaves `enc_status = 0` (**WEP enabled!**), `auth_mode = 0`, `default_fixed_rate = 0` (CCK 1 Mbps), `phy_type_set = 0x7F` (2.4 GHz/HT/VHT on 6 GHz), `dbdc_band = 0` | Set `enc_status` (`1`=open, `6`=CCMP, `8`=GCMP), `auth_mode`, `default_fixed_rate = 0x004B` (OFDM 6 Mbps on 5/6 GHz), `phy_type_set = 0x48` (`OFDM\|HE` on 6 GHz), `dbdc_band = 4` (`AUTO`) |
| 5 | **Critical** | MU-EDCA (`CMD 0xB0`) & WMM EDCA (`CMD 0x1D`) | Copies unmasked `ACI/AIFSN` byte into `CMD 0xB0` `aifsn` (corrupting BK/VI/VO to `0x20+`/`0x40+`/`0x60+`) and omits `acm`; never sends dynamic beacon EDCA/MU-EDCA updates; `0x1D` omits `acm` and falls back to CW exponents | Mask `aifsn = raw & 0x0F`, extract `acm = (raw >> 4) & 1`; re-send `0x1D`/`0xB0` whenever `conf_tx` updates EDCA or MU-EDCA; use raw CW `(1 << ECW) - 1` and populate `acm` in `0x1D` |
| 6 | **Critical** | 6 GHz & HE capability advertisement | Advertises 11454 B max MPDU on 6 GHz while `MT_MDP_DCR1_MAX_RX_LEN` is 1536; advertises HE STBC TX/RX `< 80 MHz`; omits antenna-pattern consistency bits | Advertise 6 GHz `MAX_MPDU_LEN = 0` (**3895 B**) with `TX_ANTPAT_CONS \| RX_ANTPAT_CONS` (`0x0638`); clear all HE STBC capability bits |
| 7 | **High** | Channel tuning & monitor mode (`CMD 0xFC`, BSS role, CSA) | Zeroes `SCO` in `CMD 0xFC` on 80/160 MHz channels; uses `CMD 0xFC` + MMIO `MDP_DCR0`/`RFCR`/`BNRCFR0` workarounds on P2P BSS slot 1; disables CSA | Populate primary-40 MHz `SCO` (`1`/`3`) on 40/80/160 MHz in every channel/RLM/monitor command; operate STA on BSS 0 without toggling monitor mode during normal tuning; support CSA |
| 8 | **High** | Peer STA record (`CMD 0x13`) | Hardcodes `rts_policy = 3` (legacy); leaves `tx_amsdu_in_ampdu = 0`, `tx_max_amsdu_len = 0`, byte `0x7D = 0`; caps HE RX BA window at 64 | Enable dynamic/static BW RTS (`2`/`1`), `tx_amsdu_in_ampdu = 1`, `tx_max_amsdu_len = 0x2000` (8192 B), byte `0x7D = 1`; allow symmetric HE RX/TX BA window up to 256 |
| 9 | **High** | WPA3 / PMF / 6 GHz cipher & key offload (`CMD 0x07`, `CMD 0x08`) | Only advertises CCMP-128 & BIP-CMAC-128; never offloads GTK or sends `CMD 0x08`; leaks IGTK in firmware on `DISABLE_KEY`; routes SW-encrypted robust mgmt frames onto `global_wcid` | Support GCMP-128/256, CCMP-256, BIP-GMAC-128/256; offload PTK, GTK (+ `CMD 0x08`), and IGTK with `add = 0` removal on teardown; keep PMF mgmt TX on the peer WCID |
| 10 | **High** | HE Spatial Reuse (`CMD 0xB1`) | Never parses Spatial Reuse Parameter Set IE or sends `CMD 0xB1` | Send 60-byte `CMD 0xB1` whenever an HE/6 GHz AP advertises or updates Spatial Reuse parameters |
| 11 | **High** | 6 GHz discovery scan & packet filter (`CMD 0x03`, `CMD 0x0A`) | Host software scan across all 59 6 GHz channels (multi-second off-channel stalls); `CMD 0x0A` ignores caller filter flags and hardcodes `0x6000000F` | Use firmware-offloaded scan (`CMD 0x03`) with PSC/RNR discovery; preserve upper policy bits `[31:28]` in `CMD 0x0A` while updating filter bits `[3:0]` |
| 12 | **Medium** | 6 GHz ch 2 (`5935 MHz`) & 5 GHz ch 181 (`5905 MHz`) | Ch 2 omitted from 6 GHz channel list; ch 181 and ch 233 rejected by grid validation; RXD channel mapping has no codepoint for ch 2 / ch 181 | Include 6 GHz ch 2 (direct DPD bank, no remap), 6 GHz ch 233 (DPD bank ch 227), and 5 GHz ch 181 (DPD bank ch 175) |

---

## Critical Deltas

### 1. Regulatory Domain Channel Flags (`CMD 0x0F`)

* **Hardware Feature (`X`):** Per-channel regulatory restriction flags and header policy fields in `CMD 0x0F` (set channel domain: 12-byte header followed by `N` 8-byte channel entries, each containing a 16-bit LE channel number, 16-bit reserved zero, and 32-bit LE flags word).
* **Current Gravity Behavior (`Y`):** In `firmware.c` (`mt7932_mcu_send_message`) and `mcu.h`:
  * Maps `IEEE80211_CHAN_NO_IR` to `BIT(8)` (`0x100`, named `MT7932_CHANNEL_PASSIVE`) and `IEEE80211_CHAN_RADAR` to `BIT(3)` (`0x08`), stripping all bandwidth restriction flags (`NO_HT40`, `NO_80MHZ`, `NO_160MHZ`).
  * Sets header byte 7 `BIT(0)` (`MT7932_DOMAIN_HAS_DFS_REGION`) for every non-zero DFS region (FCC, ETSI, JP).
  * Hardcodes header bytes `4..6` (`unknown_policy4`, `unknown_policy6`) to `{ 1, 0, has_6ghz ? 2 : 0 }`.
  * Omits 6 GHz channel 2 (`5935 MHz`).
* **Required Hardware Behavior (`Z`):**
  * **Per-channel `u32 flags` bitmask** encodes DFS and **bandwidth restrictions**, not passive/no-IR:
    * `BIT(3)` (`0x08`): DFS / radar channel
    * `BIT(4) | BIT(5)` (`0x30`): 40 MHz disallowed (`NO_HT40PLUS | NO_HT40MINUS`)
    * `BIT(7)` (`0x80`): 80 MHz disallowed (`NO_80MHZ`)
    * **`BIT(8)` (`0x100`): 160 MHz disallowed (`NO_160MHZ`)**
    * Because most 6 GHz channels carry `IEEE80211_CHAN_NO_IR` (especially non-PSC channels and prior to AP beacon reception), translating `NO_IR` into `BIT(8)` instructs firmware that **160 MHz operation is prohibited** on those 6 GHz channels, while failing to mark unpaired edge channels (such as ch 233 or ch 2) with `0x30 | 0x80 | 0x100`.
  * **Header bytes `4..6`** encode per-band bandwidth policy (2.4 GHz, 5 GHz, and 6 GHz respectively: `0` = 20/40 MHz allowed, `1` = 20 MHz only).
  * **Header byte `7`** bit layout:
    * `BIT(0)`: set **only** when DFS region is FCC (`1`), not for ETSI (`2`) or JP (`3`).
    * `BIT(3)`: `1` when 6 GHz channels are present.
    * `bits [7:4]`: DFS region code (`dfs_region << 4`).
  * **Header byte `11`**: `0x0F` for FCC-domain country codes (`US, CA, PR, VI, AS, GU, MP, UM`), `0` otherwise.

---

### 2. 6 GHz TX Power Limits, Power Mode (LPI/SP/VLP), Wide-BW Channels, TPE & Legacy Table (`CMD 0x5D` and `CMD 0x95`)

* **Hardware Feature (`X`):** Per-channel, per-rate 6 GHz TX power enforcement, 6 GHz regulatory power-mode selection (SP / LPI / VLP), AP Transmit Power Envelope (TPE) limits, unsupported-rate bitmaps, and legacy OFDM power limits.
* **Current Gravity Behavior (`Y`):** In `firmware.c` (`mt7932_mcu_send_message`) and `mcu.h`:
  * Sends `CMD 0x5D` only for the **59 primary 20 MHz** 6 GHz channels (`1, 5, 9, ..., 233`) and primary 5 GHz channels; omits all **50 wide-BW 40/80/160 MHz center channels** (`3, 7, 11, 15, ..., 227`) and channel 2 (`5935 MHz`).
  * Hardcodes header byte `0` = `3` and byte `1` (`pad0`) = **`0x0A`** (`BIT(1) | BIT(3)`):
    * Leaves bits `[6:4]` = **`0` (Standard Power / SP)** even when associating to Low Power Indoor (**LPI**) 6 GHz APs (the vast majority of 6 GHz routers).
    * Sets `BIT(3)` (`0x08`, declaring the 32-byte 1SS/1T channel bitmap at offsets `0x0C..0x2B` valid) while leaving offsets `0x0C..0x2B` all-zero.
  * Collapses all 121 rate entries per channel to a flat scalar `min(max_power, 20)` (**10 dBm ceiling** across all rates, bandwidths, and spatial streams), severely starving 6 GHz link budget.
  * Never sends the companion 6 GHz power commands: **TPE** (`CMD 0x5D` sub-table `3`), **6 GHz unsupported-rate/CDD bitmap** (`CMD 0x5D` sub-table `5`), **6 GHz VLP table** (`CMD 0x5D` byte 1 `BIT(2)`), **6 GHz legacy per-rate table** (`CMD 0x95`), or **SAR/SDB** (`CMD 0x5D` sub-tables `1` and `2`).
* **Required Hardware Behavior (`Z`):**
  * **Channel coverage (`CMD 0x5D`, band `3` = 6 GHz):** Firmware expects **110 (`0x6E`)** 6 GHz channel entries, chunked up to 8 channels per command (`0x2C + n_chan × 0x7A` bytes, with header byte `6` = `1` on the final chunk and `0` on earlier chunks):
    * Channel `2` (`5935 MHz`)
    * All 59 primary 20 MHz channels (`1, 5, 9, ..., 233`)
    * All 50 wide-BW 40/80/160 MHz center channels (`3, 7, 11, 15, 19, 23, 27, 31, ..., 227`, i.e., every `4k+3` for `k = 0..56` that is a 40/80/160 MHz center: 29 × 40 MHz centers, 14 × 80 MHz centers, 7 × 160 MHz centers).
    * Similarly, 5 GHz expects wide-BW center channels (`38, 42, 46, 50, 54, 58, 62, 102, 106, 110, 114, 118, 122, 126, 134, 138, 142, 151, 155, 159, 163, 167, 171, 175`) in addition to primary 20 MHz channels.
  * **`CMD 0x5D` header byte `1` flags:**
    * `BIT(1)` (`0x02`): per-rate channel SKU table
    * `BIT(2)` (`0x04`): 6 GHz VLP table variant (clear for primary SP/LPI table)
    * `BIT(3)` (`0x08`): 32-byte 1SS/1T channel bitmap at offsets `0x0C..0x2B` is valid (only set on the non-VLP table when the bitmap is actually populated)
    * `bits [6:4]`: `(pwr_mode & 0x07) << 4`, where `0 = SP`, **`1 = LPI`**, `2 = VLP` — updated dynamically from the AP's HE 6 GHz Operation Regulatory Info field.
  * **Per-channel 121-byte rate array (`0x7A` bytes = `1B central_ch + 121B limits`, units of 0.5 dBm, `0x7F` = no limit):** Must preserve per-BW (20/40/80/160 MHz), per-modulation (OFDM / HE), and per-chain (SISO / CDD / MIMO) limits rather than a flat 10 dBm cap.
  * **Companion 6 GHz power commands:**
    * **`CMD 0x5D` sub-table `5` (`0x214` bytes):** 6 GHz unsupported-rate and CDD-disabled bitmap, sent before the 6 GHz per-rate tables.
    * **`CMD 0x5D` sub-table `3` (`0x3C` bytes):** 6 GHz Transmit Power Envelope (TPE) — per-BW (20/40/80/160 MHz) maximum TX power derived from the AP's TPE IE (PSD/EIRP) minus board antenna gain across 6 frequency groups, split across SISO/CDD/MIMO; updated whenever TPE changes.
    * **`CMD 0x95` (`0x2C + n_chan × 0x21` bytes, band `3`, up to 8 ch/cmd):** 6 GHz legacy per-rate TX power limits (1B channel + 32B legacy rates) across the same 110 6 GHz channels.
    * **`CMD 0x5D` sub-table `1` (SAR, 20 sub-bands × 5 B) and sub-table `2` (SDB, 17 sub-bands × 13 B):** Hardware SAR/SDB backoff tables.

---

### 3. One-Time Calibration (`CMD 0xD6` / `EVENT 0xD7`): Fatal Radio Kill, Scan Preload Truncation & Edge-Channel DPD Remapping

* **Hardware Feature (`X`):** On-demand and preloaded factory RF calibration (OCA2 Group, Info, and DPD banks) delivered via `CMD 0xD6` and requested asynchronously via `EVENT 0xD7`.
* **Current Gravity Behavior (`Y`):**
  * **Fatal kill on `EVENT 0xD7` (`station.c` `mt7932_host_event`):** Whenever firmware emits unsolicited `EVENT 0xD7` requesting calibration for a channel, Gravity immediately calls `mt7932_host_fail()`, permanently latching the host failure flag and stopping all queues.
  * **Truncated scan preload (`eeprom.c` `mt7932_factory_upload_channel`):** When `preload = true`, Gravity sets `operation = 0` (`STA`) with `context/action = 1` and truncates the upload to **only the 2 GROUP records**, omitting INFO (`class 3`) and DPD (`class 2`) because issuing INFO/DPD under `action = 1` / `operation = 0` triggers a firmware assertion on the final DPD lane during band transitions.
  * **Broken 6 GHz ch 233 & 5 GHz ch 181 DPD lookup (`eeprom.c` `mt7932_factory_grid_center`, `mt7932_factory_profile`):** For 20 MHz channels in 5/6 GHz (except ch 2), Gravity looks up the containing 40 MHz grid center. Because 6 GHz ch 233 (`7115 MHz`) has no upper 40 MHz partner and 5 GHz ch 181 (`5905 MHz`) is outside `regions[]` (which ends at 177), Gravity rejects both channels and marks **6 GHz ch 233 permanently `IEEE80211_CHAN_DISABLED`**.
* **Required Hardware Behavior (`Z`):**
  * **Asynchronous `EVENT 0xD7` servicing:** `EVENT 0xD7` carries four 32-bit little-endian fields at payload offsets `0x00` (DBDC index), `0x04` (DBDC enable), `0x08` (band: `0=2G, 1=5G, 2=6G`), and `0x0C` (channel number). The host must respond via `CMD 0xD6` (`context/action = 1`, `operation/module = 0xFF`) sending the channel's **Group (`class 1`) + Info (`class 3`) + DPD (`class 2`)** blocks with `selector = (dbdc_en << 16) | (band << 12) | ch` (and original unremapped channel in `selector` bits `[24:17]` on DPD).
  * **Preload sequence (`CMD 0xD6`):** Preloading a channel before tuning/scanning uses header byte `3` (`context/action`) = **`10` (`0x0A`)** and header byte `1` (`operation/module`) = **`3`**, with `selector` bit `31` set on DPD, uploading the full **Group (`class 1`) + Info (`class 3`) + DPD (`class 2`)** set cleanly across band transitions without triggering the `action = 1` operating-context assertion.
  * **DPD channel remapping:** Always preserve the unremapped channel number in `selector` bits `[24:17]` (`(orig_ch & 0xFF) << 17`), then remap the DPD bank lookup channel as:
    * **6 GHz ch 233 (`7115 MHz`) -> ch 227 (`7085 MHz`)**
    * **5 GHz ch 181 (`5905 MHz`) -> ch 175 (`5875 MHz`)**
    * **6 GHz ch 2 (`5935 MHz`) -> direct (no remap)**
    * All other 5/6 GHz 20 MHz primary channels -> containing 40 MHz pair center (`ch + 2` or `ch - 2`).

---

### 4. BSS Information (`CMD 0x12`): WEP-Enabled Default, CCK 1 Mbps Rate, and 2.4 GHz PHY Mask on 6 GHz

* **Hardware Feature (`X`):** 116-byte `CMD 0x12` (`SET_BSS_INFO`) configuring BSS encryption state, authentication mode, hardware default rate, allowed PHY types, and DBDC band assignment.
* **Current Gravity Behavior (`Y`):** In `firmware.c` (`mt7932_bss_update`):
  * Leaves `enc_status` (offset `0x36`) = **`0`**. In the MT7932 flat ABI, `0` is **`WEP_ENABLED`**, not open/disabled (`1`) and not CCMP (`6`) or GCMP (`8`).
  * Leaves `auth_mode` (offset `0x35`) = **`0`** (`OPEN`) even on WPA3-SAE / OWE 6 GHz BSSes.
  * Leaves `default_fixed_rate` (offsets `0x32..0x33`) = **`0x0000`** (**CCK 1 Mbps**, which is invalid on 6 GHz and 5 GHz).
  * Hardcodes `phy_type_set` (offset `0x37`) = **`0x7F`** (enables 2.4 GHz HR-DSSS/ERP, HT, and VHT on 6 GHz).
  * Leaves `dbdc_band` (offset `0x5A`) = `0` and `reserved_5e` (offsets `0x5E..0x5F`) = `0`.
* **Required Hardware Behavior (`Z`):**
  * **`enc_status` (`0x36`):** `1` = encryption disabled (open), `0` = WEP, `4` = TKIP, **`6` = CCMP** (WPA2/WPA3-SAE), **`8` = GCMP-128/256** (WPA3). Never leave `0` on a non-WEP BSS.
  * **`auth_mode` (`0x35`):** `0` = Open, `6` = WPA2/WPA3-SAE (STA BSS; SAE maps to `6`), `7` = WPA2-PSK (or P2P CCMP), `12` = OWE.
  * **`default_fixed_rate` (`0x32..0x33`):** Hardware rate code of the lowest BSS basic rate, defaulting to **`0x004B` (OFDM 6 Mbps)** on 5 GHz and 6 GHz (never `0x0000`).
  * **`phy_type_set` (`0x37`):** Negotiated PHY bitmask only — on 6 GHz set **`0x48` (`BIT(3)` 5/6 GHz OFDM `| BIT(6)` HE)**; do not set 2.4 GHz CCK/ERP (`BIT(0..2)`), HT (`BIT(4)`), or VHT (`BIT(5)`) on 6 GHz.
  * **`dbdc_band` (`0x5A`):** Set to **`4` (`AUTO`)** unless explicitly pinning a DBDC band.

---

### 5. MU-EDCA (`CMD 0xB0`) & WMM EDCA (`CMD 0x1D`): Corrupted AIFSN and Dropped Dynamic Updates

* **Hardware Feature (`X`):** 802.11ax MU-EDCA (`CMD 0xB0`, 72 bytes) and WMM EDCA (`CMD 0x1D`, 44 bytes) queue parameter programming.
* **Current Gravity Behavior (`Y`):** In `mcu.c` (`mt7932_mcu_set_tx`), `main.c` (`mt7932_bss_info_changed`), and `mt792x_core.c` (`mt792x_conf_tx`):
  * **Corrupted MU-EDCA `aifsn` and missing `acm`:** `mcu.c:443` copies the raw `aifsn` field of `ieee80211_he_mu_edca_param_ac_rec` directly into `req_mu.edca[].aifsn` and leaves `acm = 0`. In the 802.11ax MU-EDCA Parameter Set IE (and mac80211's record), that byte is the combined `ACI/AIFSN` octet (`bits [6:5]` = ACI, `bit 4` = ACM, `bits [3:0]` = AIFSN). Consequently, Gravity transmits invalid AIFSN values **`0x20 | aifsn` (32+)** for BK, **`0x40 | aifsn` (64+)** for VI, and **`0x60 | aifsn` (96+)** for VO on every 6 GHz AP advertising MU-EDCA!
  * **Dynamic EDCA / MU-EDCA updates never sent:** `mt792x_conf_tx()` only caches `queue_params` without sending an MCU command, and `mt7932_bss_info_changed()` only calls `mt7932_mcu_set_tx()` when `BSS_CHANGED_QOS` is set. When a 6 GHz AP updates WMM or MU-EDCA parameters via beacons, mac80211 invokes `.conf_tx()` without toggling `BSS_CHANGED_QOS`, so firmware never receives the new parameters.
  * **WMM EDCA (`CMD 0x1D`) minor issues:** The per-AC `acm` field is never copied from mac80211's queue parameters, and zero-value fallbacks for `cw_min`/`cw_max` write log2 exponents (`5`, `10`) instead of raw contention window values (`15`/`31`, `1023`).
* **Required Hardware Behavior (`Z`):**
  * **`CMD 0xB0` AC entries (4 × 8 bytes, ordered `0=BE, 1=BK, 2=VI, 3=VO`):**
    * `cw_min = ecw_min_max & 0x0F`
    * `cw_max = (ecw_min_max >> 4) & 0x0F`
    * **`aifsn = aci_aifsn & 0x0F`** (4-bit AIFSN only)
    * **`acm = (aci_aifsn >> 4) & 0x01`**
    * `timer = mu_edca_timer`
    * When MU-EDCA is inactive/reset, use `{ cw_min=15, cw_max=15, aifsn=0, acm=0, timer=255 }`.
  * **Update trigger:** Re-send `CMD 0x1D` and `CMD 0xB0` whenever EDCA or MU-EDCA parameters change (including beacon-driven `.conf_tx()` updates), not solely on `BSS_CHANGED_QOS`.
  * **`CMD 0x1D` fields:** `cw_min` and `cw_max` are raw contention windows `(1 << ECW) - 1`; populate `acm` from the AC's admission-control bit.

---

### 6. 6 GHz & HE Capability Advertisement Mismatches

* **Hardware Feature (`X`):** Station HE Capabilities IE and HE 6 GHz Band Capabilities IE advertised in association requests, aligned with hardware RX buffer / MDP limits and PHY capabilities.
* **Current Gravity Behavior (`Y`):** In `init.c` (`mt7932_mac_init`, `mt7932_set_stream_he_caps`, `mt7932_register_device`) and `mt792x_connac2_mac.c` (`mt792x_connac2_init_he_caps`):
  * **Oversized 6 GHz Max MPDU Length (`11454` B):** Sets `VHT_CAP_MAX_MPDU_LENGTH_11454` (`2`) on 5 GHz, which `mt792x_connac2_init_he_caps()` copies directly into `he_6ghz_capa` `MAX_MPDU_LEN = 2` (11454 bytes) — even though `MT_MDP_DCR1_MAX_RX_LEN` is configured to `1536` and MT7932 hardware advertises **3895 bytes (`0`)**. On 6 GHz, APs respond by sending multi-frame A-MSDUs up to 11454 bytes that exceed the RX/MDP path limit and stall or drop downlink frames.
  * **Illegal HE STBC advertisement:** `mt792x_connac2_init_he_caps()` sets `STBC_TX_UNDER_80MHZ`, `STBC_RX_UNDER_80MHZ`, and `NDP_4x_LTF_AND_3_2US` in `phy_cap_info[2]`, which `mt7932_set_stream_he_caps()` does not clear — even though MT7932 disables HE STBC TX and RX.
  * **Missing antenna-pattern consistency bits:** `he_6ghz_capa` omits `TX_ANTPAT_CONS` and `RX_ANTPAT_CONS` (`0x0600`) because 5 GHz `vht_cap.cap` does not set `VHT_CAP_TX/RX_ANTENNA_PATTERN`.
  * **Stripped HE SU Beamformee:** `mt7932_set_stream_he_caps()` strips `SU_BEAMFORMEE`, `NG16`, and `CODEBOOK_42_SU` because peer PFMU/TxBF state is unconfigured, whereas hardware supports HE SU beamformee reception.
* **Required Hardware Behavior (`Z`):**
  * **HE 6 GHz Band Capabilities (`u16`):** Advertise **`0x0638`**: `MIN_MPDU_START = 0` (no restriction), `MAX_AMPDU_LEN_EXP = 7`, **`MAX_MPDU_LEN = 0` (3895 bytes)**, `TX_ANTPAT_CONS = 1`, `RX_ANTPAT_CONS = 1`.
  * **HE PHY Capabilities byte 2 (`phy_cap_info[2]`):** Clear `STBC_TX_UNDER_80MHZ`, `STBC_RX_UNDER_80MHZ`, `STBC_TX_ABOVE_80MHZ`, and `STBC_RX_ABOVE_80MHZ` (hardware advertises `0xC0`: `UL_MU_FULL_MU_MIMO | UL_MU_PARTIAL_MU_MIMO` only in byte 2).

---

## High Deltas

### 7. `CMD 0xFC` Zeroes `SCO` on 80/160 MHz & Non-Native Monitor/P2P Channel-Switch Path

* **Hardware Feature (`X`):** Operating channel width/offset consistency across channel-tuning commands (`CMD 0xFC`, `CMD 0x19`, `CMD 0x1C`), BSS role selection, and AP Channel Switch Announcement (CSA) handling.
* **Current Gravity Behavior (`Y`):** In `station.c` (`mt7932_host_build_fc0`, `mt7932_host_set_monitor`, `mt7932_host_receive_mode`, `mt7932_host_init_wiphy`) and `station.h`:
  * `mt7932_host_build_fc0()` only sets `secondary_channel_offset` when the channel width is `NL80211_CHAN_WIDTH_40`. On **80 MHz and 160 MHz** channels (virtually all 6 GHz links), `CMD 0xFC` sends **`SCO = 0` (SCN)**, disagreeing with `CMD 0x19` (`SET_RLM`) and `CMD 0x1C` (`CH_PRIVILEGE`).
  * Runs the infrastructure station on `BSS 1` (`NETWORK_P2P`, `STA_TYPE_P2P_AP = 0x42`) and toggles `CMD 0xFC` (`SET_MONITOR`) plus MCU `REG_READ`/`REG_WRITE` overrides of `MT_MDP_DCR0`, `MT_WF_RFCR(0)`, and `MT7932_MDP_BNRCFR0` for normal tuning and RX mode changes (working around `CMD 0xFC` clearing `DAMSDU_EN`).
  * Clears `WIPHY_FLAG_HAS_CHANNEL_SWITCH` and never issues CSA notifications (`CMD 0xEA` sub-ID `0x4A`), so AP-initiated 6 GHz channel switches fail or disconnect.
* **Required Hardware Behavior (`Z`):**
  * Always populate `secondary_channel_offset` (`1 = SCA`, `3 = SCB` for the primary 40 MHz pair) on **40, 80, and 160 MHz** channels in `CMD 0xFC` as well as `CMD 0x19` and `CMD 0x1C`.
  * Infrastructure station operation belongs on `BSS 0` (`NETWORK_AIS`, `STA_TYPE_INFRA_AP = 0x41`); `CMD 0xFC` is intended only for sniffer/monitor mode, not routine STA channel retuning or RX-mode switching.
  * Support CSA transitions so 6 GHz channel switches update calibration, RLM, and BSS state cleanly.

---

### 8. Peer STA Record (`CMD 0x13`): Legacy RTS Policy, Disabled TX A-MSDU-in-A-MPDU, Unset Byte `0x7D`, and Asymmetric BA Window

* **Hardware Feature (`X`):** 200-byte `CMD 0x13` (`UPDATE_STA_RECORD`, version `1`) configuring peer RTS bandwidth policy, aggregation/A-MSDU offload, and HE BA window sizes.
* **Current Gravity Behavior (`Y`):** In `firmware.c` (`mt7932_sta_update`) and `init.c`:
  * Hardcodes `rts_policy` (`0x44`) = **`3` (`LEGACY`)**, disabling dynamic/static bandwidth RTS/CTS signaling on 40/80/160 MHz 6 GHz channels.
  * Leaves `tx_amsdu_in_ampdu` (`0x80`) = `0` and `tx_max_amsdu_len` (`0x84`) = `0`.
  * Leaves byte `0x7D` (`unknown_7d`) = `0`.
  * Caps `ba_window.he.rx` (`0x5E`) to `64` (`IEEE80211_MAX_AMPDU_BUF_HT`) while setting `ba_window.he.tx` (`0x5C`) to `256`.
  * Leaves `traffic_type` (`0x46`), `tx_greenfield` (`0x47`), `tx_sgi` (`0x48`), `tx_stbc` (`0x49`), and `unknown_58` (peer flags at `0x58`) at `0`.
* **Required Hardware Behavior (`Z`):**
  * **`rts_policy` (`0x44`):** `2` (Dynamic BW RTS) or `1` (Static BW RTS) when bandwidth-signaled RTS/CTS is active; `3` only when disabled.
  * **`tx_amsdu_in_ampdu` (`0x80`) & `tx_max_amsdu_len` (`0x84`):** Enable `tx_amsdu_in_ampdu = 1` for HE/VHT peers with `tx_max_amsdu_len = 0x2000` (8192 bytes, bounded by peer capability).
  * **Byte `0x7D`:** Unconditionally set to **`1`** on `CMD 0x13` v1 records.
  * **HE BA window (`0x5C` TX, `0x5E` RX):** Symmetric HE BA window sizing (up to 256; `0` selects firmware default).

---

### 9. WPA3 / PMF / 6 GHz Cipher & Key Offload Gaps (`CMD 0x07`, `CMD 0x08`)

* **Hardware Feature (`X`):** Hardware key table (`CMD 0x07` add/remove key, `CMD 0x08` default key ID) and PMF/WPA3 cipher support (mandatory on 6 GHz).
* **Current Gravity Behavior (`Y`):** In `station.c` (`mt7932_host_set_key`, `mt7932_host_init_wiphy`) and `pci_mac.c` (`mt7932e_tx_prepare_skb`):
  * Only advertises `CCMP-128` and `BIP-CMAC-128`; omits **`GCMP-128`, `GCMP-256`, `CCMP-256`, `BIP-GMAC-128`, and `BIP-GMAC-256`**, preventing association with WPA3-Enterprise 192-bit or GCMP-256 6 GHz APs.
  * Rejects **all GTK keys** (never installs group keys in hardware and never sends `CMD 0x08`).
  * Installs BIP-CMAC-128 IGTK (`keyidx 4/5`) via `CMD 0x07` on `SET_KEY`, returns `-EOPNOTSUPP` to retain software BIP RX, and **never sends `add = 0` on `DISABLE_KEY`**, leaving stale IGTK state in firmware across key rotations and roams.
  * Sets `IEEE80211_KEY_FLAG_SW_MGMT_TX` on PTK and reroutes software-encrypted robust management frames onto `global_wcid` (`MT7932_MGMT_WCID`, `sta = NULL`), bypassing peer WTBL rate control, HE/QoS state, and TX power tracking.
* **Required Hardware Behavior (`Z`):**
  * Advertise and offload CCMP-128/256, GCMP-128/256, and BIP-CMAC/GMAC keys via `CMD 0x07`.
  * Offload **GTK** via `CMD 0x07` (group key type `0`, BMC WLAN index) paired with 4-byte `CMD 0x08` (byte `0`: BSS index, byte `1`: key ID, byte `2`: unicast flag, byte `3`: multicast flag).
  * Remove IGTK entries cleanly via `CMD 0x07` (byte `0` add/remove = `0`) on `DISABLE_KEY` / teardown.
  * Transmit unicast PMF robust management frames on the peer WCID with hardware management-frame protection enabled (byte `0x0F` = `1`).

---

### 10. HE Spatial Reuse Parameters (`CMD 0xB1`) Missing

* **Hardware Feature (`X`):** 60-byte `CMD 0xB1` programming OBSS-PD Spatial Reuse thresholds and SRG BSS-color / partial-BSSID bitmaps from the AP's HE Spatial Reuse Parameter Set IE (Extension ID `0x27`).
* **Current Gravity Behavior (`Y`):** Gravity never parses the Spatial Reuse Parameter Set IE and never transmits `CMD 0xB1`.
* **Required Hardware Behavior (`Z`):** Whenever an HE/6 GHz AP advertises or changes its Spatial Reuse Parameter Set IE, transmit `CMD 0xB1` (60 bytes):
  * `0x00..0x03`: reserved (`0`)
  * `0x04`: `u8 bss_idx`
  * `0x05`: `u8 sr_control`
  * `0x06`: `u8 non_srg_obss_pd_max_offset` (0 if `sr_control` bit 2 clear)
  * `0x07`: `u8 srg_obss_pd_min_offset` (0 if `sr_control` bit 3 clear)
  * `0x08`: `u8 srg_obss_pd_max_offset` (0 if `sr_control` bit 3 clear)
  * `0x09..0x0B`: reserved (`0`)
  * `0x0C..0x13`: `__le64 srg_bss_color_bitmap`
  * `0x14..0x1B`: `__le64 srg_partial_bssid_bitmap`
  * `0x1C..0x3B`: reserved (`0`, 32 bytes)

---

### 11. 6 GHz Scanning Architecture & RX Packet Filter (`CMD 0x03`, `CMD 0x0A`)

* **Hardware Feature (`X`):** 6 GHz channel discovery (PSC, Reduced Neighbor Report / RNR, FILS, unsolicited probe responses) and RX packet filter (`CMD 0x0A`, 68 bytes).
* **Current Gravity Behavior (`Y`):**
  * Clears `WIPHY_FLAG_SPLIT_SCAN_6GHZ` and runs mac80211 software scanning across all 59 6 GHz channels (~120–150 ms dwell each = multi-second off-channel interruptions) using ROC + `CMD 0xFC` + `RFCR`/`BNRCFR0` MMIO edits. `MT7932_CMD_SME_RNR` (`0x60EA`) is defined in `mcu.h` but never used.
  * `mt7932_mcu_set_rxfilter()` (`mcu.c`) ignores all caller filter flags and unconditionally writes `0x6000000F` into `CMD 0x0A`.
* **Required Hardware Behavior (`Z`):**
  * Firmware-offloaded scanning (`CMD 0x03`) handles 6 GHz PSC/RNR discovery and per-channel RF calibration transitions natively without host-side `CMD 0xFC`/MMIO manipulation.
  * `CMD 0x0A` (68 bytes) configures packet filter bits `[3:0]` (directed, multicast, all-multicast, broadcast) while preserving firmware policy bits `[31:28]` rather than ignoring caller filter updates.

---

## Medium / Edge-Case Deltas

### 12. 6 GHz Channel 2 (`5935 MHz`) and 5 GHz Channel 181 (`5905 MHz`)

* **Hardware Feature (`X`):** Full regulatory channel coverage including 6 GHz ch 2 (`5935 MHz`), 6 GHz ch 233 (`7115 MHz`), and 5 GHz ch 181 (`5905 MHz`), plus RX descriptor v2 channel reporting (`rxd[3]` byte `0x0D`).
* **Current Gravity Behavior (`Y`):**
  * `mt76_channels_6ghz` omits 6 GHz channel 2 (`5935 MHz`).
  * `mt7932_factory_grid_center()` rejects 6 GHz ch 233 (when looking up a 40 MHz DPD bank) and 5 GHz ch 181 (`regions[]` stops at 177).
  * `mt792x_get_status_freq_info()` decodes RXD `chfreq > 180` as 6 GHz `(chfreq - 181) * 4 + 1` (covering standard 6 GHz channels `1, 5, ..., 233`, with no encoding for 6 GHz ch 2 or 5 GHz ch 181).
* **Required Hardware Behavior (`Z`):**
  * Support 6 GHz ch 2 (`5935 MHz`, direct 20 MHz DPD bank, no remap), 6 GHz ch 233 (DPD bank remapped to ch 227), and 5 GHz ch 181 (DPD bank remapped to ch 175).

---

## Verified Matching Areas (Already Correct in Commit `cda11418bc87`)

To avoid duplicate effort, the following areas were audited and confirmed to already match MT7932 hardware expectations in `cda11418bc87`:
* **`CMD 0x19` (`SET_RLM`) & `CMD 0x1C` (`CH_PRIVILEGE`) primary-40 MHz `SCO`:** `mt7932_fill_rlm()` uses `cfg80211_chandef_primary(ch, NL80211_CHAN_WIDTH_40, NULL)`, producing the correct primary-40 MHz `SCO` on 6 GHz 40/80/160 MHz channels. (Only `CMD 0xFC` still drops `SCO` to `0` on 80/160 MHz — see Delta #7.)
* **`CMD 0x13` (`UPDATE_STA_RECORD`) v1 framing and HE field offsets:** `version = 1`, `bmc_wlan_idx = 0xFF`, `tx_ampdu = 1`, `rx_ampdu = 1`, `rx_amsdu_in_ampdu = 1`, `ba_window.he` (`0x5C` TX, `0x5E` RX), `he_mac` (`0x88`), `he_phy` (`0x8E`), `he_mcs` (`0x9C`), and `he_6ghz_cap` (`0xA8`) match hardware offsets.
* **`CMD 0x1D` (`UPDATE_WMM_PARMS`) AC ordering and trailer layout:** `to_aci[] = {1, 0, 2, 3}` reverses `mt76_connac_lmac_mapping()` into hardware `[BE, BK, VI, VO]` order, and trailer bytes `0x28..0x2A` (`bss_idx, qos, wmm_idx`) match hardware layout.
* **OCA2 5 GHz / 6 GHz frequency-to-group tables:** Both `mt7932_factory_group_limits[]` (groups 1..23) and `mt7932_factory_wide_centers[]` (160 MHz groups 24..34) match hardware group boundaries exactly.
* **RX descriptor v2 6 GHz band split (`chfreq > 180`):** `mt792x_get_status_freq_info()` matches hardware band classification for 2.4 GHz (`< 15`), 5 GHz (`15..180`), and standard 6 GHz channels (`181..239` -> channels `1, 5, ..., 233`).

---

## Misnamed / Wrong Constants in `mt7932/mcu.h`

| Current Name / Value | What Is Wrong |
|---|---|
| `MT7932_CHANNEL_PASSIVE` (`BIT(8)`) | `BIT(8)` (`0x100`) in `CMD 0x0F` per-channel flags means **`NO_160MHZ`**, not passive/`NO_IR`. |
| `MT7932_DOMAIN_HAS_DFS_REGION` (`BIT(0)`) | `BIT(0)` in `CMD 0x0F` header byte `7` is an **FCC-only** flag (`region == 1`), not a generic "has any DFS region" bit. |
| `MT7932_POWER_WIRE_FORMAT` (`0x0A`) | Not a single format constant: byte `1` of `CMD 0x5D` is a bitfield (`BIT(1)` per-rate table, `BIT(2)` VLP table, `BIT(3)` 1SS/1T bitmap valid, `GENMASK(6, 4)` 6 GHz power mode `0=SP / 1=LPI / 2=VLP`), and `0x0A` hardcodes SP mode with a zeroed bitmap. |
| `MT7932_BASIC_CONFIG_INITIALIZER` `unknown_extension[8]` (`2`) | Byte `0x14` of `CMD 0x02` is `rx_max_mpdu_len` (`0` = 3895 B, `1` = 7991 B, `2` = 11454 B); hardcoding `2` advertises 11454 B against a 3895 B RX/MDP path. |

