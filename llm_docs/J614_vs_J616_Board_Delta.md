# J614{s,c} (MacBook Pro 14") vs J616{s,c} (MacBook Pro 16") — board delta

**Label:** clean-room — facts only, no implementation. The reference is J616c, which gravity
fully supports. Read with `T6040_vs_T6041_Delta.md`: together they cover all four
combinations.

| Board | Model | SoC | Acoustic ID | `board-id` |
|---|---|---|---|---|
| J614s | Mac16,8 | T6040 | 34 | 4 [2°] |
| J614c | Mac16,6 | T6041 | 34 | ? |
| J616s | Mac16,7 | T6040 | 35 | 6 [L] |
| J616c | Mac16,5 | T6041 | 35 | 6 [L] |

**Baseline:** macOS 26.6.2 (EmbeddedDeviceTrees-11156.160.23).

**Evidence**

| Tag | Source |
|---|---|
| **[S]** | Static IPSW DTs for J614s/J614c/J616s/J616c. The 14-vs-16 diff was taken within each SoC (J614c↔J616c and J614s↔J616s); both pairs give **the same key set**. |
| **[F]** | Per-board firmware files in the 26.6.2 IPSW, compared by hash and byte diff. |
| **[A]** | Our audio reference corpus (`out/apple_audio/09_calibration.md`, vendor-derived). |
| **[L]** | Live ADTs: J616c full, J616s redacted (node presence only). |
| **[2°]** | Secondary: the aurora tree and bootloader. Not confirmed in our ADTs; hints only. |

There is **no live J614s or J614c ADT** anywhere here.

---

## 0. Summary

The 14" and 16" boards are **electrically almost the same machine**.

- **Static DTs:** the node set is identical between 14" and 16" for both SoCs. Every
  `reg`, IRQ, GPIO, I2C/SPMI address and tunable matches. The whole 14-vs-16 property
  diff is 13 properties (§1).
- **What really differs:**
  - **speakers:** different transducers, so different protection constants (§2);
  - **panel:** size/resolution, plus its calibration file;
  - **trackpad:** firmware and config;
  - **Wi-Fi/BT module** variant;
  - **USB-PD controller firmware**;
  - **CPU power limits**;
  - per-board data blobs;
  - possibly **which external display processor drives HDMI** (§5).
- **Bootloader impact:** none of the 14-vs-16 differences need bootloader code. Gravity's
  bootloader never keys on board, and every board-varying value it forwards comes from
  the ADT.
  - J614 adds nothing beyond the SoC items in the T6040 doc.
  - The work is **DT and driver data**. Several of gravity's "t6041" files and one driver
    hard-code J616c values (§9).

---

## 1. Complete static-DT diff, 14" vs 16" [S]

Identical for the M4 Pro and M4 Max pairs. Everything not listed is identical, including
every node under `/arm-io`.

| Property | 14" (J614) | 16" (J616) | Meaning |
|---|---|---|---|
| root `compatible` / `model` / `target-type` | J614xAP, Mac16,6 / Mac16,8 | J616xAP, Mac16,5 / Mac16,7 | identity |
| `/product/audio acoustic-id` | **34** | **35** | speaker set and tuning (§2) |
| `/arm-io/wlan module-instance` | **mriya** | **hostomel** | Wi-Fi/BT module variant (§6) |
| `mtp-transport/multi-touch hid-merge-personality` | C1FD0,6 | C1FD2,2 | trackpad HID personality (§4) |
| `pmgr/clpc cpu-low-power-frequency-max` | (malformed in the dump) | 2808 | — |
| `pmgr/clpc pkg-power-limit-spl-cpu-c0` / `-gpu-c0` / `-t0` | 2805 / 4391 / 1355219 | 2988 / 4882 / 1505821 | 14" has lower sustained power limits |
| `pmgr/ppm cpms-dt-curve` | different | — | package thermal curve |
| `/arm-io/ans tunable-table-bundle` | foqjrcby | quwktnqt | NVMe tuning bundle name; ANS registers identical |
| `/product front-cam-offset-from-center` | 0x259e | 0x2ae1 | camera position; the sensor and ISP config are identical |
| `/product artwork-device-subtype`, `product-name`, `product-description`, `product-id` | 1964 … "14-inch" | 2234 … "16-inch" | identity. 1964/2234 are the panel heights in pixels. |

**Identical across 14"/16":**

- Every speaker amp node, ATC PHY tunables (byte-identical in all four), MTP, SPMI/HPM
  (USB-PD) nodes, PCIe, SD reader, HDMI converter, retimers.
- NFC (Stockholm), AOP, ISP `sensor-type`, fans, display nodes.

**So in the static DT these appear on both chassis:** the SD card reader, the HDMI
DisplayPort-to-HDMI converter, the three Type-C retimers, NFC, and the panel TCON on spi4.

---

## 2. Speakers

**Same amplifiers, same wiring, different transducers.**

**Identical on all four boards** [S][A]:

- Six SN012776 amps:

  | Bus | Address | Amp |
  |---|---|---|
  | i2c1 | 0x38 | L woofer 1 |
  | i2c1 | 0x39 | L woofer 2 |
  | i2c1 | 0x3a | L tweeter |
  | i2c3 | 0x3b | R woofer 1 |
  | i2c3 | 0x3c | R woofer 2 |
  | i2c3 | 0x3d | R tweeter |

- Codec at 0x4b on i2c2.
- Shared amp IRQ on gpio0 pin 55 (level low); codec IRQ on pin 106.
- Amp reset/SDZ on AP GPIO 0x36.
- Same TDM slots, frame and DMA channels (speaker TX ch 0, sense RX ch 1).
- Same amp analog gain setting.
- 12-channel V/I sense; closed-loop thermal protection; excursion protection disabled;
  2-variant speaker-ID strap.
- Per-unit calibration (`SpTS` / `SpGa`) comes from each Mac's own ADT/syscfg, as on J616c.

**Different** [A]: the protection constants, selected by acoustic ID.

| | J614 (AID 34) woofers ×4 | J614 tweeters ×2 | J616 (AID 35) woofers ×4 | J616 tweeters ×2 |
|---|---|---|---|---|
| t_limit | **130 °C** | 140 °C | 140 °C | 140 °C |
| t_headroom | 10 | 10 | 10 | 10 |
| tr_coil (°C/W) | **28.09** | **34.50** | 26.06 | 26.91 |
| tr_magnet (°C/W) | **34.43** | **48.20** | 25.55 | 23.93 |
| tau_coil (s) | **3.05** | **2.31** | 5.532 | 1.55 |
| tau_magnet (s) | **192.45** | **61.40** | 197.25 | 73.26 |
| z_nominal (Ω) | **3.2** | 3.2 | **2.7** | 3.2 |
| z_shunt (Ω) | 0.09 | 0.09 | 0.09 | 0.09 |
| Max steady power (derived) | **1.28 W** | **1.09 W** | 1.744 W | 1.770 W |
| Resistance acceptance window | 3.0–5.5 Ω | | 3.1–5.5 Ω | |
| Ramp-out | 0.015 s (woofers) / 0.020 s (tweeters) | | 0 | |

- AID 34 is numerically identical to the base-M4 14" (J604, AID 30). That's a useful
  cross-check: the J604 profile already exists.
- Running J616 constants on a J614 would allow roughly 35 % more steady power into the
  woofers (1.744 vs 1.28 W) and 60 % more into the tweeters. **J616 values must not be
  reused on J614.**
- Machine-driver identity: chassis name "J614" vs "J616", and acoustic ID 34 vs 35. Gravity
  already forwards the acoustic ID from the ADT into `/chosen`.
- macOS boot and attach chimes differ by chassis [F]. Irrelevant to Linux, but it
  confirms per-chassis acoustic tuning.

## 3. Panel / display

| | J614 | J616 |
|---|---|---|
| Native resolution | 3024 × 1964 | 3456 × 2234 |
| Pixel density | 254 ppi | 254 ppi |
| Physical size | **302 × 196 mm** | **346 × 223 mm** |
| Usable height below the notch | **189 mm** | **216 mm** |

- The notch is the same height in pixels (74) on both. [2°]
- Panel type is the same: mini-LED with the same TCON controller (Parade DP855 on spi4,
  CS on AP GPIO 34). [S][2°]
- Display calibration blob (`displaycalibration/J61x-dven`) is **per chassis**: same for
  s/c, different for 14 vs 16. [F]
- DCP block and DCP firmware are the same. The panel is described to the DCP by iBoot, so
  no extra bootloader work. The `disp0` timing and power-LUT properties are filled at
  runtime; gravity already exports the power-LUT from the ADT.
- Display carveout region-ids on J614: not observed (no live ADT); same firmware, so
  expected to match J616.

## 4. Keyboard / trackpad (MTP)

- MTP coprocessor, its DockChannel transport, addresses, IRQs and reset GPIO function
  names: identical across 14/16 [S].
  - The `function-afe-reset` / `function-stm-reset` names do differ, but that difference
    is between **SoCs**, not chassis.
- **Trackpad firmware differs per chassis** [F]. It's the same within s/c:

  | IPSW file | 14" vs 16" | s vs c |
  |---|---|---|
  | `J61xx_Multitouch` (the "tpmtfw" blob a kernel loads) | different | same |
  | `J61xx_InputDevice` | different | same |
  | `J61xx_MtpFirmware` | ~168 KB different | differs only in the 36-byte embedded client name (J614C vs J614S, …) |

  Firmware names follow the board: `tpmtfw-j614{s,c}` vs `tpmtfw-j616{s,c}`.
- `hid-merge-personality` differs (C1FD0,6 vs C1FD2,2) [S].
- [2°] The 16" trackpad needs a larger palm-rejection threshold (finger tool-major up to
  about 2475 on J616s). The 14" is not characterised.
- Touch ID (Mesa) sensor: same hardware and bus. Its calibration and sealed key are
  per-device anyway (per-board file names).

## 5. External display routing (HDMI)

The static DTs are identical, but **iBoot prunes display processors per board** at boot:

| Board | Surviving display processors | HDMI processor | Source |
|---|---|---|---|
| J616c | dcp + dcpext0–3 | dcpext0 (gravity's `t6041-hdmi.dtsi`) | [L] |
| J616s | dcp + dcpext0, dcpext1 | dcpext0 (same converter path as J616c) | [L redacted]; HDMI path [2°] |
| J614s | dcp + dcpext1, dcpext2 (**no dcpext0**) | **dcpext2**, via ATC3's display crossbar | [2°] |
| J614c | **unknown**: no ADT. [2°] borrows the J616c layout (HDMI on dcpext0) but calls it a guess. | | |

The HDMI path hardware is identical on all four: crossbar to ATC3's fixed DP PHY, then the
DP-to-HDMI converter on i2c8 at 0x08, with HDMI audio on `dp-audio`. Only the processor
feeding it may differ.

**A 14" DT must not assume dcpext0 drives HDMI.** Build the HDMI node from whichever
dcpext the ADT keeps. [2°] reports that J614s HDMI audio is `dp-audio3` (dcpext2's), and
J614s also needs the ATC3 tunables exported from the ADT before either HDMI processor
works.

## 6. Wi-Fi / Bluetooth

- Same PCIe port, same addresses, same wake GPIOs (WLAN host-wake AP 39, BT AP 40) [S].
- **Module variant differs:** `module-instance` is **mriya** (14") vs **hostomel** (16")
  [S]. This selects the Broadcom firmware/NVRAM board type (`apple,mriya` vs
  `apple,hostomel`). It's identical across s/c.

## 7. Power / thermal

- CLPC sustained power limits are lower on the 14" (CPU 2805 vs 2988, GPU 4391 vs 4882,
  package t0 1355219 vs 1505821, raw ADT units). The package thermal curve also differs [S].
  This is data only; Linux doesn't consume it today.
- All four offer High Power mode (macOS) [2°].
- Fans: dual fans on both chassis; SMC keys F0Ac/F1Ac [S][2°].
- Battery: different capacity, handled by SMC. [2°] uses the same `aon-ptd` battery record
  layout (IFtb, layout 1, slots 0x12–0x15) on J614c and J616s/c.

## 8. USB-C / USB-PD / ports

- Port set is the same on both chassis: 3× Thunderbolt Type-C, HDMI, SDXC, MagSafe,
  headphone jack.
- USB-PD controllers: same count and SPMI addresses (`nub-spmi-a0` hpm0/1/5, `nub-spmi-a1`
  hpm2) [S].
- ATC PHY tunables: byte-identical [S].
- **USB-PD controller firmware differs per chassis** (`Ace3/j614` vs `Ace3/j616`) [F].
  It lives on the controller; Linux doesn't load it.
- [2°] Type-C port-to-ACIO mapping is the same on J614s and J616s:

  | Port | ACIO |
  |---|---|
  | left back | ACIO0 |
  | left front | ACIO1 |
  | right | ACIO2 |

## 9. Where gravity hard-codes J616c today

These are the things to parameterise per board. None is bootloader code.

| Item | Where | 14" value |
|---|---|---|
| Speaker protection preset ("J616 AID35") and card name | `sound/soc/apple/aop_speaker.c` | AID 34 constants (§2), card "J614" |
| AOP audio chassis name | `t6041-j616c.dts` (`apple,chassis-name = "J616"`) | "J614" |
| Trackpad firmware | `t6041-mtp.dtsi` (`tpmtfw-j616c.bin`) | `tpmtfw-j614{s,c}.bin` |
| Wi-Fi/BT board type | `t6041-wireless.dtsi` (`apple,hostomel`) | `apple,mriya` |
| Panel size | `t6041-j616c.dts` (346 × 223, adj 216) | 302 × 196, adj 189 |
| HDMI processor | `t6041-hdmi.dtsi` (dcpext0) | J614s: dcpext2 [2°]; J614c unknown |

Everything else in gravity's J616c tree carries addresses and resources that are identical
on J614. They live in "t6041" include files but are really T604x-wide. The SoC differences
for the `s` boards are in the T6040 doc.

**Matrix**

| Board | SoC delta (other doc) | Board delta (this doc) |
|---|---|---|
| J616c | — (reference) | — |
| J614c | none | §2, §3, §4, §5 (unknown), §6 |
| J616s | T6040 | none, beyond its own dcpext set |
| J614s | T6040 | §2–§6 |

## 10. Open questions

1. A live J614s/J614c ADT: dcpext set and HDMI processor on J614c; display carveout
   region-ids; the J614c `board-id`.
2. 14" trackpad palm and size tuning.
3. The `cpu-low-power-frequency-max` value on J614. The static dump decodes it as a
   malformed string. Doesn't matter for Linux today.
