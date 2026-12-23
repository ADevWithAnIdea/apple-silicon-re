# Display Coprocessor Cross-SoC Wire ABI Deltas

> **Clean-Room Interface Specification — Safe for Untainted Implementation.**
> This document specifies wire-level RPC tag numbering, payload lengths, and per-SoC init-time quirk parameters only. It contains no vendor source code, no vendor symbol or module names, and no internal implementation details.

| Property | Value |
|---|---|
| **Subsystem** | Display Coprocessor (DCP) host-to-coprocessor (`Axxx`) and coprocessor-to-host (`Dxxx`) RPC wire ABI |
| **Verified Firmware Baselines** | System Software 26.6.2 (M1–M5 Pro/Max, A18 Pro); System Software 27.0.1 / 27.2 / 27.3 (M1–M6, A18 Pro) |
| **Design Rule** | Branch primarily on firmware/OS version; apply 3 narrow init-time quirks to abstract all cross-SoC differences |

---

## 1. Architectural Baseline: What Is Identical Across Every SoC

For any given firmware/OS release, **all Apple Silicon SoCs share the same wire ABI** across almost the entire display coprocessor interface:

- **Transport & Framing:** Identical mailbox transport, shared-memory RPC framing, and endpoint layout.
- **Core Service, Memory, Power, and Framebuffer Relays (`D400`–`D700`):** Identical 4CC tags and payload sizes across all 13 SoC families (M1 through M6 + A18 Pro).
- **Pipeline, Swap, Mode-Setting, and Property RPCs (`A100`–`A4xx`, `D100`–`D300`):** Identical 4CC tags and wire struct sizes across all 13 SoC families (including frame submission, surface mapping, and display mode control).
- **DisplayPort / HDMI / AV / Audio Proxy Channels:** Identical wire protocol across all 13 SoC families.

All cross-SoC wire ABI differences on a fixed firmware release are confined exclusively to the low-numbered **pipe-controller RPC range (`A000`–`A045` and `D000`–`D008`)**.

---

## 2. Minimal Cross-SoC Delta Matrix

Across all 13 SoCs, hardware falls into **4 wire-ABI quirk profiles**:

| Profile | SoCs | `A019`–`A045` Tag Shift | `D003` Out Size (26.6.2) | `D003` Out Size (27.x) | `D007` Callback | `D008` Callback |
|---|---|---|---|---|---|---|
| **M1–M3** | M1, M1 Pro/Max, M2, M2 Pro/Max, M3, M3 Pro, M3 Max | `0` (standard) | `60` B | `44` B | Display clock request (`in=8, out=4`) | Brightness/APL telemetry (`in=12, out=4`) |
| **M4–M5** | M4, M4 Pro/Max, M5, M5 Pro/Max | `0` (standard) | `60` B | `20` B | Display clock request (`in=8, out=4`) | Power-trace toggle (`in=4, out=0`) |
| **A18 Pro** | A18 Pro | **`-3`** (`A019+` shifted) | **`20` B** | `20` B | **Power-trace toggle (`in=4, out=0`)** | *(absent)* |
| **M6** | M6 | `0` (standard) | *(n/a)* | `20` B | Display clock request (`in=8, out=4`) | *(absent)* |

---

## 3. Detailed Wire Deltas and Init-Time Fixups

### 3.1 Delta 1: Host-to-Coprocessor `A019`–`A045` Shift (A18 Pro Only)

- **M1 through M6:** All host-to-coprocessor `A000`–`A044` (27.x) / `A000`–`A045` (26.6.2) RPCs have identical 4CC tags and input/output payload sizes on a given firmware release.
- **A18 Pro:** The three real-time bandwidth host-to-coprocessor RPCs are absent from the wire table:
  - `A019` — real-time bandwidth setup (`in=0, out=4`)
  - `A020` — real-time bandwidth update (`in=12, out=4`)
  - `A021` — real-time bandwidth writeback update (`in=8, out=4`)
- Because those three slots are removed rather than left as holes, **every subsequent `A0xx` tag shifts down by `3` on A18 Pro**:
  - Standard `A022` becomes `A019` on A18 Pro
  - Standard `A033` (notify-client mask update, `in=108, out=0`) becomes `A030` on A18 Pro
  - Standard `A036` (display-buffer info query, `in=44, out=44`) becomes `A033` on A18 Pro
  - Standard `A044` (external display clock info update, `in=8, out=4`) becomes `A041` on A18 Pro
- **Init-time fixup:** Set `bool omit_rtbw_rpcs = true` for A18 Pro. When invoking logical pipe-controller RPCs:
  - Skip/no-op logical `A019`–`A021`.
  - For any logical tag `A0NN` with `NN >= 22`, emit `A0(NN - 3)` on the wire.

---

### 3.2 Delta 2: Coprocessor-to-Host `D003` (Real-Time Bandwidth Setup) Reply Size

- **Wire contract:** Coprocessor invokes `D003` during initialization with a `4`-byte input buffer (pipe instance ID) and expects a fixed-size output struct containing a `4`-byte leading status word followed by bandwidth/clock dashboard configuration fields.
- **Expected `out_len` by `(firmware version, SoC)`:**
  - **26.6.2:** `60` bytes on M1–M5 (all M-series); `20` bytes on A18 Pro.
  - **27.0.1 / 27.2 / 27.3:** `44` bytes on M1–M3; `20` bytes on M4, M4 Pro/Max, A18 Pro, M5, M5 Pro/Max, and M6.
- **Init-time / runtime fixup:** Configure `rtbw_setup_out_len` (`60`, `44`, or `20`) from `(firmware_version, soc_profile)`—or, if returning an unsupported/stub status, size the reply buffer dynamically to the `out_len` requested in the incoming `D003` RPC frame so the coprocessor's length check never rejects the reply.

---

### 3.3 Delta 3: Coprocessor-to-Host `D007` and `D008` Callback Dispatch

`D000`–`D002` (boot/power lifecycle signals), `D004`–`D005` (memory-controller replay/BICS notifications, `in=8, out=0`), and `D006` (frame-sync properties, `in=84, out=80`) are identical across all 13 SoCs.

Only `D007` and `D008` vary by SoC generation (and are consistent across 26.6.2 and 27.x):

1. **Display clock request (`in=8` u64 clock frequency, `out=4` status):**
   - Bound to **`D007`** on **M1–M3, M4–M5, and M6**.
   - **Absent** on **A18 Pro** (clock/perf-state requests are handled via the hardware dashboard instead of an RPC callback).
2. **Brightness / average-pixel-level telemetry callback (`in=12`, `out=4`):**
   - Bound to **`D008`** on **M1–M3** only.
   - **Absent** on M4, A18 Pro, M5, and M6.
3. **Power-trace enable toggle (`in=4` bool, `out=0`):**
   - Bound to **`D008`** on **M4, M4 Pro/Max, M5, and M5 Pro/Max**.
   - Bound to **`D007`** on **A18 Pro** (shifted down by 1 due to absence of the display clock request callback).
   - **Absent** on **M1–M3** and **M6**.

- **Init-time fixup:** Register the `D007`/`D008` callback slots at init from the SoC profile table above. Both `brightness_apl_cb` and `power_trace_cb` are non-critical telemetry/tracing callbacks that may be acknowledged cleanly with success/no-op on hosts that do not consume them, provided the exact `in_len`/`out_len` wire contract is honored.

---

## 4. Recommended Driver Initialization Pattern

```text
1. Select primary RPC ABI table by firmware/OS version (e.g., 26.6.2 vs 27.x).
2. Overlay 3 SoC-profile fixups at probe/init time:
   - a0xx_rtbw_shift:      -3 for A18 Pro (skipping logical A019..A021), 0 for all M1..M6
   - d003_out_len:         20 | 44 | 60 bytes per Section 2 (or honor incoming frame out_len)
   - d007 / d008 handlers: bind from Section 2 table (M1-M3, M4-M5, A18 Pro, M6)
```

No other SoC-specific wire ABI branches are required for core display operation across M1 through M6 and A18 Pro.
