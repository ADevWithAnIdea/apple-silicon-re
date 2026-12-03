# J604 (MacBook Pro 14", base M4) — what it needs

**Label:** clean-room — facts only, no implementation. Companion to
`T6040_vs_T6041_Delta.md` and `J614_vs_J616_Board_Delta.md`.

**Identity:** J604 = Mac16,1, SoC **T8132** (base M4), acoustic ID 30.

**Evidence:**

| Tag | Source |
|---|---|
| [S] | Static 26.6.2 IPSW DTs for J604, J614c and J715 |
| [F] | Per-board IPSW firmware |
| [A] | Audio reference corpus (`out/apple_audio`) |
| [2°] | aurora's J604 tree and bootloader (their tree says it was wired from a live 27.0 J604 ADT, which we don't have) |

## 0. Short answer: no, it isn't "M4 + J614"

J604 shares the **14" chassis, panel and speaker transducers** with J614. Electrically,
though, it's **its own board**: in its I2C bus assignments, PMICs, Wi-Fi module, port
wiring, SD reader, and trackpad/Touch ID firmware it is closer to the M4 MacBook Airs
(J713/J715) than to J614.

The right composition is:

> **gravity T8132 SoC support** (exists) **+ the T8132 laptop pieces gravity already has for
> J713/J715** + **J604 board data** (below), borrowing from J614 only the panel geometry
> and the speaker protection constants.

**Gravity today:** `t8132-j604.dts` is minimal. It has the shared T8132 laptop include,
the keyboard backlight on fpwm1, and the third USB-C port (hpm3 → ATC3/dwc3_3). There's
no audio, HDMI, SD, Wi-Fi board type, trackpad firmware or Touch ID description.

**Bootloader:** T8132 is already supported, and nothing J604-specific was found that
needs new bootloader logic. [2°] flags three behaviours worth knowing (§7).

## 1. What J604 shares with J614 (reuse)

| Item | Value | Source |
|---|---|---|
| Panel | 3024 × 1964, 254 ppi, 302 × 196 mm, 189 mm below the notch (`artwork-device-subtype` 1964 on both) | [S][2°] |
| Speaker transducers / protection | AID 30 constants are **numerically identical** to J614's AID 34 (woofers 130 °C, 3.2 Ω, 28.09/34.43 °C/W, 3.05/192.45 s; tweeters 140 °C, 3.2 Ω, 34.50/48.20 °C/W, 2.31/61.40 s) | [A] |
| Amp type / count / addresses | six SN012776 at 0x38–0x3d, codec CS42L84 at 0x4b. **Position map is the same as J614**: 0x38/0x39/0x3a = L woofer 1 / L woofer 2 / L tweeter, 0x3b/0x3c/0x3d = R. It differs from J715's. | [A] |
| Port set | 3× USB-C, HDMI, SDXC, MagSafe, headphone jack (but wired differently, §3) | [S] |
| Keyboard backlight | PWM-driven | [S] |

## 2. What differs from J614: audio wiring

| | J604 | J614{s,c} |
|---|---|---|
| Amp bus | **all six on i2c3** | split: L on i2c1, R on i2c3 |
| Codec bus | **i2c1** | i2c2 |
| Amp IRQ | AP GPIO **14**, level low | AP GPIO 55 |
| Codec IRQ | AP GPIO **98** | AP GPIO 106 |
| Amp reset / SDZ | AP GPIO **0x0f** | AP GPIO 0x36 |
| Speaker-ID strap GPIOs | **4 / 13** | 52 / 53 |
| Sense slots | from the ADT `speaker-config` (amp *i* at bytes 4*i* and 4*i*+2) [2°] | same scheme |
| Audio path | T8132 audio stack (as gravity's J715/J773g) | T604x AOP speaker path |

So the J616/J614 speaker driver data doesn't apply. J604 needs the **T8132 six-amp path**
(J715's topology) with **J604's position map and AID 30 constants**. Gravity's T8132
playback presets are currently J773g's (AID 36).

## 3. What differs from J614: ports and display

| | J604 | J614 |
|---|---|---|
| USB-C ports | ATC0, ATC1 (left), **ATC3** (right, hpm3 on `nub-spmi-a1`) | ATC0, ATC1, ATC2 (hpm2) |
| HDMI | **ATC2's DP PHY → crossbar → DP-to-HDMI converter at i2c0 0x08** (`pcon0`); hot-plug on AOP GPIO 41 [2°]; driven by **dispext0** [2°] | converter at i2c8 0x08 |
| External display processors | dcpext0, dcpext1 (T8132 has two) | up to four (T6041) |
| USB4/Thunderbolt | acio0, acio1, **acio3** | acio0–2 |
| Retimers | i2c2: atcrt0, atcrt1, atcrt3 | i2c6: three |
| ATC CIO calibration | per-board PHY tables in the ADT [2°] | ADT |

- Gravity's J604 tree already describes the ATC3 USB-C port.
- HDMI on J604 is a fixed DP route on ATC2, with no USB controller on that ATC [2°].

## 4. What differs from J614: other peripherals

| | J604 | J614 |
|---|---|---|
| Wi-Fi/BT module | **guam** (`brcm,board-type = apple,guam`) | mriya |
| Wi-Fi radio power | the J713's radio-port scheme (`/amfm function-reg_on`) [2°] | — |
| SD reader | GL9755 behind `apcie` pci-bridge2; card detect on i2c4; power from SMC (`sd_pwr_en`) [S][2°] | PCIe SD reader on apcie0 bridge1 |
| PMICs | **abbey** (main, `nub-spmi0`) + **club** (aux, `nub-spmi1`) | chapel/spitfire/portier (J614c) or abbey (J614s) |
| Trackpad firmware | own: `J604_Multitouch` / `InputDevice` / `MtpFirmware`, all different from J614's [F]; `tpmtfw-j604` [2°] | `tpmtfw-j614{s,c}` |
| Touch ID sensor | **R3 generation** (J613-era), SPI mode 1 (CPHA); the T8132 default is mode 2 for J713's V3 sensor [2°] | — |
| Display-temp sensors on spi4 | not present in the ADT | three TMP103 |
| Charger nodes | `smc-charger-util-3` | `-2` |
| Fans | single fan [2°] | dual |

## 5. Chassis-level parity

| Item | J604 vs J614 |
|---|---|
| Panel geometry, notch, ppi | same |
| Speaker protection constants | same (AID 30 = AID 34) |
| Speaker wiring, IRQs, reset GPIO | **different** |
| Wi-Fi module | **different** (guam) |
| Trackpad / Touch ID firmware | **different** |
| HDMI converter bus / ATC | **different** (i2c0, ATC2) |
| USB-C ATC set | **different** (0, 1, 3) |
| Fans | **different** (1 vs 2) [2°] |

## 6. Work list for J604 in gravity

All of this is DT and driver data; none of it is bootloader code.

1. **Audio:** six-amp T8132 path (as J715) on i2c3. Use J604's amp position map,
   IRQ GPIO 14, reset GPIO 0x0f and codec on i2c1, with the AID 30 protection constants
   (the same numbers as J614). Chassis name "J604".
2. **Panel:** 302 × 196 mm, adj 189 mm (as J614).
3. **HDMI:** dispext0 → ATC2 DP PHY → `pcon` at i2c0 0x08, HPD on AOP GPIO 41 [2°].
4. **Wi-Fi/BT:** board type `apple,guam`.
5. **SD reader:** GL9755 on pci-bridge2, SMC power-enable.
6. **Trackpad:** `tpmtfw-j604` firmware.
7. **Touch ID:** R3 sensor (SPI mode 1).
8. **Thermal/fan:** single fan.

## 7. Bootloader notes [2°]

- iBoot leaves J604's **MTP powered off**, unlike J713, where it is handed over running.
  Linux must cold-start it, with the MTP DART on stream 0 (as on M4 Pro/Max), and its DAPF
  filter must be programmed for a halted consumer.
- The ATC CIO (USB4) PHY calibration for J604's three Type-C PHYs comes from the ADT.
  [2°]'s boot chain doesn't forward it yet. Gravity forwards CIO4 PHY calibration through
  ADT node matching, so this should already be generic; verify on hardware.
- A live J604 ADT would confirm all [2°] rows. None is available here.
