# Secure Enclave Processor (SEP) Complete Endpoint Protocol Specification

> **Document Type:** Clean-Room Hardware & Mailbox Protocol Specification
> **Target Generations:**
> - **Legacy Generation (A7-class / 2015–2016 Enclave Firmware)** — historical baseline
> - **Generation 13.5 (M1 & M2 Families)** — System Software 13.5 (Build `22G74`; M1, M1 Pro/Max/Ultra, M2, and M2 Pro/Max/Ultra wire-identical across all enclave services)
> - **Generation 14.8.3 (M3 Family)** — System Software 14.8.3 (Build `23J220`; M3, M3 Pro, and M3 Max wire-identical across all enclave services)
> - **Generation 26.6.2 (M4-class & A18 Pro)** — System Software 26.6.2
> - **Generation 27.x (M5 & M6)** — System Software 27.2 / 27.3 (M5 and M6 wire-identical across all enclave services)

---

## 1. Architectural Overview & Common Transport Layer

Every host-to-enclave interaction travels over a bidirectional 64-bit hardware mailbox FIFO paired with per-endpoint Out-Of-Line (OOL) shared memory buffers mapped through the enclave I/O MMU.

### 1.1 Base 64-Bit Mailbox Message Layout

Unless an endpoint defines a custom bitfield layout (noted per endpoint below), the 64-bit little-endian mailbox word is structured as:

| Bit Range | Width | Standard Field | Notes |
| --- | --- | --- | --- |
| `[7:0]` | 8 bits | `endpoint` | Target or source numeric endpoint identifier (`0x00`–`0xFF`) |
| `[15:8]` | 8 bits | `tag` / `subop` | Transaction tag, request kind, or endpoint-specific sub-opcode |
| `[23:16]` | 8 bits | `opcode` / `len_lo` | Operation code (Control, Discovery, ROM, Hibernation, xART) or low byte of length |
| `[31:24]` | 8 bits | `param` / `len_hi` | Endpoint-specific parameter byte, status byte, or high byte of length |
| `[63:32]` | 32 bits | `data` | Inline payload, shifted physical/IOVA address, 32-bit status, or 32-bit length |

### 1.2 Master Endpoint Inventory & Version Matrix

The enclave exposes **22 distinct endpoints** across four functional classes, plus **2 shared transport/proxy layers**. Endpoint numbers for dynamically discovered services are assigned at boot via Endpoint `0xFD`; typical runtime numbers on modern platforms are shown for reference, but host drivers must match by the 4-byte ASCII service name rather than hardcoding dynamic IDs. No retired or unlisted endpoints exist on Generation 13.5 (M1/M2) or Generation 14.8.3 (M3) outside this inventory.

| Service / ID | Typical Ep | Role / Domain | Legacy (A7) | Gen 13.5 (M1/M2) | Gen 14.8.3 (M3) | Gen 26.6.2 (M4/A18 Pro) | Gen 27.x (M5/M6) | Open-Source Linux Coverage |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Boot ROM | `0xFF` | Early ROM boot, image load, nonce, panic log | Present (basic) | Active (`0x01`–`0x08`, `0x24`–`0x25`) | Identical to 13.5 | +Boot-slot ID on `0x25` | Identical to 26.6.2 | Booted by stage-1 loader |
| Boot SHMEM | `0xFE` | Pre-OS shared memory handoff (`GALF`/`TOCS`) & timebase | Absent | Active (`GALF` `TRAx` only) | Identical to 13.5 | +`OPES`/`spif`/`DPES`, TXM map | +`TRAx` bit 1, `DPES` debug bits | Active |
| Discovery | `0xFD` | Dynamic endpoint name & OOL page layout broadcast | Absent (static IDs) | Active (`0x00`, `0x01`) | Identical | Identical | Identical | Full |
| `cntl` | `0x00` | OOL/DMA mapping, sleep/wake/nap, PRNG entropy, panic | Present (core subset) | Active (`0x01`–`0x27`; no `0x29` RX) | +Unsolicited `0x29` RX | +`0x32`–`0x36` (trace + PRNG) | +`0x2A` sleep-ready; removes `0x32`–`0x35` | Full (core subset) |
| `xarm` | `0x13` | Enclave-master persistent anti-replay store (Gigalocker) | Absent (`arts`/`artr`) | Active (`0x00`, `0x01`, `0x05`–`0x07`, `0x0E`, `0x13`; CRC-16) | Identical to 13.5 | +`0x1D`–`0x1F` silent disable | +`0x21` analytics | Active (`0x00`–`0x1F`) |
| `xars` | `0x10` | Host-master persistent store, flush barrier, AP nonce slots | Absent (`arts`/`artr`) | Active (`0x02`–`0x04`, `0x08`–`0x12`, `0x14`; `0x12` zero-len) | +`0x12` hash OOL; +`0x15`–`0x17` | +`0x0F` slot; +`0x12` slot/flag; +`0x18`–`0x1C`, `0x20` | Identical (+ boot wait on `0x17`/`0x18`) | Unimplemented |
| `hibe` | `0x14` | Secure hibernation key wrap & resume authentication | Absent | Active (`0x00`, `0x01`) | Identical | Identical | Identical | Attach-only |
| `pnon` | `0x15` | Local boot policy & policy nonce verification | Absent | Active (`tag=0x01`, 16-bit len, `0x7F24` max) | Identical to 13.5 | Identical to 13.5 | **Wire Upgrade:** `tag=0x02`, 32-bit len, 80 KiB max, 8-bit status | Read-only digest (`tag=0x02`) |
| `sks ` | `0x12` | Keybags, data-protection class keys, file-vault keys, PKI tokens | Present (fixed EP `0x07`) | Active (`0x00`–`0x53`, 84 ops; `0x4D` v1/v2) | +`0x54`–`0x57` (88 ops) | +`0x58`–`0x59`, removes `0x00` (89 ops) | +`0x5A`–`0x5F`, removes `0x12`/`0x4E` (93 ops) | Partial (24 ops) |
| `scrd` | `0x0A` | Authorization context & policy evaluation engine | Present (fixed EP `0x0A`, 14 ops) | Active (`tag=1/4`, sideband v1, ctx v1; no startup `0x0A`) | +Startup `0x0A`, ctx v2, Lockdown Mode | Identical wire to 14.8.3 | +Sideband v2, ctx v3, telemetry | Partial (6 ops) |
| `sbio` | `0x08` | Biometric sensor matching, enrollment, catacomb storage | Present (fixed EP `0x08`, 58 ops) | Active (77 ops, `0x01`–`0x57`, 300 KiB max) | Identical to 13.5 | +5 ops (`0x59`–`0x5D`; 82 ops) | +4 ops (`0x5E`–`0x61`), retires 5 ops, 5 MiB max | Active (built-in sensor) |
| `stac` | `0x18` | Cryptographic pairing & secure intent for authenticated peripherals | Absent | Active (`0x01`–`0x16`, 1 MiB max) | Identical | Identical | Identical | Online power-state only (`0x0F`) |
| `hdcp` | `0x0E` | Display link content protection cryptographic offload | Absent | Active (38 ops, `0x00`–`0x27`) | Identical | Identical | Identical | Unimplemented |
| `skdl` | `0x17` | Kernel extension deny-list enforcement & receipts | Absent | Active (`0x01`, `0x04`, `0x06`, `0x07` + passthrough) | Identical | Identical | Identical | Attach-only |
| `sse ` | `0x0C` | Secure element applet bridge, attestation certs, blessed user | Present (early ACL) | Active (`tag=1..2`, `'SSEc'` inner cmds) | Identical to 13.5 | +`tag=0x03` probe, inner `0x19` BAA cert | +Multi-chunk `tag=0x04` continuation loop | Attach-only |
| `srep` | Dynamic | Secure hardware repair authorization & state service | Absent | **Absent** | **Absent** | **Absent** (GPIO-only repair control) | **NEW IN 27.x** (chunked transfer, init `0x00` payload `5`) | Unimplemented |
| `log ` | `0x01` | Enclave console syslog ring buffer | Present (fixed EP `0x01`) | Active (internal/dev, `0x0B`) | Identical | Identical | Identical | Diagnostic |
| `debu` | Dynamic | Enclave object inspection, RNG dump, coverage | Present (dev builds) | Active (internal/dev, `0x00`–`0x04`) | Identical | Identical | Identical | None |
| `unit` | `0x0F` | Enclave unit-test harness & runtime trace recording | Present (dev builds) | Active (`0x03`–`0x07`, `0x09`–`0x0F`) | +`0x10` tunable check | Identical to 14.8.3 | +`0x11`–`0x14` trace recording (moved from `cntl`) | None |
| `pair` | Dynamic | Factory component cryptographic pairing | Present (early service) | Active (`0x00`, `0x02`–`0x05`, 4CC) | Identical | Identical | Identical | None |
| `hilo` | Legacy | Legacy internal test/auxiliary service | Legacy | Absent in production | Absent in production | Absent in production | Absent in production | None |
| `arts` / `artr` | Legacy | Legacy EEPROM anti-replay storage & request endpoints | Present (EEPROM-backed) | Superseded by `xarm`/`xars` | Superseded by `xarm`/`xars` | Superseded by `xarm`/`xars` | Superseded by `xarm`/`xars` | Superseded |

### 1.3 Cross-SoC Parity & Platform Hardware Notes (13.5 M1/M2 & 14.8.3 M3)

Within each OS release, every host-side enclave protocol driver exhibits **100% wire and behavioral parity across all SoC variants**:
- **Generation 13.5 (`22G74`):** M1 base, M1 Pro/Max/Ultra, M2 base, and M2 Pro/Max/Ultra share identical mailbox framing, opcode tables, OOL sizing, and Boot SHMEM layouts across every enclave service.
- **Generation 14.8.3 (`23J220`):** M3 base, M3 Pro, and M3 Max share identical mailbox framing, opcode tables, OOL sizing, and Boot SHMEM layouts across every enclave service.
- **Device-Tree Hardware Integration Differences (Non-Protocol):**
  - Enclave mailbox wrapper `compatible`: `` `iop-sep,ascwrap-v4` `` on all M1/M2 platforms vs. `` `iop-sep,ascwrap-v6` `` on all M3 platforms.
  - Enclave I/O MMU `compatible`: `` `dart,t8020` `` (M1 base), `` `dart,t6000` `` (M1 Pro/Max/Ultra), `` `dart,t8110` `` (M2 and M3 families; `vm-base = 0x4000` on M2 base vs. `1 TiB + 16 KiB` on M2 Pro and all M3 variants). All use a 16 KiB (`16384`-byte) I/O MMU page size.
  - HMAC-invalidation child configuration: `config = 0` on M1/M1 Pro vs. `config = 1` on M2/M2 Pro and all M3 variants.
  - ROM panic buffer size (`rom-panic-bytes`): `392` bytes on M1, M1 Pro, M2, M2 Pro, M3, and M3 Pro vs. `424` bytes on M3 Max.
  - Isolated co-environment mailbox proxy: absent on all M1, M2, and M3 platforms.

---

## 2. Shared Framing & Proxy Layers

### 2.1 Generic Multi-Chunk OOL Transfer Layer

Used by **`sbio`**, **`stac`**, and **`skdl`** starting in Generation 13.5 (and additionally by **`srep`** starting in Generation 27.x) to exchange payloads larger than a single OOL buffer without per-endpoint fragmentation logic.

- **Mailbox Framing:**
  - `[7:0]` = endpoint ID
  - `[15:8]` = transfer marker:
    - `0xFC` (`FIRST`): First (or only) chunk of a request or reply; header + payload in OOL.
    - `0xFD` (`NEXT`): Subsequent chunk of a multi-chunk transfer; header + payload in OOL.
    - `0xFE` (`REQUEST_NEXT`): Zero-data acknowledgement requesting the peer to place the next chunk into its OOL buffer.
    - `0xFF` (`ERROR`): Transport-level error; error status carried in header word 4.
  - `[31:16]` = 16-bit endpoint command selector
  - `[47:32]` = reserved (`0`)
  - `[63:48]` = 16-bit monotonically incrementing transaction sequence counter
- **OOL Packet Header (28 bytes = 7 little-endian `u32` words, immediately followed by `chunk_len` bytes of payload):**

| Byte Offset | Type | Field | Description |
| --- | --- | --- | --- |
| `0x00` | `u32` | `version` | Protocol version; fixed to `1` |
| `0x04` | `u32` | `total_length` | Total logical payload size across all chunks (up to endpoint max, e.g., `` `0x4B000` ``, `` `0x100000` ``, or `` `0x500000` ``) |
| `0x08` | `u32` | `offset` | Byte offset of this chunk within the logical payload (`0` on `FIRST`) |
| `0x0C` | `u32` | `flags` | Caller transaction flags |
| `0x10` | `u32` | `status` | `0` on data packets; transport error code on `0xFF` error packets |
| `0x14` | `u32` | `command` | Endpoint command identifier (mirrors mailbox `[31:16]`) |
| `0x18` | `u32` | `chunk_length` | Number of payload bytes following this 28-byte header (`<= ool_size - 28`) |

- **Version Notes:** 100% wire-identical across Generations **13.5, 14.8.3, 26.6.2, and 27.x** (27.x adds an internal per-command buffer hook stub returning unsupported status, with zero wire format change). Did not exist in the A7 legacy firmware.

### 2.2 Isolated Co-Environment Mailbox Proxy

On modern SoCs with an isolated secure co-environment alongside the main host kernel, a dedicated proxy driver relays enclave mailbox outbox-not-empty interrupts, I/O MMU mapper active/inactive state transitions, and enclave power-up/power-down barriers over a secure RPC channel to that co-environment. This proxy introduces no new SEP mailbox opcodes of its own; it arbitrates ownership of the existing mailbox and mapper resources during power transitions.

- **Availability:** **Absent** on Legacy A7, **absent** on Generation 13.5 (M1/M2), **absent** on Generation 14.8.3 (M3), and absent on M4-class 26.6.2 builds; active on M5-class 26.6.2 and M5/M6 Generation 27.x platforms.

---

## 3. Fixed & Architectural Endpoints

### 3.1 Endpoint `0xFF` — Boot ROM Protocol

- **Direction:** Host-initiated during cold boot, warm resume, and nonce generation; enclave-initiated for ROM diagnostics and panic logs.
- **OOL Buffers:** None (raw physical / IOVA page-frame addresses passed inline in `[63:32]`).
- **Host-to-ROM Commands (`[7:0] = 0xFF`, `[15:8] = 0x01`, `[23:16] = opcode`, `[31:24] = param`, `[63:32] = data`):**

| Opcode | Name | Param `[31:24]` | Data `[63:32]` | Expected Reply | Purpose |
| --- | --- | --- | --- | --- | --- |
| `0x01` | Ping | `0` | `0` | `0x65` | Check ROM responsiveness |
| `0x03` | Generate Nonce | `0` | `0` | `0x67` (`data = 0xA0` bits) | Generate 160-bit boot ROM nonce |
| `0x04` | Read Nonce Word | Word index (`0`–`4`) | `0` | `0x68` (`data = u32` word) | Retrieve 5 consecutive 32-bit words of ROM nonce |
| `0x05` | Boot TZ0 | `0` | `tz0_base >> shift` | `0x69` | Commit protected enclave RAM region |
| `0x06` | Boot Firmware Image | Firmware type (or `0`) | `img4_paddr >> shift` | `0x6A` | Hand off signed enclave firmware image |
| `0x07` | Send Anti-Replay Table | `0` | `art_paddr >> shift` | `0x6B` | Pass legacy anti-replay boot buffer |
| `0x08` | Resume From RAM | `0` | `0` | `0x6C` | Fast resume from retained enclave RAM |
| `0x24` | Load Trusted Memory Manifest | `0` | `manifest_paddr >> shift` | `0x88` | Supply trusted memory manifest before OS start |
| `0x25` | Boot Patch | **13.5 / 14.8.3:** `firmware_type`; **26.6.2+:** `(boot_slot << 4) \| firmware_type` (slot `0`–`15`, default `0xAA` when absent) | `patch_paddr >> shift` | `0x89` | Load ROM/runtime firmware patch image |

- **ROM-to-Host Replies & Unsolicited Messages (`[23:16]`):**
  - `0x00` / `0xC7`: ROM error (`data = 0x1E` indicates platform does not support ROM boot-integrity check retrieval).
  - `0x65`–`0x66`: Ping / generic acknowledgement.
  - `0x67`–`0x68`: Nonce length (`0xA0` bits) and 32-bit nonce words.
  - `0x69`–`0x6C`: Accepted TZ0, firmware image, anti-replay table, or RAM resume.
  - `0x82`–`0x83`: Extended ROM data / integrity check value responses.
  - `0x88`: Trusted memory manifest accepted (reply to `0x24`).
  - `0x89`: Firmware patches accepted (reply to `0x25`).
  - `0xC9`: Structured numeric boot progress log (`param` = code, `data` = value).
  - `0xCA`: Packed ASCII boot log (`param` = `1..4` characters packed little-endian in `data`; `param == 0` flushes buffered line).
  - `0xD2`: Enclave ROM panic trace word appended to the host panic ring buffer.
  - `0xFF`: Fatal ROM boot error (host records boot failure and may force recovery mode on subsequent boot).
- **Versioning:** A7 legacy ROM supported basic Ping, Nonce, TZ0, Firmware Image, and Anti-Replay Table. **Generations 13.5 (M1/M2) and 14.8.3 (M3)** already implement the full modern command set including fast RAM resume (`0x08`), Trusted Memory Manifest (`0x24` -> `0x88`), Boot Patch (`0x25` -> `0x89`), and structured panic streaming (`0xD2`). **Generation 26.6.2** adds optional multi-slot boot-slot ID packing into the upper nibble of `0x25` `param` (`[31:28]`); 27.x is wire-identical to 26.6.2.

### 3.2 Endpoint `0xFE` — Boot Shared Memory Handoff & Timebase

- **Direction:** Host-to-enclave during boot initialization and timebase synchronization.
- **Framing:** `[7:0] = 0xFE`, `[15:8] = 0`, `[31:16] = size_in_4KiB_pages`, `[63:32] = iova >> 12`.
- **Payload:** A directory-indexed shared memory buffer containing typed boot-handoff blobs (`CINP` `0x8000`-byte panic buffer, `GALF` platform flags, `OPLA` local policy manifest, `IPIS` bootloader manifest, and `TOCS` 32-byte test canary, yielding `` `0x1C000` `` bytes / `size_4k = 0x1C` in production), plus optional debug channels (`NSOC`, `UGDB`, `EROC`, `ACTR`, `SDIT`, `GRAD`, `GOLM`) and host monotonic timebase offset updates. (Full byte-level layout of `GALF` and `TOCS` is documented in the companion [SEP_Gigalocker_Specification.md](file:///home/user/asahi_re/out/SEP_Gigalocker_Specification.md).)
- **Versioning:**
  - **Legacy (A7):** Absent (used flat `SEPA` boot arguments).
  - **Gen 13.5 (M1/M2) & Gen 14.8.3 (M3):** Mailbox framing and directory tags are identical to 26.6.2/27.x, **except** `GALF` populates **only `TRAx`** (`0` normally, `1` during obliteration; the remaining three 8-byte slots in the `0x20`-byte table are zeroed) and standalone trusted-execution-monitor channel mapping is absent.
  - **Gen 26.6.2:** Adds `OPES`, `spif`, and `DPES` entries inside `GALF` and standalone TXM channel mapping.
  - **Gen 27.x:** Sets `TRAx` bit `1` (`2` normal / `3` obliteration) and adds debug bits in `DPES`.

### 3.3 Endpoint `0xFD` — Dynamic Endpoint Discovery

- **Direction:** Unsolicited enclave-to-host broadcast immediately after enclave OS boot.
- **Framing (`[7:0] = 0xFD`, `[15:8] = 0`, `[23:16] = opcode`):**

| Opcode | `[31:24]` | `[63:32]` | Meaning |
| --- | --- | --- | --- |
| `0x00` | `ep_id` | 4-byte ASCII service name (big-endian character order, space-padded) | Advertises a dynamic endpoint's numeric ID and 4CC service name (max 253 entries) |
| `0x01` | `ep_id` | `[39:32]=in_min`, `[47:40]=in_max`, `[55:48]=out_min`, `[63:56]=out_max` | Advertises OOL buffer page counts (in 16 KiB pages) for send (`in`) and receive (`out`) |

- **Duplicate Handling:** Re-advertising an identical `(ep_id, name)` or identical OOL bounds logs a warning and is ignored; conflicting re-advertisements are rejected.
- **Versioning:** Absent on A7 (where endpoints used fixed numeric IDs); **100% identical across Generations 13.5, 14.8.3, 26.6.2, and 27.x**.

### 3.4 Endpoint `0x00` (`cntl`) — Enclave Control Channel

- **Direction:** Bidirectional. Host-initiated requests carry a non-zero transaction tag in `[15:8]` (allocated from a host command pool) and wait for a reply echoing that tag; unsolicited enclave notifications and fire-and-forget host wake/sleep-ready pulses carry `tag = 0x00`.
- **Host-to-Enclave Opcodes (`[23:16]`):**

| Opcode | Name | Param `[31:24]` | Data `[63:32]` | Legacy (A7) | Gen 13.5 (M1/M2) | Gen 14.8.3 (M3) | Gen 26.6.2 | Gen 27.x | Purpose |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `0x01` | NOP | `0` | `0` | Yes | Yes | Yes | Yes | Yes | No-op / liveness ping |
| `0x02` | Set OOL In Addr | `target_ep` | `iova >> 12` | Yes | Yes | Yes | Yes | Yes | Register host-to-enclave OOL base address |
| `0x03` | Set OOL Out Addr | `target_ep` | `iova >> 12` | Yes | Yes | Yes | Yes | Yes | Register enclave-to-host OOL base address |
| `0x04` | Set OOL In Size | `target_ep` | `byte_length` | Yes | Yes | Yes | Yes | Yes | Declare host-to-enclave OOL buffer size (sent before `0x02`) |
| `0x05` | Set OOL Out Size | `target_ep` | `byte_length` | Yes | Yes | Yes | Yes | Yes | Declare enclave-to-host OOL buffer size (sent before `0x03`) |
| `0x0A` | Console Input | ASCII char | `0` | Yes | Yes | Yes | Yes | Yes | Deliver debug console character |
| `0x0C` | Sleep | Sleep type (`2` or `3`) | `0` | Yes (type `2`) | Yes | Yes | Yes | Yes | Request enclave power-state sleep transition |
| `0x0E` | Wake From Nap | `0` (`tag = 0`) | `0` | Yes (`0x0D`/`0x0E`) | Yes | Yes | Yes | Yes | Host nap-wake pulse (`endpoint = 0x00, tag = 0x00, opcode = 0x0E`, remaining bytes zero; sent twice to wake from idle nap) |
| `0x12` | Nap OK | `0` | `0` | Yes | Yes | Yes | Yes | Yes | Grant enclave permission to enter idle nap (sent in response to `0x11`) |
| `0x13` | Nap | `0` | `0` | Yes | Yes | Yes | Yes | Yes | Host-initiated nap transition |
| `0x14` | Security Mode Request | Mode | `0` | Yes | Yes | Yes | Yes | Yes | Query or transition security mode |
| `0x18` | Self Test | `0` | `0` | Partial | Yes | Yes | Yes | Yes | Invoke enclave built-in self-test |
| `0x1B` | Set DMA In Addr Lo | `target_ep` | `addr >> 12` | No | Yes | Yes | Yes | Yes | Configure auxiliary DMA-in region (address) |
| `0x1C` | Set DMA Out Addr Lo | `target_ep` | `addr >> 12` | No | Yes | Yes | Yes | Yes | Configure auxiliary DMA-out region (address) |
| `0x1D` | Set DMA In Addr Hi | `target_ep` | `addr_hi >> 12` | No | Yes | Yes | Yes | Yes | Configure auxiliary DMA-in secondary region |
| `0x1E` | Set DMA Out Addr Hi | `target_ep` | `addr_hi >> 12` | No | Yes | Yes | Yes | Yes | Configure auxiliary DMA-out secondary region |
| `0x1F` | Set DMA In Size | `target_ep` | `byte_length` | No | Yes | Yes | Yes | Yes | Declare auxiliary DMA-in size |
| `0x20` | Set DMA Out Size | `target_ep` | `byte_length` | No | Yes | Yes | Yes | Yes | Declare auxiliary DMA-out size |
| `0x25` | Erase Install | `0` | `0` | No | Yes | Yes | Yes | Yes | Trigger secure erase / obliteration workflow |
| `0x26` | Microkernel Panic | `0` | `0` | No | Yes | Yes | Yes | Yes | Request controlled enclave microkernel panic dump |
| `0x27` | Enclave OS Panic | `0` | `0` | No | Yes | Yes | Yes | Yes | Request controlled enclave supervisor panic dump |
| `0x2A` | **Host Sleep Ready** | `0` | `0` | No | **Absent** | **Absent** | **Absent** | **NEW** | Fire-and-forget notification that host is ready for sleep |
| `0x32` | CPU Trace Start/Stop | `0` / `1` | `0` | No | **Absent** | **Absent** | **NEW** | **Removed** | Start/stop enclave CPU trace (added in 26.6.2; moved to `unit` `0x12`/`0x13` in 27.x) |
| `0x33` | CPU Trace Wraparound | `0` / `1` | `0` | No | **Absent** | **Absent** | **NEW** | **Removed** | Configure trace ring wraparound (added in 26.6.2; removed in 27.x) |
| `0x34` | CPU Trace Reset | `0` | `0` | No | **Absent** | **Absent** | **NEW** | **Removed** | Reset trace buffer (added in 26.6.2; removed in 27.x) |
| `0x35` | CPU Trace Stream Fill | `0` | `0` | No | **Absent** | **Absent** | **NEW** | **Removed** | Read trace fill level (added in 26.6.2; moved to `unit` `0x14` in 27.x) |
| `0x36` | Get Host PRNG Entropy | `0` | `0` | No | **Absent** | **Absent** | **NEW** | Yes | Request 32 bits of hardware TRNG entropy for host CSPRNG; reply `[31:24]=status` (`0`=ok, `2`=busy/retry), `[63:32]=u32 entropy`; host wipes stack copy after use |

- **Unsolicited Enclave-to-Host Notifications (`tag = 0x00`, `[23:16]`):**
  - `0x01`: NOP (discarded; all generations).
  - `0x0D`: Active / awake / boot-complete notification (present since A7).
  - `0x10`: Key-wrapping subsystem active (present since 13.5).
  - `0x11`: Idle nap request; host immediately replies with `0x12` (`Nap OK`) (present since 13.5).
  - `0x15`: Enclave OS fully active (all early services ready; present since 13.5).
  - `0x29`: Enclave platform info word carried in `[63:32]` — **Absent in Generation 13.5; added in Generation 14.8.3** and retained in 26.6.2 and 27.x.

---

## 4. Production Runtime Endpoints

### 4.1 Endpoints `xarm` & `xars` — Persistent Anti-Replay Storage (Gigalocker)

Full byte-level wire formats, CRC-16/CCITT-FALSE integrity rules, on-disk `.gl` container layout (`0x9000`-byte slots, 34-byte header, CRC-32/ISO-HDLC), Bank 0 (`USER`) vs Bank 1 (`SEP`) addressing, recovery window `{N, N+1}` semantics, and error/NACK replies are specified in the companion [SEP_Gigalocker_Specification.md](file:///home/user/asahi_re/out/SEP_Gigalocker_Specification.md). Summary across generations:

- **`xarm` (Enclave-Master):**
  - **13.5 (M1/M2) & 14.8.3 (M3):** Identical core storage & identity ops (`0x00` root read with 17B zero prefix, `0x01` root write, `0x05` UUID read, `0x06` UUID write, `0x07` UUID delete, `0x0E` storage readiness query with boot-repair deferral, `0x13` get OS UUID echoing `len = 0`), with **CRC-16/CCITT-FALSE already enforced on `0x01` and `0x06`**. Silent disable notifications `0x1D`–`0x1F` and analytics `0x21` are **absent**.
  - **26.6.2:** Adds silent one-way disable notifications `0x1D`–`0x1F`.
  - **27.x:** Adds `0x21` secure storage analytics (`version = 1`, `le32` wear counter; host replies `status = 0x00, len = 0`).
- **`xars` (Host-Master):**
  - **13.5 (M1/M2):** Core ops `0x02`–`0x04`, `0x08`–`0x12`, `0x14` (`0x0F` without slot-output flag; `0x12` zero-payload commit without hash OOL or slot/flag bytes).
  - **14.8.3 (M3):** Upgrades `0x12` to carry an optional manifest hash (`<= 48` bytes OOL) and adds `0x15` (`bncn` boot nonce), `0x16` (commit security epochs), and `0x17` (get full security epochs).
  - **26.6.2:** Adds `0x0F` slot-output flag, `0x12` explicit `(slot, has_hash)` in bytes `6..7`, AP boot-slot management `0x18`–`0x1C`, and auxiliary SE app hash `0x20`.
  - **27.x:** Identical opcodes to 26.6.2, plus unbounded early-boot timeout gating on `0x17` and `0x18`.
- **Legacy Provenance:** Absent on A7; A7 used hardware EEPROM-backed `arts` and `artr` endpoints instead.

### 4.2 Endpoint `hibe` — Secure Hibernation

- **Direction:** Host-initiated synchronous RPC.
- **OOL Layout:** 1 page (`16 KiB`) send + 1 page (`16 KiB`) receive (`` `0x01010101` ``).
- **Framing:** `[7:0] = ep`, `[15:8] = 0`, `[23:16] = opcode`, `[63:24] = 0`. Reply echoes `[23:16] = 0x00` upon completion.

| Opcode | Name | Send OOL | Receive OOL | Purpose |
| --- | --- | --- | --- | --- |
| `0x00` | Prepare to Hibernate | Empty | **132 bytes (`0x84`)**: `+0x00` 64B wrapped hibernation key, `+0x40` 4B ROM hibernation tag/payload, `+0x44` 64B resume authentication blob | Generate & wrap ephemeral hibernation encryption material and resume token before memory image write |
| `0x01` | Resume From Hibernation | **64 bytes**: resume authentication blob | Empty | Authenticate hibernation wake and re-establish enclave state |

- **Versioning:** Absent on A7. **100% wire-identical across Generations 13.5, 14.8.3, 26.6.2, and 27.x.**

### 4.3 Endpoint `pnon` — Local Boot Policy & Policy Nonce

- **Direction:** Host-initiated synchronous RPC.
- **OOL Layout:** Multi-page OOL (typically 4–7 pages in 13.5–26.6.2; up to 5 pages = `` `0x14000` `` bytes / 80 KiB in 27.x).
- **MAJOR VERSION DELTA — Mailbox Wire Framing:**

| Generation | Request Mailbox Word | Reply Mailbox Word | Max OOL Payload |
| --- | --- | --- | --- |
| **Gen 13.5 (M1/M2), Gen 14.8.3 (M3), Gen 26.6.2 (M4 / A18 Pro)** | `[7:0]=ep`, `[15:8]=0x01`, `[31:16]=u16 in_len`, `[47:32]=u16 param`, `[63:48]=0` | `[7:0]=ep`, `[15:8]=0x01` (echoed), `[31:16]=u16 out_len`, `[63:32]=u32 status` | `0x7F24` bytes (32,548 B) |
| **Gen 27.x (M5 / M6)** | `[7:0]=ep`, `[15:8]=0x02`, `[31:16]=0`, `[63:32]=u32 in_len` | `[7:0]=ep`, `[15:8]=0x02`, `[23:16]=u8 status`, `[31:24]=0`, `[63:32]=u32 out_len` | `` `0x14000` `` bytes (81,920 B) |

  *(Note: Enclave firmware on recent M-series silicon already accepts the `tag=0x02` 32-bit length framing even on earlier host OS releases; Gen 27.x host software exclusively emits `tag=0x02` and rejects replies whose tag is not `0x02` or whose length exceeds `` `0x14000` ``.)*

- **Inner OOL Payload Framing:**
  - Request and reply OOL payloads begin with a 32-byte header: 4-byte little-endian signature (`` `0x42506368` `` / `'hcPB'` for host request; `` `0x42507268` `` / `'hrPB'` for enclave reply), followed by a 32-bit inner command selector (for example, `0x0E` reads the blessed Local Policy nonce digest, returning a 48-byte SHA-384 digest immediately after the 32-byte reply header) and command-specific metadata.
  - All boot policy management operations (reading/updating signed local policy, verifying boot security level, generating/updating policy nonces) are passed transparently through this single OOL RPC carrier.
  - **Clarification vs Boot Nonce:** AP boot-nonce slot generation/promotion/deletion is **not** handled by `pnon`; on 13.5 and 14.8.3 boot nonces are managed via NVRAM (plus `xars` `0x15` in 14.8.3), and on 26.6.2+ multi-slot management is routed through `xars` (`0x18`–`0x1C`).
- **Versioning:** Absent on A7. **Wire-identical across Generations 13.5, 14.8.3, and 26.6.2** (`tag=0x01`, 16-bit length, `0x7F24` cap); upgraded to `tag=0x02` (32-bit length, 80 KiB cap) in Generation 27.x.

### 4.4 Endpoint `sks ` — Secure Key Store

- **Direction:** Primarily host-initiated synchronous RPC, plus unsolicited enclave-to-host state notifications.
- **OOL Layout:** Typically 1–2 pages (`16–32 KiB`) send and receive (advertised via Discovery).
- **Mailbox Framing:**
  - **Request:** `[7:0]=ep`, `[15:8]=opcode` (`0x00`–`0x5F`, bit 7 clear), `[23:16]=seq`, `[31:24]=0`, `[47:32]=u16 in_len`, `[63:48]=0`.
  - **Reply:** `[7:0]=ep`, `[15:8]=opcode | 0x80` (bit 7 set = reply), `[23:16]=seq`, `[31:24]=i8 transport_status`, `[47:32]=u16 out_len`, `[63:48]=0`.
  - **Unsolicited Enclave-to-Host Notifications (`[15:8]` has bit 7 clear):**
    - `0x03`: Keys available (`[63:32]` = handle/state).
    - `0x07`: Secure-element recovery event (`[63:32]` = recovery code).
    - Other values: Device lock-state change notification (`[23:16]` = sub-state, `[63:32]` = keybag handle/state).
- **OOL Payload Encoding:** Structured binary header — **header v1/v2 negotiation via opcode `0x4D` (`Query Capabilities`) is already active from Generation 13.5 onward** (host negotiates `v2` if supported, falling back to `v1`) — followed by DER-encoded key-value parameter dictionaries.
- **Complete Opcode Map (Gen 13.5 -> Gen 14.8.3 -> Gen 26.6.2 -> Gen 27.x):**

| Opcode | Operation | Gen 13.5 (M1/M2) | Gen 14.8.3 (M3) | Gen 26.6.2 (M4/A18 Pro) | Gen 27.x (M5/M6) | Category |
| --- | --- | --- | --- | --- | --- | --- |
| `0x00` | Hello / Legacy Handshake | Yes | Yes | **Removed** | **Removed** | Session lifecycle |
| `0x01` | Create Keybag | Base (v1/v2) | Base (v1/v2) | v4/v5 | v5 | Keybag lifecycle |
| `0x02` | Copy Keybag | Base | Base | v1 | v1 | Keybag lifecycle |
| `0x03` | Load Keybag | Yes | Yes | Yes | Yes | Keybag lifecycle |
| `0x04` | Change Lock State | Base | Base | v1 | v1 | Lock / unlock |
| `0x05` | Unload Keybag | Yes | Yes | Yes | Yes | Keybag lifecycle |
| `0x06` | Copy Keybag UUID | Yes | Yes | Yes | Yes | Keybag metadata |
| `0x07` | Change Secret | Base (v1) | v2 | v3 | v3 | Passcode / secret |
| `0x08` | Keychain Wrap | Yes | Yes | Yes | Yes | Keychain crypto |
| `0x09` | Unwrap Per-File Key | Yes | Yes | v2 | v2 | Filesystem crypto |
| `0x0A` | Null Class-D Key | Yes | Yes | Yes | Yes | Filesystem crypto |
| `0x0B` | Create Class-D Key | Yes | Yes | Yes | Yes | Filesystem crypto |
| `0x0C` | Unwrap Class-D Key | Yes | Yes | Yes | Yes | Filesystem crypto |
| `0x0D` | Make System Keybag | Base | Base | v1 | v1 | Keybag lifecycle |
| `0x0E` | Set Public Backup Keybag | Yes | Yes | Yes | Yes | Backup |
| `0x0F` | Rewrap Per-File Key | Yes | Yes | v3 | v3 | Filesystem crypto |
| `0x10` | New Per-File Key | Yes | Yes | v2 | v2 | Filesystem crypto |
| `0x11` | Make Public Backup Bag | Yes | Yes | Yes | Yes | Backup |
| `0x12` | Escrow Keys Create | Yes | Yes | Yes | **Removed** | Escrow / recovery |
| `0x13` | Escrow Stash Create | Yes | Yes | v1 | v1 | Escrow / stash |
| `0x14` | Escrow Stash Load | Yes | Yes | v1 | v1 | Escrow / stash |
| `0x15` | Escrow Stash Commit | Yes | Yes | Yes | Yes | Escrow / stash |
| `0x16` | Escrow Stash Destroy | Yes | Yes | Yes | Yes | Escrow / stash |
| `0x17` | Drain Backup Keys | Yes | Yes | v1 | v1 | Backup |
| `0x18` | Device State Transition | Yes | Yes | Yes | Yes | Lock / unlock |
| `0x19` | Get Device State | Base | v1 | v1 | **v2** | Lock / unlock |
| `0x1A` | Generic Operation | Yes | Yes | Yes | Yes | Extensible dispatch |
| `0x1B` | Client Terminate | Yes | Yes | v1 | v1 | Session lifecycle |
| `0x1C` | Authentication Token Create | Yes | Yes | Yes | Yes | Auth tokens |
| `0x1D` | Authentication Token Verify | Yes | Yes | Yes | Yes | Auth tokens |
| `0x1E` | Recover With Escrow Bag | Base | Base | v1 | v1 | Escrow / recovery |
| `0x1F` | Backup Per-File Key | Base (v1) | v2 | v2 | v2 | Backup |
| `0x20` | Factory Data HMAC | Yes | Yes | Yes | Yes | Platform crypto |
| `0x21` | Verify Secret | Yes | Yes | v1 | v1 | Passcode / secret |
| `0x22` | Perform Operation | Yes | Yes | Yes | Yes | Extensible dispatch |
| `0x23` | Get Configuration | Yes | Yes | Yes | Yes | Policy config |
| `0x24` | Set Configuration | Yes | Yes | Yes | Yes | Policy config |
| `0x25` | Remote Session Operate | Yes | Yes | Yes | Yes | Remote pairing |
| `0x26` | Remote Session | Yes | Yes | Yes | Yes | Remote pairing |
| `0x27` | Create Signing Key | Yes | Yes | v1 | v1 | Remote signing |
| `0x28` | Sign Remote Signing Key | Yes | Yes | Yes | Yes | Remote signing |
| `0x29` | Escrow Stash Enable | Yes | Yes | Yes | Yes | Escrow / stash |
| `0x2A` | Set Environment | Yes | Yes | Yes | Yes | Boot env config |
| `0x2B` | Escrow Stash Persist | Yes | Yes | Yes | Yes | Escrow / stash |
| `0x2C` | Escrow Keys Unlock | Base | Base | v1 | v1 | Escrow / recovery |
| `0x2D` | Public Backup Handle For Handle | Yes | Yes | Yes | Yes | Backup |
| `0x2E` | Unload Public Backup Keybag | Yes | Yes | Yes | Yes | Backup |
| `0x2F` | Handle Timer Fire | Yes | Yes | Yes | Yes | Grace / lockout timer |
| `0x30` | Unload Session Keybags | Yes | Yes | Yes | Yes | Session lifecycle |
| `0x31` | New Media Key | Yes | Yes | v1 | v1 | Volume media key |
| `0x32` | Unwrap Media Key | Yes | Yes | v1 | v1 | Volume media key |
| `0x33` | Remote Peer Get State | Base | Base | Base | **v1 (filtered)** | Remote peer |
| `0x34` | Remote Peer Drop | Base | Base | Base | **v1 (filtered)** | Remote peer |
| `0x35` | PKI / Smartcard Register | Base | Base | Base | **v1** | PKI token auth |
| `0x36` | PKI / Smartcard Unregister | Base | Base | Base | **v1** | PKI token auth |
| `0x37` | PKI / Smartcard Request | Unlock only | Unlock only | Unlock only | **v1 (generalized)** | PKI token auth |
| `0x38` | PKI / Smartcard Unlock | Base | Base | Base | **v1 (op unlock)** | PKI token auth |
| `0x39` | Get System Key (`s_key`) | Yes | Yes | Yes | Yes | System crypto |
| `0x3A` | Set System Key (`s_key`) | Yes | Yes | Yes | Yes | System crypto |
| `0x3B` | Migrate System Key (`s_key`) | Yes | Yes | Yes | Yes | System crypto |
| `0x3C` | Invalidate Sync Bags | Yes | Yes | Yes | Yes | Sync keybags |
| `0x3D` | Copy Volume Cookie | Yes | Yes | v1 | v1 | Volume metadata |
| `0x3E` | Attestation Collection | Yes | Yes | Yes | Yes | Device attestation |
| `0x3F` | Attestation Generate | Yes | Yes | Yes | Yes | Device attestation |
| `0x40` | FileVault New Volume Key (VEK) | Yes | Yes | Yes | Yes | Full-disk encryption |
| `0x41` | FileVault Unwrap VEK | Base | Base | v1 | v1 | Full-disk encryption |
| `0x42` | FileVault New Key-Encrypting Key (KEK) | Yes | Yes | Yes | Yes | Full-disk encryption |
| `0x43` | FileVault Rewrap KEK | Yes | Yes | Yes | Yes | Full-disk encryption |
| `0x44` | FileVault Get Size | Yes | Yes | Yes | Yes | Full-disk encryption |
| `0x45` | Keychain Unwrap | Yes | Yes | Yes | Yes | Keychain crypto |
| `0x46` | Drop Auxiliary Auth | Base | Base | v1 | v1 | Auth tokens |
| `0x47` | FileVault Set Protection | Yes | Yes | Yes | Yes | Full-disk encryption |
| `0x48` | FileVault Get Blob State | Yes | Yes | Yes | Yes | Full-disk encryption |
| `0x49` | Invalidate Keybag | Yes | Yes | Yes | Yes | Keybag lifecycle |
| `0x4A` | Keybag Persona Create | Yes | Yes | v1 | v1 | Multi-persona |
| `0x4B` | Keybag Persona Delete | Yes | Yes | Yes | Yes | Multi-persona |
| `0x4C` | Keybag Persona List | Yes | Yes | Yes | Yes | Multi-persona |
| `0x4D` | Query Capabilities (header version neg.) | Yes | Yes | Yes | Yes | Protocol negotiation |
| `0x4E` | FileVault New Sibling VEK | Yes | Yes | Yes | **Removed** | Full-disk encryption |
| `0x4F` | Media DRM Key Operation | Yes | Yes | Yes | Yes | Media crypto |
| `0x50` | Volume Backup Operation | Yes | Yes | Yes | Yes | Volume backup |
| `0x51` | Identity Operation | Yes | Yes | Yes | Yes | User identity |
| `0x52` | Identity Migrate Handle 0 | Yes | Yes | Yes | Yes | User identity |
| `0x53` | Last User Operation | Yes | Yes | Yes | Yes | Multi-user |
| `0x54` | Keychain Backup Wrap Data | **Absent** | **NEW** | Yes | Yes | Keychain backup |
| `0x55` | Keychain Backup Unwrap Data | **Absent** | **NEW** | Yes | Yes | Keychain backup |
| `0x56` | Backup Authentication Key Op | **Absent** | **NEW** | Yes | Yes | Backup |
| `0x57` | Key Derivation Function (`kdf`) | **Absent** | **NEW** (base) | v1 | v1 | Key derivation |
| `0x58` | Identity Migrate | **Absent** | **Absent** | **NEW** | Yes | User identity |
| `0x59` | Get Data-Store Encryption Key | **Absent** | **Absent** | **NEW** | Yes | Volume crypto |
| `0x5A` | **PKI / Smartcard Set Password** | **Absent** | **Absent** | **Absent** | **NEW** | PKI token auth |
| `0x5B` | **PKI / Smartcard Op Register** | **Absent** | **Absent** | **Absent** | **NEW** | PKI token auth |
| `0x5C` | **PKI / Smartcard Get Info** | **Absent** | **Absent** | **Absent** | **NEW** | PKI token auth |
| `0x5D` | **PKI / Smartcard List** | **Absent** | **Absent** | **Absent** | **NEW** | PKI token auth |
| `0x5E` | **PKI / Smartcard Op Verify** | **Absent** | **Absent** | **Absent** | **NEW** | PKI token auth |
| `0x5F` | **New Per-File Key Bulk** | **Absent** | **Absent** | **Absent** | **NEW** | Bulk filesystem crypto |

- **Legacy Provenance (A7):** Present at fixed endpoint `0x07` using legacy keybag/wrap/unwrap/lock-state operations tied to the hardware EEPROM anti-replay service and early biometric unlock tokens. Lacked FileVault (`0x40`–`0x48`), personas (`0x4A`–`0x4C`), remote peers, PKI tokens, and v2 headers.

### 4.5 Endpoint `scrd` — Secure Credentials Engine

- **Direction:** Host-initiated synchronous RPC.
- **OOL Layout:** Single or multi-page OOL send/receive buffer.
- **Mailbox Framing:**
  - **Request:** `[7:0] = 0x0A` (endpoint ID), `[15:8] = request_kind`, `[31:16] = u16 payload_len`, `[47:32] = u16 info`, `[63:48] = 0`.
    - `request_kind = 0x01`: Direct command buffer in OOL.
    - `request_kind = 0x04`: Envelope mode — host prepends a 28-byte request metadata structure (version `1`, size `0x1C`, monotonic 32-bit request ID, reserved fields) before the inner command in Send OOL, and expects a response metadata structure prepended in Receive OOL.
  - **Reply:** `[7:0] = 0x0A`, `[15:8] = request_kind` (echoed), `[31:16] = u16 response_len`, `[63:32] = i32 transport_status`.
- **Inner OOL Command Header (8 bytes):**
  - Bytes `0..3`: ASCII magic `'DRCS'` (`` `0x53435244` `` big-endian / `` `0x44524353` `` little-endian)
  - Byte `4`: `u8` command selector
  - Byte `5`: `u8` command options / log level (e.g., `0x28` during init)
  - Byte `6`: `u8` reserved (`0`)
  - Byte `7`: `u8` protocol version (`0`)
- **Core Inner Command Selectors:**
  - `0x02`: Delete authorization context
  - `0x03`: Verify policy against context credentials (e.g., biometric enrollment, device-owner biometry, passcode, push-button physical presence, secure intent, double-press + bio)
  - `0x0A`: Initialize credential engine (sent once at startup with `request_kind = 0x04` and 8-byte command payload; **added in Generation 14.8.3**, absent in Generation 13.5)
  - `0x13`: Externalize context handle
  - `0x20`: Verify access-control-list constraint
  - `0x24`: Create tracked authorization context
  - Plus credential addition/removal, environment variable queries, and policy-preflight selectors routed from the host credential service.
- **Response Metadata Sideband:** In `request_kind = 0x04` replies (active from Generation 13.5 onward), when response metadata byte `0` is non-zero and byte `1` changes from the last observed counter, the host asynchronously dispatches a physical-button / PMU double-click acknowledgement to the enclave.
- **Versioning:**
  - **Legacy (A7):** Present at fixed endpoint `0x0A`, supporting only `request_kind = 0x01` and 14 inner commands (`0x01`–`0x06`, `0x09`–`0x0B`, `0x0D`, `0x0F`–`0x10`, `0x12`–`0x13`), communicating directly with `sbio`, `sks `, and `sse ` inside the enclave.
  - **Gen 13.5 (M1/M2):** Uses `request_kind = 1/4`, 28-byte v1 request metadata, v1 response sideband (PMU double-click ACK), and v1 host command context; **does not emit the explicit `0x0A` startup initialization command**.
  - **Gen 14.8.3 (M3):** Adds explicit startup `0x0A` initialization, upgrades host command context from v1 to v2, and introduces host Lockdown Mode integration routed through `scrd` (no separate enclave endpoint).
  - **Gen 26.6.2:** Wire-identical to 14.8.3 (`request_kind = 1/4`, sideband v1, host context v2).
  - **Gen 27.x:** Upgrades response metadata sideband from v1 to v2 (preserving the byte `0`/`1` PMU-ACK trigger), upgrades host context metadata from v2 to v3, and adds inductive restricted-mode policy and latency/resource telemetry.

### 4.6 Endpoint `sbio` — Secure Biometric Engine

- **Direction:** Host-initiated transactions over **Generic Chunked Transfer** (Section 2.1), plus unsolicited enclave-to-host mailbox notifications.
- **OOL Layout:** 2 pages (`32 KiB`, `0x8000`) send and receive (`` `0x02020202` ``; minimum OOL `0x4000`). Max logical transaction is **`` `0x4B000` `` bytes (300 KiB)** across **Generations 13.5, 14.8.3, and 26.6.2**, raised to **`` `0x500000` `` bytes (5 MiB)** in **Generation 27.x** to accommodate neural-engine model uploads.
- **Unsolicited Enclave-to-Host Mailbox Notifications (`[15:8]` outside `0xFC..0xFF`, identical across 13.5, 14.8.3, 26.6.2, and 27.x):**
  - `0x01`: Key-store lock-state synchronization event (enqueued asynchronously to update biometric unlock state).
  - `0x02`: Cached per-user context state update (`[31:16]` = 16-bit state, `[63:32]` = user ID).
  - `0x03`: Background operations / template maintenance wake-up.
  - `0x04`: Biometric subsystem event broadcast (`` `0xE3FF800C` ``).
- **Complete Command Table (`0x01`–`0x61`, Gen 13.5 -> Gen 14.8.3 -> Gen 26.6.2 -> Gen 27.x):**
  - **Core Set Present in Gen 13.5, Gen 14.8.3, Gen 26.6.2, and Gen 27.x (`0x01`–`0x57`; 77 active commands in 13.5 & 14.8.3, with `0x58` as command-count sentinel):**
    - *Core Protocol & Sensor Control:* `0x01` Get protocol version, `0x02` Reset sensor, `0x03` Enter enroll mode, `0x04` Enter match mode, `0x05` Read single-user catacomb, `0x08` Alignment data, `0x0C` Cancel active operation, `0x0D` Remove template, `0x0E` Enroll continue, `0x0F` Query max identity count, `0x10` Get provisioning state, `0x11` Query template topology, `0x12` Provision sensor, `0x14` Display status changed, `0x18` Thermal level changed.
    - *Calibration & Serialized Templates:* `0x19` Get signed calibration data, `0x1A` Get calibration data info, `0x1B` Get serialized templates, `0x1D` Get sensor calibration status, `0x1E` Templates exist at boot, `0x1F` Prepare serialized templates, `0x20` Set calibration data, `0x21` Request calibration data, `0x22` Get module serial number, `0x24` Cache custom patch, `0x25` Calibrate finger-detect, `0x26` Finger-detect mode.
    - *Lock State, Diagnostics & Config:* `0x27` Get key-store lock state, `0x28` Get daemon info, `0x29` Diagnostics, `0x2B` Request message data, `0x2E` Get protected config, `0x2F` Set protected config, `0x30` Get enabled-for-unlock, `0x31` No catacomb, `0x32` Get templates validity, `0x33` Get timestamp collection, `0x35` Get sensor info, `0x36` Query dev-GID disable flag, `0x37` Unprovision sensor.
    - *Catacomb Storage & Identity Management:* `0x38` Get catacomb ID, `0x39` Drop unlock token, `0x3A` Get catacomb hash, `0x3B` Get sensor serial number, `0x3C` Get catacomb state, `0x3D` Prepare save catacomb, `0x3E` Complete save catacomb, `0x3F` Confirm save catacomb, `0x40` Load catacomb, `0x41` Get free identity count, `0x42` Get identities list, `0x43` Get system protected config, `0x44` Set system protected config, `0x45` Enable background finger-detect, `0x46` Button pressed, `0x48` Remove user data.
    - *Lockout, Anti-Replay & Multi-Sensor (External Keyboard):* `0x49` Force biometric lockout, `0x4A` Save lockout record, `0x4B` Load lockout record, `0x4C` Query anti-replay availability, `0x4D` Handle accessory relay message, `0x4E` Get last match event, `0x4F` Get last hibernation wake, `0x50` Get catacomb group state, `0x51` Get identity records, `0x52` Get biometric device list, `0x53` Query sensor ready, `0x54` Get biometric device info, `0x55` Get biometric device sensor info, `0x56` Get biometric device calibration data, `0x57` System sleep state changed.
  - **Gen 13.5, Gen 14.8.3, and Gen 26.6.2 Only (Deprecated / Unassigned in Gen 27.x):**
    - `0x09` Request capture buffer, `0x0A` Request pre-image, `0x0B` Request post-image, `0x2A` Get logging type, `0x2C` Query bio-log enabled.
  - **NEW IN GEN 26.6.2 (Absent in Gen 13.5 & Gen 14.8.3; retained in Gen 27.x; 82 active commands in 26.6.2 with `0x5E` sentinel):**
    - `0x59` Set factory options, `0x5A` Physical presence assertion, `0x5B` Get factory options, `0x5C` Set sensor root key data, `0x5D` Set sensor power state.
  - **NEW IN GEN 27.x (M5 / M6; 81 active commands with `0x62` sentinel):**
    - `0x5E`: Load neural-engine biometric network model (paired with host ANE power assertion and 5 MiB transfer limit)
    - `0x5F`: Get biometric enclave subsystem info
    - `0x60`: Set structured biometric logging configuration
    - `0x61`: Get structured biometric logging data
    - *(Template update & background-op result payloads also advance from v2 to v3.)*
- **Generation 13.5 vs 14.8.3 Parity:** Generations **13.5 (M1/M2)** and **14.8.3 (M3)** have **100% identical `sbio` command sets** (77 active commands `0x01`–`0x57`), identical OOL sizing (`0x8000` / 300 KiB max), and identical unsolicited notifications (`0x01`–`0x04`).
- **Legacy Provenance (A7):** Present at fixed endpoint `0x08` with 58 commands (`0x02`–`0x3B`), using direct single-page OOL transfers rather than Generic Chunked Transfer, bound to `sks ` and hardware EEPROM anti-replay tokens.

### 4.7 Endpoint `stac` — Authenticated Peripherals

- **Direction:** Host-initiated transactions over **Generic Chunked Transfer** (Section 2.1).
- **OOL Layout:** 2 pages (`32 KiB`, `0x8000`) send and receive (`` `0x02020202` ``); max logical transaction `` `0x100000` `` bytes (1 MiB).
- **Complete Opcode Table (Gen 13.5, Gen 14.8.3, Gen 26.6.2 & Gen 27.x — 100% Wire-Identical):**

| Command | Input Length | Output | Purpose |
| --- | --- | --- | --- |
| `0x01` | 0 B | Variable | Cache / retrieve direct attestation key |
| `0x02` | 16 B (UUID) | Variable | Query peripheral pairing status / initiate pairing handshake |
| `0x03` | 146 B (`0x92`) | Variable | Complete cryptographic pairing exchange |
| `0x04` | 16 B (UUID) | None | Unpair a single authenticated peripheral |
| `0x05` | Variable (`>= 21 B`) | None | Deliver signed peripheral manifest to enclave |
| `0x06` | 81 B (`0x51`) | Variable | Establish secure session (step 1: verify challenge response) |
| `0x07` | 1556 B (`0x614`) | Variable | Establish secure session (step 2: complete key agreement) |
| `0x08` | 16 B (UUID) | None | Detached peripheral session cleanup |
| `0x09` | 17 B (`0x11`) | None | Notify enclave of peripheral attach or detach (16B UUID + 1B state) |
| `0x0A` | 0 B | Variable | Query paired peripheral list / controller state |
| `0x0B` | 0 B | Variable | Query daily analytics / session counters |
| `0x0C` | 0 B | None | Unpair all paired peripherals |
| `0x0D` | 16 B (UUID) | `>= 60 B` | Begin secure session liveness test (retrieve challenge) |
| `0x0E` | 76 B (`0x4C`) | None | Verify secure session liveness test response |
| `0x0F` | 4 B (`u32`) | None | Set host power state (`1` = online; sent at boot and resume) |
| `0x10` | 40 B (`0x28`) | None | Start secure-intent confirmation operation |
| `0x11` | 0 B | None | Cancel / stop active secure-intent operation |
| `0x12` | 16 B (UUID) | Variable | Generate secure-intent nonce for peripheral |
| `0x13` | 64 B (`0x40`) | None | Forward authenticated peripheral event report to enclave |
| `0x14` | 16 B (UUID) | Variable | Authorize authenticated peripheral operation |
| `0x15` | 146 B (`0x92`) | None | Finalize / commit peripheral pairing record |
| `0x16` | 16 B (UUID) | Variable | Extended peripheral state query |

- **Versioning:** Absent on A7. **100% wire-identical across Generations 13.5, 14.8.3, 26.6.2, and 27.x** (27.x only changes internal host gate-locking and termination cleanup).

### 4.8 Endpoint `hdcp` — Display Link Content Protection

- **Direction:** Host-initiated synchronous RPC (2000 ms timeout; serialized one request in flight).
- **OOL Layout:** 1 page (`16 KiB`) send + 1 page (`16 KiB`) receive (`` `0x01010101` ``).
- **Mailbox Framing:**
  - **Request:** `[7:0] = ep`, `[15:8] = request_id`, `[31:16] = channel / protocol / role flags`, `[47:32] = u16 send_ool_len` (`<= 16 KiB`), `[63:48] = u16 extra_param`.
  - **Reply:** `[7:0] = ep`, `[15:8] = result_status` (`0` = OK; e.g., `0x08` = no stored master key), `[31:16] = u16 recv_ool_len`, `[63:32] = u32 inline_data`.
- **Complete Opcode Table (38 Operations, `0x00`–`0x27`):**

| Opcode | Operation | Payload Size | Phase |
| --- | --- | --- | --- |
| `0x00` / `0x01` | Open interface session (`0x01` paired with `0x26` protocol-role configure) | 0 B (args in word) | Session lifecycle |
| `0x02` | Close interface session | 0 B | Session lifecycle |
| `0x03` / `0x04` | Generate receiver (`Rrx`) / transmitter (`Rtx`) nonce | 8 B out | AKE init |
| `0x05` / `0x06` | Consume receiver (`Rrx`) / transmitter (`Rtx`) nonce | 8 B in | AKE init |
| `0x07` / `0x08` | Read / write receiver certificate (`cert_rx`) | 522 B (`0x20A`) | Certificate exchange |
| `0x09` / `0x0A` / `0x0B` | Load / clear (5B ReceiverID) / consume stored master key (`Km`) | 32 B / 5 B / 32 B | Pairing cache |
| `0x0C` / `0x0D` | Generate / write-or-consume RSA-encrypted master key (`Ekpub(Km)`) | 128 B (`0x80`) | Master key exchange |
| `0x0E` / `0x0F` / `0x17` | Compute `H` (14B in) / verify `H'` (32B in) / read `H` (32B out) | 14 B / 32 B / 32 B | AKE verification |
| `0x10` / `0x11` | Generate / write encrypted session key (`Edkey(Ks)`) | 16 B | Session key exchange |
| `0x12` / `0x13` | Generate / consume 64-bit initialization vector (`Riv`) | 8 B | Session key exchange |
| `0x14` | Commit `Ks` and `Riv` to cipher hardware | 0 B | Cipher activation |
| `0x15` / `0x16` | Generate `Ekh(Km)` / save stored `Km` | 16 B | Pairing cache |
| `0x18` / `0x19` | Generate / consume locality nonce (`Rn`) | 8 B | Locality check |
| `0x1A` / `0x1B` / `0x1C` | Compute `L` (0B) / read `L` (32B) / verify `L'` (32B) | 0 B / 32 B / 32 B | Locality check |
| `0x1D` / `0x1E` / `0x1F` | Compute `V` (var) / read `V` (32B) / verify `V'` (16B) | Var / 32 B / 16 B | Repeater topology |
| `0x20` | Commit `Ks` and `Riv` for DisplayPort with content type | Inline | Cipher activation |
| `0x21` | Enable / disable link encryption | Bool | Cipher activation |
| `0x22` | Reset / zeroize session keys | 0 B | Teardown |
| `0x23` / `0x24` / `0x25` | Compute `M` (seq + streams) / read `M` (32B) / verify `M'` (32B) | Var / 32 B / 32 B | Stream management |
| `0x26` | Configure session protocol version / role (sent during session open) | 0 B (args in word) | Session lifecycle |
| `0x27` | Enumerate hardware display protection interfaces | Up to 4096 B out | Initialization |

- **Versioning:** Absent on A7. **100% wire-identical across Generations 13.5, 14.8.3, 26.6.2, and 27.x.**

### 4.9 Endpoint `skdl` — Secure Kernel Extension Deny List

- **Direction:** Host-initiated transactions over **Generic Chunked Transfer** (Section 2.1), plus unsolicited enclave-to-host update notifications.
- **OOL Layout:** 1 page (`16 KiB`, `0x4000`) send and receive (`` `0x01010101` ``); max logical transaction `` `0x100000` `` bytes (1 MiB).
- **Commands:**
  - `0x01`: Set deny-list protocol version (8-byte request payload).
  - `0x04`: Query offending extension info (8-byte request payload; returns offending extension records).
  - `0x06`: Submit signed kernel extension receipt to enclave (variable-length payload).
  - `0x07`: Initialize deny-list service (16-byte request payload).
  - Additional authorized user-client commands are forwarded transparently through Generic Chunked Transfer.
- **Unsolicited Enclave-to-Host Notifications (`[15:8]`):** Tag `0x01` or `0x02` signals a deny-list update request to the host service.
- **Versioning:** Absent on A7. **100% wire-identical across Generations 13.5, 14.8.3, 26.6.2, and 27.x.**

### 4.10 Endpoint `sse ` — Secure Element & Attestation Service

- **Direction:** Host-initiated synchronous RPC (10s timeout) plus unsolicited enclave-to-host events.
- **OOL Layout:** 1 page (`16 KiB`, `0x4000`) send + 1 page (`16 KiB`) receive (`` `0x01010101` ``).
- **Mailbox Framing:**
  - **Request:** `[7:0]=ep`, `[15:8]=tag`, `[31:16]=u16 in_len`, `[47:32]=u16 param`.
    - `tag = 0x01`: Standard command call (OOL begins with `'SSEc'` header; all generations 13.5+).
    - `tag = 0x03`: Communication probe (no OOL payload; verifies enclave readiness — **absent in 13.5 and 14.8.3; added in 26.6.2**).
    - `tag = 0x04`: **Continuation read** (zero input bytes; retrieves next up-to-16 KiB chunk of a multi-chunk response — **absent in 13.5, 14.8.3, and 26.6.2; added in 27.x**).
  - **Reply / Event:** `[7:0]=ep`, `[15:8]=tag`, `[31:16]=u16 out_len` (`<= 0x4000`), `[63:32]=u32 status`.
    - `tag = 0x02`: Unsolicited asynchronous event from the enclave (all generations 13.5+).
- **Inner OOL Command Framing:** Begins with 4-byte magic `` `0x53534563` `` (`'cESS'` little-endian / `'SSEc'` big-endian) + `u16` inner command ID:
  - `0x01`: Query protocol version (returns 4-byte version; 13.5+).
  - `0x0C`: Retrieve signed enclave security scores (returns 3 length-prefixed blobs; 13.5+).
  - `0x0E`: Set blessed user / post-hibernation user sync (28-byte payload: 6B header + 2B pad + 4B UID + 16B user UUID; 13.5+).
  - `0x14`: Query attestation certificate validity-end timestamp (12-byte request -> 8-byte timestamp; 13.5+).
  - `0x19`: Retrieve hardware attestation certificate chain (12-byte request -> up to 16 KiB DER chain; **added in 26.6.2**, absent in 13.5 and 14.8.3).
  - `0x24`: Special administrative/event trigger (sets post-hibernation notification flag on success; 13.5+).
  - Additional authorized user-client commands sharing the `` `0x53534563` `` magic prefix are forwarded directly.
- **Versioning:**
  - **Legacy (A7):** Present in the enclave access-control table (`'sse '`), serving early secure-element operations.
  - **Gen 13.5 (M1/M2) & Gen 14.8.3 (M3):** Wire-identical to each other; support `tag = 0x01` (standard RPC) and `tag = 0x02` (unsolicited events) only.
  - **Gen 26.6.2:** Adds `tag = 0x03` communication probe and inner command `0x19` attestation certificate retrieval.
  - **Gen 27.x:** Adds explicit multi-chunk long-response support on the host: whenever a `tag = 0x01` reply fills the entire `0x4000`-byte receive buffer, the host loops issuing `tag = 0x04` continuation requests and appending chunks until a short read (`< 0x4000` bytes) terminates the transfer.

### 4.11 Endpoint `srep` — Secure Hardware Repair (**NEW IN GEN 27.x**)

- **Availability:** **Absent** on Legacy A7, **absent** on Generation 13.5 (M1/M2), **absent** on Generation 14.8.3 (M3), and **absent** on Generation 26.6.2 (M4 / A18 Pro, which includes GPIO repair-pin control only without a SEP mailbox endpoint). **Introduced in Generation 27.x (M5 and M6).**
- **Direction:** Host-initiated transactions over **Generic Chunked Transfer** (Section 2.1).
- **OOL Layout:** 2 pages (`32 KiB`, `0x8000`) send and receive; max logical transaction `` `0x4B000` `` bytes (300 KiB).
- **Initialization Handshake:** On power-on (or first transaction), the host sends Generic Chunked Transfer command `0x00` with a 4-byte little-endian payload `u32 = 5` (protocol handshake).
- **Command Dispatch & Hardware Pairing:**
  - Accepts framed repair commands (minimum 8-byte command header + optional payload) from privileged host repair clients and relays them via Generic Chunked Transfer.
  - Paired on the host with a repair-mode GPIO controller (`repair_en` pin) and chip-ID query service exposing repair assertion and repair-state inspection.
  - Unsolicited enclave-to-host messages log `(request, length, info)` and return success.

---

## 5. Internal, Diagnostic & Legacy Endpoints

### 5.1 Endpoint `log ` — Enclave Console Ring Buffer

- **Direction:** Unsolicited enclave-to-host notifications over a single Receive OOL ring buffer.
- **Framing:** `[23:16] = 0x0B`, `[47:32] = u16 write_offset` (`< ring_size`). The host advances its read cursor up to `write_offset` (wrapping around the ring) and flushes newline-terminated ASCII log lines.
- **Versioning:** Present since A7 (`EP 0x01`); **100% unchanged across 13.5, 14.8.3, 26.6.2, and 27.x**.

### 5.2 Endpoint `debu` — Enclave Object & Diagnostics Interface

- **Direction:** Host-initiated synchronous RPC (internal / development builds).
- **OOL Layout:** 1 page send + 1 page receive; max 1024-byte (`0x400`) payload after an 8-byte header.
- **Framing:** `[15:8] = opcode` in request; reply carries 8-bit status in `[15:8]` (`0x00` = OK).
- **Opcodes:** `0x00` Copy from object, `0x01` Copy to object, `0x02` Stat object, `0x03` Create object, `0x04` Share object (used to implement process info inspection, RNG raw data dump, and code-coverage export).
- **Versioning:** **100% unchanged across Generations 13.5, 14.8.3, 26.6.2, and 27.x.**

### 5.3 Endpoint `unit` — Enclave Unit-Test & Trace Recording Harness

- **Direction:** Host-initiated synchronous RPC over fixed endpoint `0x0F`, 1-page (`16 KiB`) OOL send and receive, default 240s timeout.
- **Framing:** `[7:0] = 0x0F`, **`[15:8] = cmd`**, **`[23:16] = seq`** (`mod 127`), `[63:24] = 40-bit inline payload`. Reply echoes `seq` in `[22:16]` (status/cmd in `[15:8]`).
- **Opcode Table (Gen 13.5 -> Gen 14.8.3 -> Gen 26.6.2 -> Gen 27.x):**

| Opcode | Operation | Gen 13.5 (M1/M2) | Gen 14.8.3 (M3) | Gen 26.6.2 | Gen 27.x | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| `0x03` / `0x04` | Select & execute individual test | Yes | Yes | Yes | Yes | `0x04` selects, `0x03` runs |
| `0x05` / `0x07` | Set test input data | Yes | Yes | Yes | Yes | Writes to send OOL |
| `0x06` | Get test output data | Yes | Yes | Yes | Yes | Reads from receive OOL |
| `0x09` | Query available tests | Yes | Yes | Yes | Yes | Returns test count/list |
| `0x0A` | Run all tests | Yes | Yes | Yes | Yes | Returns summary |
| `0x0B` | Run test category | Yes | Yes | Yes | Yes | Category ID in payload |
| `0x0C` | Get test result | Yes | Yes | Yes | Yes | Fetches structured result |
| `0x0D` | List debug variables | Yes | Yes | Yes | Yes | Filter in OOL `[0..3]` |
| `0x0E` | Get debug variable | Yes | Yes | Yes | Yes | Domain + name in OOL |
| `0x0F` | Set debug variable | Yes | Yes | Yes | Yes | Domain + name + `u64` value in OOL |
| `0x10` | Set tunable check mode | **Absent** | **NEW** | Yes | Yes | Boolean in payload |
| `0x11` | **Get trace record decode info** | **Absent** | **Absent** | **Absent** | **NEW** | Replaces removed EP0 CPU trace ops |
| `0x12` | **Start trace recording** | **Absent** | **Absent** | **Absent** | **NEW** | Replaces EP0 `0x32` |
| `0x13` | **Stop trace recording** | **Absent** | **Absent** | **Absent** | **NEW** | Replaces EP0 `0x32` |
| `0x14` | **Get trace record state** | **Absent** | **Absent** | **Absent** | **NEW** | Replaces EP0 `0x35` |

### 5.4 Endpoint `pair` — Component Cryptographic Pairing

- **Direction:** Host-initiated synchronous RPC with 1-page OOL send/receive buffers (internal/factory provisioning).
- **Mailbox Framing:** `[15:8] = op_code`, `[31:16] = u16 length/param`, `[63:32] = optional 4CC tag`.
- **Opcodes:** `0x00` Query `STCK` pairing info or send generic 4CC pairing message (`[63:32] = 4CC`), `0x02` Query `SAMP` pairing info, `0x03` Get `PSKI`, `0x04` Get signing key, `0x05` Query `LYNX` pairing info.
- **Versioning:** Present as an enclave service since A7; **100% wire-identical across Generations 13.5, 14.8.3, 26.6.2, and 27.x**.

### 5.5 Legacy / Retired Endpoints (`arts`, `artr`, `hilo`)

- **`arts` & `artr` (Legacy Anti-Replay Storage & Requests):** Implemented on A7-era hardware backed by dedicated on-board I2C EEPROM anti-replay counters. Completely superseded on all Apple Silicon generations (13.5 through 27.x) by `xarm` and `xars` (Gigalocker).
- **`hilo`:** Legacy internal auxiliary endpoint name; no active host driver exists in production 13.5, 14.8.3, 26.6.2, or 27.x system software.

---

## 6. Consolidated Version-Delta Summary (Legacy A7 -> 13.5 -> 14.8.3 -> 26.6.2 -> 27.x)

### 6.1 Legacy (A7) -> Generation 13.5 (M1 / M2)

- **Architectural Shift:** Replaces static endpoint IDs, flat `SEPA` boot arguments, and EEPROM-backed `arts`/`artr` with dynamic Discovery (`0xFD`), directory-indexed Boot SHMEM (`0xFE` with `CINP`/`GALF`/`OPLA`/`IPIS`/`TOCS`), Generic Multi-Chunk OOL Transfer (`0xFC`–`0xFF`), and dual-bank Gigalocker persistent storage (`xarm`/`xars` with CRC-16/CCITT-FALSE and `0x9000`-byte `.gl` slots).
- **New Production Endpoints:** Introduces `xarm`, `xars`, `hibe`, `pnon` (`tag = 0x01`), `stac` (`0x01`–`0x16`), `hdcp` (`0x00`–`0x27`), and `skdl`, and expands `sks ` to 84 opcodes (`0x00`–`0x53`, including `0x4D` header v1/v2 negotiation) and `sbio` to 77 active commands (`0x01`–`0x57`) over Generic Chunked Transfer.
- **Boot ROM & `cntl`:** Adds Boot ROM `0x08` (RAM resume), `0x24` (Trusted Memory Manifest -> `0x88`), `0x25` (Boot Patch -> `0x89`), `0xD2` panic streaming, and `cntl` auxiliary DMA (`0x1B`–`0x20`) and controlled panic/erase (`0x25`–`0x27`).

### 6.2 Generation 13.5 (M1 / M2) -> Generation 14.8.3 (M3 / Pro / Max)

- **`cntl` (`0x00`):** Adds unsolicited enclave-to-host platform info notification `0x29`.
- **`xars`:** Upgrades `0x12` from zero-length commit to optional manifest hash OOL (`<= 48` bytes), and adds `0x15` (`bncn` boot nonce), `0x16` (commit security epochs), and `0x17` (get full security epochs). (`xarm`, `.gl`, and `GALF` remain 100% identical to 13.5.)
- **`sks `:** Adds four opcodes — `0x54` (keychain backup wrap), `0x55` (keychain backup unwrap), `0x56` (backup auth key op), and `0x57` (`kdf`) — bringing the active set from 84 to 88 ops, and bumps `0x07`, `0x19`, and `0x1F` schemas.
- **`scrd`:** Adds explicit startup initialization (`0x0A` via `request_kind = 0x04`), advances host command context from v1 to v2, and integrates Lockdown Mode over `scrd`.
- **`unit` (`0x0F`):** Adds `0x10` (`Set tunable check mode`).
- **Unchanged:** `0xFF`, `0xFE`/`GALF`, `0xFD`, `xarm`, `hibe`, `pnon`, `sbio`, `stac`, `hdcp`, `skdl`, `sse `, `log `, `debu`, `pair`, and Generic Chunked Transfer are 100% wire-identical between 13.5 and 14.8.3.

### 6.3 Generation 14.8.3 (M3) -> Generation 26.6.2 (M4 / A18 Pro)

- **Boot ROM (`0xFF`) & Boot SHMEM (`0xFE`):** Packs optional multi-slot boot-slot ID into the upper nibble of Boot ROM `0x25` `param`; expands `GALF` beyond `TRAx`-only to populate `OPES`, `spif`, and `DPES` entries; adds standalone TXM channel mapping.
- **`cntl` (`0x00`):** Adds CPU trace controls (`0x32`–`0x35`) and host PRNG entropy fetch (`0x36`).
- **`xarm` & `xars`:** Adds `xarm` silent one-way disable notifications (`0x1D`–`0x1F`); expands `xars` with `0x0F` slot-output mode, `0x12` explicit `(slot, has_hash)` bytes `6..7`, AP boot-slot management (`0x18`–`0x1C`), and auxiliary SE app hash (`0x20`).
- **`sks `:** Retires `0x00` (`hello`), adds `0x58` (`identity_migrate`) and `0x59` (`get_dsme_key`) (89 active ops), and advances several schemas (`0x01` v5, `0x02` v1, `0x04` v1, `0x07` v3, `0x0D` v1, `0x1E` v1, `0x2C` v1, `0x41` v1, `0x46` v1, `0x57` v1).
- **`sbio`:** Adds five factory/power/root-key commands (`0x59`–`0x5D`, bringing active count from 77 to 82).
- **`sse `:** Adds `tag = 0x03` communication probe and inner command `0x19` attestation certificate chain retrieval.

### 6.4 Generation 26.6.2 (M4 / A18 Pro) -> Generation 27.x (M5 / M6)

- **New Endpoint `srep`:** Added in 27.x for secure hardware repair over Generic Chunked Transfer (32 KiB OOL, init command `0x00` payload `u32 = 5`).
- **`pnon` Framing Upgrade:** Migrated from `tag = 0x01` (16-bit length, `0x7F24` max, 32-bit status in `[63:32]`) to `tag = 0x02` (32-bit length in `[63:32]`, `` `0x14000` `` / 80 KiB max, 8-bit status in `[23:16]`). Clean-room clients targeting 27.x should use `tag = 0x02` (which modern M-series enclave firmware already supports).
- **`cntl` (`0x00`) & `unit` (`0x0F`) Updates:** Added `0x2A` (Host Sleep Ready) on `cntl`; migrated CPU trace control (`0x32`–`0x35`) off `cntl` and onto `unit` (`0x11`–`0x14`).
- **`xarm` Analytics & `GALF`:** Added enclave-initiated opcode `0x21` on `xarm`, set `GALF` `TRAx` bit `1` (`2` normal / `3` obliteration), and added `DPES` debug bits; enabled unbounded early-boot waits on `xars` `0x17`/`0x18`.
- **`sks ` Expansion:** Added bulk per-file key creation (`0x5F`) and five new PKI/smartcard operations (`0x5A`–`0x5E`); upgraded `0x19` to v2 and `0x33`–`0x38` to v1 schemas; retired `0x12` (`escrow_keys_create`) and `0x4E` (sibling VEK) (93 active ops).
- **`sbio` Expansion:** Added ANE biometric model loading (`0x5E`), enclave info (`0x5F`), and structured logging (`0x60`–`0x61`), raising max logical transfer from 300 KiB to 5 MiB (`` `0x500000` ``); deprecated five legacy capture/logging commands (`0x09`–`0x0B`, `0x2A`, `0x2C`; 81 active ops); bumped template-update/background-op result structs to v3.
- **`sse ` Continuation Reads & `scrd` Sideband v2:** `sse ` loops `tag = 0x04` continuation reads when a reply saturates the 16 KiB OOL buffer; `scrd` advances its response metadata sideband from v1 to v2 (and host context to v3) without changing the PMU double-click acknowledgement trigger.
- **Within-Generation Parity:** Zero protocol, endpoint, or capability differences exist across M1/M1 Pro/M2/M2 Pro (Gen 13.5), across M3/M3 Pro/M3 Max (Gen 14.8.3), or across M5/M6 (Gen 27.x).
