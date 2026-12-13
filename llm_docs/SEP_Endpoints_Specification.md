# Secure Enclave Processor (SEP) Complete Endpoint Protocol Specification

> **Document Type:** Clean-Room Hardware & Mailbox Protocol Specification
> **Target Generations:**
> - **Legacy Generation (A7-class / 2015–2016 Enclave Firmware)** — historical baseline
> - **Generation 26.6.2 (M4-class & A18 Pro)** — System Software 26.6.2
> - **Generation 27.x (M5 & M6)** — System Software 27.2 / 27.3 (M5 and M6 verified wire-identical across all enclave services)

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

The enclave exposes **22 distinct endpoints** across four functional classes, plus **2 shared transport/proxy layers**. Endpoint numbers for dynamically discovered services are assigned at boot via Endpoint `0xFD`; typical runtime numbers on modern platforms are shown for reference, but host drivers must match by the 4-byte ASCII service name rather than hardcoding dynamic IDs.

| Service / ID | Typical Ep | Role / Domain | Legacy (A7) | Gen 26.6.2 (M4/A18 Pro) | Gen 27.x (M5/M6) | Open-Source Linux Coverage |
| --- | --- | --- | --- | --- | --- | --- |
| Boot ROM | `0xFF` | Early ROM boot, image load, nonce, panic log | Present (basic) | Active (incl. patch & trusted memory manifest) | Identical to 26.6.2 | Booted by stage-1 loader |
| Boot SHMEM | `0xFE` | Pre-OS shared memory handoff (`GALF`/`TOCS`) & timebase | Absent | Active | Identical (+ `GALF` flag growth) | Active |
| Discovery | `0xFD` | Dynamic endpoint name & OOL page layout broadcast | Absent (static IDs) | Active | Identical to 26.6.2 | Full |
| `cntl` | `0x00` | OOL/DMA mapping, sleep/wake/nap, PRNG entropy, panic | Present (core subset) | Active (`0x01`–`0x36`) | **Delta:** adds `0x2A` sleep-ready; removes `0x32`–`0x35` CPU trace | Full (core subset) |
| `xarm` | `0x13` | Enclave-master persistent anti-replay store (Gigalocker) | Absent (`arts`/`artr`) | Active (`0x00`–`0x1F`) | **Delta:** adds `0x21` analytics | Active (`0x00`–`0x1F`) |
| `xars` | `0x10` | Host-master persistent store, flush barrier, AP nonce slots | Absent (`arts`/`artr`) | Active (`0x02`–`0x20`) | Identical (+ boot timeout gating) | Unimplemented |
| `hibe` | `0x14` | Secure hibernation key wrap & resume authentication | Absent | Active (`0x00`, `0x01`) | Identical to 26.6.2 | Attach-only |
| `pnon` | `0x15` | Local boot policy & policy nonce verification | Absent | Active (`tag=0x01`, 16-bit len, 32 KiB max) | **Wire Upgrade:** `tag=0x02`, 32-bit len, 80 KiB max, 8-bit status | Read-only digest (`tag=0x02`) |
| `sks ` | `0x12` | Keybags, data-protection class keys, file-vault keys, PKI tokens | Present (fixed EP `0x07`) | Active (`0x01`–`0x59`, 91 ops) | **Delta:** adds `0x5A`–`0x5F` (bulk PFK + PKI v1); removes `0x4E` | Partial (24 ops) |
| `scrd` | `0x0A` | Authorization context & policy evaluation engine | Present (fixed EP `0x0A`, 14 ops) | Active (`tag=1/4`, response v1) | **Delta:** response payload v2, expanded telemetry | Partial (6 ops) |
| `sbio` | `0x08` | Biometric sensor matching, enrollment, catacomb storage | Present (fixed EP `0x08`, 58 ops) | Active (94 ops, `0x01`–`0x5E`) | **Delta:** 98 ops (`0x01`–`0x62`: adds ANE model load & new logging; deprecates 5 legacy ops) | Active (built-in sensor) |
| `stac` | `0x18` | Cryptographic pairing & secure intent for authenticated peripherals | Absent | Active (`0x02`–`0x16`) | Identical wire protocol | Online power-state only (`0x0F`) |
| `hdcp` | `0x0E` | Display link content protection cryptographic offload | Absent | Active (38 ops, `0x00`–`0x27`) | Identical to 26.6.2 | Unimplemented |
| `skdl` | `0x17` | Kernel extension deny-list enforcement & receipts | Absent | Active (`0x01`, `0x04`, `0x06`, `0x07` + passthrough) | Identical to 26.6.2 | Attach-only |
| `sse ` | `0x0C` | Secure element applet bridge, attestation certs, blessed user | Present (early ACL) | Active (`tag=1..3`, `'SSEc'` inner cmds) | **Delta:** adds multi-chunk `tag=0x04` continuation loop | Attach-only |
| `srep` | Dynamic | Secure hardware repair authorization & state service | Absent | **Absent** | **NEW IN 27.x** (chunked transfer, init cmd `0x00` payload `5`) | Unimplemented |
| `log ` | `0x01` | Enclave console syslog ring buffer | Present (fixed EP `0x01`) | Active (internal/dev) | Identical to 26.6.2 | Diagnostic |
| `debu` | Dynamic | Enclave object inspection, RNG dump, coverage | Present (dev builds) | Active (internal/dev, `0x00`–`0x04`) | Identical to 26.6.2 | None |
| `unit` | `0x0F` | Enclave unit-test harness & runtime trace recording | Present (dev builds) | Active (`0x03`–`0x10`) | **Delta:** adds `0x11`–`0x14` trace recording (moved from `cntl`) | None |
| `pair` | Dynamic | Factory component cryptographic pairing | Present (early service) | Active (`0x00`, `0x02`–`0x05`, 4CC) | Identical to 26.6.2 | None |
| `hilo` | Legacy | Legacy internal test/auxiliary service | Legacy | Stubbed / absent in production | Absent in production | None |
| `arts` / `artr` | Legacy | Legacy EEPROM anti-replay storage & request endpoints | Present (EEPROM-backed) | Superseded by `xarm`/`xars` | Superseded by `xarm`/`xars` | Superseded |

---

## 2. Shared Framing & Proxy Layers

### 2.1 Generic Multi-Chunk OOL Transfer Layer

Used by **`sbio`**, **`stac`**, **`skdl`**, and **`srep`** to exchange payloads larger than a single OOL buffer without per-endpoint fragmentation logic.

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
| `0x04` | `u32` | `total_length` | Total logical payload size across all chunks (up to endpoint max, e.g., `0x4B000` or `0x100000`) |
| `0x08` | `u32` | `offset` | Byte offset of this chunk within the logical payload (`0` on `FIRST`) |
| `0x0C` | `u32` | `flags` | Caller transaction flags |
| `0x10` | `u32` | `status` | `0` on data packets; transport error code on `0xFF` error packets |
| `0x14` | `u32` | `command` | Endpoint command identifier (mirrors mailbox `[31:16]`) |
| `0x18` | `u32` | `chunk_length` | Number of payload bytes following this 28-byte header (`<= ool_size - 28`) |

- **Version Notes:** Identical across 26.6.2 and 27.x (27.x adds an internal per-command buffer hook stub returning unsupported status, with zero wire format change). Did not exist in the A7 legacy firmware.

### 2.2 Isolated Co-Environment Mailbox Proxy

On modern SoCs with an isolated secure co-environment alongside the main host kernel, a dedicated proxy driver relays enclave mailbox outbox-not-empty interrupts, I/O MMU mapper active/inactive state transitions, and enclave power-up/power-down barriers over a secure RPC channel to that co-environment. This proxy introduces no new SEP mailbox opcodes of its own; it arbitrates ownership of the existing mailbox and mapper resources during power transitions. Unchanged between 26.6.2 and 27.x; absent on A7.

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
| `0x06` | Boot Firmware Image | `0` | `img4_paddr >> 12` | `0x6A` | Hand off signed enclave firmware image |
| `0x07` | Send Anti-Replay Table | `0` | `art_paddr >> 12` | `0x6B` | Pass legacy anti-replay boot buffer |
| `0x08` | Resume From RAM | `0` | `0` | `0x6C` | Fast resume from retained enclave RAM |
| `0x24` | Boot Patch | `0` | `patch_paddr >> shift` | `0x88` | Load ROM/runtime firmware patch image |
| `0x25` | Load Trusted Memory Manifest | Boot slot (`0`–`15`; `0xAA` default) | `manifest_paddr >> shift` | `0x89` | Supply trusted memory manifest before OS start |

- **ROM-to-Host Replies & Unsolicited Messages (`[23:16]`):**
  - `0x00` / `0xC7`: ROM error (`data = 0x1E` indicates platform does not support ROM boot-integrity check retrieval).
  - `0x65`–`0x66`: Ping / generic acknowledgement.
  - `0x67`–`0x68`: Nonce length (`0xA0` bits) and 32-bit nonce words.
  - `0x69`–`0x6C`: Accepted TZ0, firmware image, anti-replay table, or RAM resume.
  - `0x82`–`0x83`: Extended ROM data / integrity check value responses.
  - `0x88`–`0x89`: Patch and memory-manifest acknowledgements.
  - `0xC9`: Structured numeric boot progress log (`param` = code, `data` = value).
  - `0xCA`: Packed ASCII boot log (`param` = `1..4` characters packed little-endian in `data`; `param == 0` flushes buffered line).
  - `0xD2`: Enclave ROM panic trace word appended to the host panic ring buffer.
  - `0xFF`: Fatal ROM boot error (host records boot failure and may force recovery mode on subsequent boot).
- **Versioning:** A7 legacy ROM supported basic Ping, Nonce, TZ0, Firmware Image, and Anti-Replay Table. Modern 26.6.2 and 27.x add Boot Patch (`0x24`), memory-manifest handoff (`0x25`), fast RAM resume (`0x08`), and structured panic streaming (`0xD2`). Wire-identical between 26.6.2 and 27.x.

### 3.2 Endpoint `0xFE` — Boot Shared Memory Handoff & Timebase

- **Direction:** Host-to-enclave during boot initialization and timebase synchronization.
- **Framing:** `[7:0] = 0xFE`, `[15:8] = 0`, `[31:16] = size_in_4KiB_pages`, `[63:32] = iova >> 12`.
- **Payload:** A `TOCS` table of contents containing typed boot-handoff blobs (`GALF` platform flags, `OPLA` policy, `IPIS` platform info, `CINP` configuration inputs), plus host monotonic timebase offset updates. (Full byte-level layout of `TOCS`/`GALF` is documented in the companion Gigalocker specification.)
- **Versioning:** Absent on A7; active in 26.6.2 and 27.x with identical mailbox framing.

### 3.3 Endpoint `0xFD` — Dynamic Endpoint Discovery

- **Direction:** Unsolicited enclave-to-host broadcast immediately after enclave OS boot.
- **Framing (`[7:0] = 0xFD`, `[15:8] = 0`, `[23:16] = opcode`):**

| Opcode | `[31:24]` | `[63:32]` | Meaning |
| --- | --- | --- | --- |
| `0x00` | `ep_id` | 4-byte ASCII service name (big-endian character order, space-padded) | Advertises a dynamic endpoint's numeric ID and 4CC service name (max 253 entries) |
| `0x01` | `ep_id` | `[39:32]=in_min`, `[47:40]=in_max`, `[55:48]=out_min`, `[63:56]=out_max` | Advertises OOL buffer page counts (in 16 KiB pages) for send (`in`) and receive (`out`) |

- **Duplicate Handling:** Re-advertising an identical `(ep_id, name)` or identical OOL bounds logs a warning and is ignored; conflicting re-advertisements are rejected.
- **Versioning:** Absent on A7 (where endpoints used fixed numeric IDs); identical across 26.6.2 and 27.x.

### 3.4 Endpoint `0x00` (`cntl`) — Enclave Control Channel

- **Direction:** Bidirectional. Host-initiated requests carry a non-zero transaction tag in `[15:8]` (allocated from a host command pool) and wait for a reply echoing that tag; unsolicited enclave notifications carry `tag = 0x00`.
- **Host-to-Enclave Opcodes (`[23:16]`):**

| Opcode | Name | Param `[31:24]` | Data `[63:32]` | Legacy (A7) | Gen 26.6.2 | Gen 27.x | Purpose |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `0x01` | NOP | `0` | `0` | Yes | Yes | Yes | No-op / liveness ping |
| `0x02` | Set OOL In Addr | `target_ep` | `iova >> 12` | Yes | Yes | Yes | Register host-to-enclave OOL base address |
| `0x03` | Set OOL Out Addr | `target_ep` | `iova >> 12` | Yes | Yes | Yes | Register enclave-to-host OOL base address |
| `0x04` | Set OOL In Size | `target_ep` | `byte_length` | Yes | Yes | Yes | Declare host-to-enclave OOL buffer size (sent before `0x02`) |
| `0x05` | Set OOL Out Size | `target_ep` | `byte_length` | Yes | Yes | Yes | Declare enclave-to-host OOL buffer size (sent before `0x03`) |
| `0x0A` | Console Input | ASCII char | `0` | Yes | Yes | Yes | Deliver debug console character |
| `0x0C` | Sleep | Sleep type | `0` | Yes (type `2`) | Yes | Yes | Request enclave power-state sleep transition |
| `0x0D` | Wake | `0` | `0` | Yes | Yes | Yes | Notify enclave of host wake |
| `0x12` | Nap OK | `0` | `0` | Yes | Yes | Yes | Grant enclave permission to enter idle nap (sent in response to `0x11`) |
| `0x13` | Nap | `0` | `0` | Yes | Yes | Yes | Host-initiated nap transition |
| `0x14` | Security Mode Request | Mode | `0` | Yes | Yes | Yes | Query or transition security mode |
| `0x18` | Self Test | `0` | `0` | Partial | Yes | Yes | Invoke enclave built-in self-test |
| `0x1B` | Set DMA In Addr Lo | `target_ep` | `addr >> 12` | No | Yes | Yes | Configure auxiliary DMA-in region (address) |
| `0x1C` | Set DMA Out Addr Lo | `target_ep` | `addr >> 12` | No | Yes | Yes | Configure auxiliary DMA-out region (address) |
| `0x1D` | Set DMA In Addr Hi | `target_ep` | `addr_hi >> 12` | No | Yes | Yes | Configure auxiliary DMA-in secondary region |
| `0x1E` | Set DMA Out Addr Hi | `target_ep` | `addr_hi >> 12` | No | Yes | Yes | Configure auxiliary DMA-out secondary region |
| `0x1F` | Set DMA In Size | `target_ep` | `byte_length` | No | Yes | Yes | Declare auxiliary DMA-in size |
| `0x20` | Set DMA Out Size | `target_ep` | `byte_length` | No | Yes | Yes | Declare auxiliary DMA-out size |
| `0x25` | Erase Install | `0` | `0` | No | Yes | Yes | Trigger secure erase / obliteration workflow |
| `0x26` | Microkernel Panic | `0` | `0` | No | Yes | Yes | Request controlled enclave microkernel panic dump |
| `0x27` | Enclave OS Panic | `0` | `0` | No | Yes | Yes | Request controlled enclave supervisor panic dump |
| `0x2A` | **Host Sleep Ready** | `0` | `0` | No | **Absent** | **NEW** | Fire-and-forget notification that host is ready for sleep |
| `0x32` | CPU Trace Start/Stop | `0` / `1` | `0` | No | Yes | **Removed** | Start/stop enclave CPU trace (moved to `unit` `0x12`/`0x13` in 27.x) |
| `0x33` | CPU Trace Wraparound | `0` / `1` | `0` | No | Yes | **Removed** | Configure trace ring wraparound (removed in 27.x) |
| `0x34` | CPU Trace Reset | `0` | `0` | No | Yes | **Removed** | Reset trace buffer (removed in 27.x) |
| `0x35` | CPU Trace Stream Fill | `0` | `0` | No | Yes | **Removed** | Read trace fill level (moved to `unit` `0x14` in 27.x) |
| `0x36` | Get Host PRNG Entropy | `0` | `0` | No | Yes | Yes | Request 32 bits of hardware TRNG entropy for host CSPRNG; reply `[31:24]=status` (`0`=ok, `2`=busy/retry), `[63:32]=u32 entropy`; host wipes stack copy after use |

- **Unsolicited Enclave-to-Host Notifications (`tag = 0x00`, `[23:16]`):**
  - `0x01`: NOP (discarded).
  - `0x0D`: Active / boot-complete notification (present since A7).
  - `0x10`: Key-wrapping subsystem active.
  - `0x11`: Idle nap request; host immediately replies with `0x12` (`Nap OK`).
  - `0x15`: Enclave OS fully active (all early services ready).
  - `0x29`: Enclave platform info word carried in `[63:32]`.

---

## 4. Production Runtime Endpoints

### 4.1 Endpoints `xarm` & `xars` — Persistent Anti-Replay Storage (Gigalocker)

Full byte-level wire formats, CRC-16/CCITT-FALSE integrity rules, Bank 0 (`USER`) vs Bank 1 (`SEP`) addressing, recovery window `{N, N+1}` semantics, and error/NACK replies are specified in the companion [SEP_Gigalocker_Specification.md](file:///home/user/asahi_re/out/SEP_Gigalocker_Specification.md). Summary for completeness:

- **`xarm` (Enclave-Master):** Enclave sends storage requests (`0x00` root read, `0x01` root write, `0x05` session read, `0x06` session write, `0x07` session delete, `0x0E` query protected, `0x13` get OS UUID, `0x1D`–`0x1F` disable/lockout notifications; **27.x adds `0x21` analytics submission**) and host replies with status/data.
- **`xars` (Host-Master):** Host sends lifecycle & maintenance commands (`0x02`–`0x04` mount/unmount/flush, `0x08`–`0x0D` obliteration/diagnostics, `0x0F`–`0x12` status/epoch queries, `0x14`–`0x15` backup/policy, `0x16`–`0x19` AP boot-nonce slot management—generate, get slot info, delete slot, promote slot—used by the host boot-nonce daemon, `0x1A`–`0x1C` & `0x20` extended maintenance).
- **Legacy Provenance:** Absent on A7; A7 used hardware EEPROM-backed `arts` and `artr` endpoints instead.

### 4.2 Endpoint `hibe` — Secure Hibernation

- **Direction:** Host-initiated synchronous RPC.
- **OOL Layout:** 1 page (`16 KiB`) send + 1 page (`16 KiB`) receive (`0x01010101`).
- **Framing:** `[7:0] = ep`, `[15:8] = 0`, `[23:16] = opcode`, `[63:24] = 0`. Reply echoes `[23:16] = 0x00` upon completion.

| Opcode | Name | Send OOL | Receive OOL | Purpose |
| --- | --- | --- | --- | --- |
| `0x00` | Prepare to Hibernate | Empty | **132 bytes (`0x84`)**: `+0x00` 64B wrapped hibernation key, `+0x40` 4B ROM hibernation tag/payload, `+0x44` 64B resume authentication blob | Generate & wrap ephemeral hibernation encryption material and resume token before memory image write |
| `0x01` | Resume From Hibernation | **64 bytes**: resume authentication blob | Empty | Authenticate hibernation wake and re-establish enclave state |

- **Versioning:** Absent on A7. Wire-identical between 26.6.2 and 27.x.

### 4.3 Endpoint `pnon` — Local Boot Policy & Policy Nonce

- **Direction:** Host-initiated synchronous RPC.
- **OOL Layout:** Multi-page OOL (typically 4–7 pages in 26.6.2; up to 5 pages = `0x14000` bytes / 80 KiB in 27.x).
- **MAJOR VERSION DELTA — Mailbox Wire Framing:**

| Generation | Request Mailbox Word | Reply Mailbox Word | Max OOL Payload |
| --- | --- | --- | --- |
| **Gen 26.6.2 (M4 / A18 Pro)** | `[7:0]=ep`, `[15:8]=0x01`, `[31:16]=u16 in_len`, `[47:32]=u16 param`, `[63:48]=0` | `[7:0]=ep`, `[15:8]=0x01` (echoed), `[31:16]=u16 out_len`, `[63:32]=u32 status` | `0x7F24` bytes (32,548 B) |
| **Gen 27.x (M5 / M6)** | `[7:0]=ep`, `[15:8]=0x02`, `[31:16]=0`, `[63:32]=u32 in_len` | `[7:0]=ep`, `[15:8]=0x02`, `[23:16]=u8 status`, `[31:24]=0`, `[63:32]=u32 out_len` | `0x14000` bytes (81,920 B) |

  *(Note: Enclave firmware on recent M-series silicon already accepts the `tag=0x02` 32-bit length framing even on earlier host OS releases; Gen 27.x host software exclusively emits `tag=0x02` and rejects replies whose tag is not `0x02` or whose length exceeds `0x14000`.)*

- **Inner OOL Payload Framing:**
  - Request and reply OOL payloads begin with a 32-byte header: 4-byte little-endian signature (`0x42506368` / `'hcPB'` for host request; `0x42507268` / `'hrPB'` for enclave reply), followed by a 32-bit inner command selector (for example, `0x0E` reads the blessed Local Policy nonce digest, returning a 48-byte SHA-384 digest immediately after the 32-byte reply header) and command-specific metadata.
  - All boot policy management operations (reading/updating signed local policy, verifying boot security level, generating/updating policy nonces) are passed transparently through this single OOL RPC carrier.
  - **Clarification vs Boot Nonce:** AP boot-nonce slot generation/promotion/deletion is **not** handled by `pnon`; it is routed through `xars` (`0x16`–`0x19`).
- **Versioning:** Absent on A7. Upgraded from `tag=0x01` (16-bit length) to `tag=0x02` (32-bit length, 80 KiB cap) between 26.6.2 and 27.x.

### 4.4 Endpoint `sks ` — Secure Key Store

- **Direction:** Primarily host-initiated synchronous RPC, plus unsolicited enclave-to-host state notifications.
- **OOL Layout:** Typically 1–2 pages (`16–32 KiB`) send and receive (advertised via Discovery).
- **Mailbox Framing:**
  - **Request:** `[7:0]=ep`, `[15:8]=opcode` (`0x01`–`0x5F`, bit 7 clear), `[23:16]=seq`, `[31:24]=0`, `[47:32]=u16 in_len`, `[63:48]=0`.
  - **Reply:** `[7:0]=ep`, `[15:8]=opcode | 0x80` (bit 7 set = reply), `[23:16]=seq`, `[31:24]=i8 transport_status`, `[47:32]=u16 out_len`, `[63:48]=0`.
  - **Unsolicited Enclave-to-Host Notifications (`[15:8]` has bit 7 clear):**
    - `0x03`: Keys available (`[63:32]` = handle/state).
    - `0x07`: Secure-element recovery event (`[63:32]` = recovery code).
    - Other values: Device lock-state change notification (`[23:16]` = sub-state, `[63:32]` = keybag handle/state).
- **OOL Payload Encoding:** Structured binary header (version negotiated at startup via opcode `0x4D` `Query Capabilities`: host negotiates `v2` if supported, falling back to `v1`) followed by DER-encoded key-value parameter dictionaries.
- **Complete Opcode Map (Gen 26.6.2 vs Gen 27.x):**

| Opcode | Operation | Gen 26.6.2 | Gen 27.x | Category |
| --- | --- | --- | --- | --- |
| `0x01` | Create Keybag (v4/v5) | Yes | Yes | Keybag lifecycle |
| `0x02` | Copy Keybag (base/v1) | Yes | Yes | Keybag lifecycle |
| `0x03` | Load Keybag | Yes | Yes | Keybag lifecycle |
| `0x04` | Change Lock State (v1) | Yes | Yes | Lock / unlock |
| `0x05` | Unload Keybag | Yes | Yes | Keybag lifecycle |
| `0x06` | Copy Keybag UUID | Yes | Yes | Keybag metadata |
| `0x07` | Change Secret (v3) | Yes | Yes | Passcode / secret |
| `0x08` | Keychain Wrap | Yes | Yes | Keychain crypto |
| `0x09` | Unwrap Per-File Key (v1/v2) | Yes | Yes | Filesystem crypto |
| `0x0A` | Null Class-D Key | Yes | Yes | Filesystem crypto |
| `0x0D` | Make System Keybag (v1) | Yes | Yes | Keybag lifecycle |
| `0x0E` | Set Public Backup Keybag | Yes | Yes | Backup |
| `0x0F` | Rewrap Per-File Key (v3) | Yes | Yes | Filesystem crypto |
| `0x10` | New Per-File Key (v2) | Yes | Yes | Filesystem crypto |
| `0x11` | Make Public Backup Bag | Yes | Yes | Backup |
| `0x13` | Escrow Stash Create (base/v1) | Yes | Yes | Escrow / stash |
| `0x14` | Escrow Stash Load (v1) | Yes | Yes | Escrow / stash |
| `0x15` | Escrow Stash Commit | Yes | Yes | Escrow / stash |
| `0x16` | Escrow Stash Destroy | Yes | Yes | Escrow / stash |
| `0x17` | Drain Backup Keys (base/v1) | Yes | Yes | Backup |
| `0x18` | Device State Transition | Yes | Yes | Lock / unlock |
| `0x19` | Get Device State (base/v1) | Yes | Yes | Lock / unlock |
| `0x1A` | Generic Operation | Yes | Yes | Extensible dispatch |
| `0x1B` | Client Terminate (v1) | Yes | Yes | Session lifecycle |
| `0x1C` | Authentication Token Create | Yes | Yes | Auth tokens |
| `0x1D` | Authentication Token Verify | Yes | Yes | Auth tokens |
| `0x1E` | Recover With Escrow Bag (v1) | Yes | Yes | Escrow / recovery |
| `0x1F` | Backup Per-File Key (base/v2) | Yes | Yes | Backup |
| `0x20` | Factory Data HMAC | Yes | Yes | Platform crypto |
| `0x21` | Verify Secret (v1) | Yes | Yes | Passcode / secret |
| `0x23` | Get Configuration | Yes | Yes | Policy config |
| `0x24` | Set Configuration | Yes | Yes | Policy config |
| `0x25` | Remote Session Operate | Yes | Yes | Remote pairing |
| `0x26` | Remote Session | Yes | Yes | Remote pairing |
| `0x27` | Create Signing Key (v1) | Yes | Yes | Remote signing |
| `0x28` | Sign Remote Signing Key | Yes | Yes | Remote signing |
| `0x29` | Escrow Stash Enable | Yes | Yes | Escrow / stash |
| `0x2A` | Set Environment | Yes | Yes | Boot env config |
| `0x2B` | Escrow Stash Persist | Yes | Yes | Escrow / stash |
| `0x2C` | Escrow Keys Unlock (v1) | Yes | Yes | Escrow / recovery |
| `0x2D` | Public Backup Handle For Handle | Yes | Yes | Backup |
| `0x2E` | Unload Public Backup Keybag | Yes | Yes | Backup |
| `0x2F` | Handle Timer Fire | Yes | Yes | Grace / lockout timer |
| `0x30` | Unload Session Keybags | Yes | Yes | Session lifecycle |
| `0x31` | New Media Key (base/v1) | Yes | Yes | Volume media key |
| `0x32` | Unwrap Media Key (base/v1) | Yes | Yes | Volume media key |
| `0x33` | Remote Peer Get State | Base | **v1 (filtered)** | Remote peer |
| `0x34` | Remote Peer Drop | Base | **v1 (filtered)** | Remote peer |
| `0x35` | PKI / Smartcard Register | Base | **v1** | PKI token auth |
| `0x36` | PKI / Smartcard Unregister | Base | **v1** | PKI token auth |
| `0x37` | PKI / Smartcard Request | Unlock only | **v1 (generalized)** | PKI token auth |
| `0x38` | PKI / Smartcard Unlock | Base | **v1 (op unlock)** | PKI token auth |
| `0x3C` | Invalidate Sync Bags | Yes | Yes | Sync keybags |
| `0x3D` | Copy Volume Cookie (v1) | Yes | Yes | Volume metadata |
| `0x3E` | Attestation Collection | Yes | Yes | Device attestation |
| `0x3F` | Attestation Generate | Yes | Yes | Device attestation |
| `0x40` | FileVault New Volume Key (VEK) | Yes | Yes | Full-disk encryption |
| `0x41` | FileVault Unwrap VEK (base/v1) | Yes | Yes | Full-disk encryption |
| `0x42` | FileVault New Key-Encrypting Key (KEK) | Yes | Yes | Full-disk encryption |
| `0x43` | FileVault Rewrap KEK | Yes | Yes | Full-disk encryption |
| `0x44` | FileVault Get Size | Yes | Yes | Full-disk encryption |
| `0x45` | Keychain Unwrap | Yes | Yes | Keychain crypto |
| `0x46` | Drop Auxiliary Auth (v1) | Yes | Yes | Auth tokens |
| `0x47` | FileVault Set Protection | Yes | Yes | Full-disk encryption |
| `0x48` | FileVault Get Blob State | Yes | Yes | Full-disk encryption |
| `0x49` | Invalidate Keybag | Yes | Yes | Keybag lifecycle |
| `0x4A` | Keybag Persona Create (v1) | Yes | Yes | Multi-persona |
| `0x4B` | Keybag Persona Delete | Yes | Yes | Multi-persona |
| `0x4C` | Keybag Persona List | Yes | Yes | Multi-persona |
| `0x4D` | Query Capabilities (header version neg.) | Yes | Yes | Protocol negotiation |
| `0x4E` | FileVault New Sibling VEK | Yes | **Removed** | Full-disk encryption |
| `0x4F` | Media DRM Key Operation | Yes | Yes | Media crypto |
| `0x50` | Volume Backup Operation | Yes | Yes | Volume backup |
| `0x51` | Identity Operation | Yes | Yes | User identity |
| `0x52` | Identity Migrate Handle 0 | Yes | Yes | User identity |
| `0x53` | Last User Operation | Yes | Yes | Multi-user |
| `0x54` | Keychain Backup Wrap Data | Yes | Yes | Keychain backup |
| `0x55` | Keychain Backup Unwrap Data | Yes | Yes | Keychain backup |
| `0x56` | Backup Authentication Key Op | Yes | Yes | Backup |
| `0x58` | Identity Migrate | Yes | Yes | User identity |
| `0x59` | Get Data-Store Encryption Key | Yes | Yes | Volume crypto |
| `0x5A` | **PKI / Smartcard Set Password** | **Absent** | **NEW** | PKI token auth |
| `0x5B` | **PKI / Smartcard Op Register** | **Absent** | **NEW** | PKI token auth |
| `0x5C` | **PKI / Smartcard Get Info** | **Absent** | **NEW** | PKI token auth |
| `0x5D` | **PKI / Smartcard List** | **Absent** | **NEW** | PKI token auth |
| `0x5E` | **PKI / Smartcard Op Verify** | **Absent** | **NEW** | PKI token auth |
| `0x5F` | **New Per-File Key Bulk** | **Absent** | **NEW** | Bulk filesystem crypto |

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
  - Bytes `0..3`: ASCII magic `'DRCS'` (`0x53435244` big-endian / `0x44524353` little-endian)
  - Byte `4`: `u8` command selector
  - Byte `5`: `u8` command options / log level (e.g., `0x28` during init)
  - Byte `6`: `u8` reserved (`0`)
  - Byte `7`: `u8` protocol version (`0`)
- **Core Inner Command Selectors:**
  - `0x02`: Delete authorization context
  - `0x03`: Verify policy against context credentials (e.g., biometric enrollment, device-owner biometry, passcode, push-button physical presence, secure intent, double-press + bio)
  - `0x0A`: Initialize credential engine (sent once at startup with `request_kind = 0x04` and 8-byte command payload)
  - `0x13`: Externalize context handle
  - `0x20`: Verify access-control-list constraint
  - `0x24`: Create tracked authorization context
  - Plus credential addition/removal, environment variable queries, and policy-preflight selectors routed from the host credential service.
- **Response Metadata Sideband:** In `request_kind = 0x04` replies, when response metadata byte `0` is non-zero and byte `1` changes from the last observed counter, the host asynchronously dispatches a physical-button / PMU double-click acknowledgement to the enclave.
- **Versioning:**
  - **Legacy (A7):** Present at fixed endpoint `0x0A`, supporting only `request_kind = 0x01` and 14 inner commands (`0x01`–`0x06`, `0x09`–`0x0B`, `0x0D`, `0x0F`–`0x10`, `0x12`–`0x13`), communicating directly with `sbio`, `sks `, and `sse ` inside the enclave.
  - **Gen 26.6.2 vs Gen 27.x:** Mailbox framing and `request_kind = 1/4` are unchanged. Gen 27.x upgrades the response metadata sideband structure from v1 to v2 (preserving the byte `0`/`1` PMU-ACK trigger), upgrades host context metadata from v2 to v3, and adds inductive restricted-mode policy and latency/resource telemetry.

### 4.6 Endpoint `sbio` — Secure Biometric Engine

- **Direction:** Host-initiated transactions over **Generic Chunked Transfer** (Section 2.1), plus unsolicited enclave-to-host mailbox notifications.
- **OOL Layout:** 2 pages (`32 KiB`, `0x8000`) send and receive (`0x02020202`); max logical transaction `0x4B000` bytes (300 KiB).
- **Unsolicited Enclave-to-Host Mailbox Notifications (`[15:8]` outside `0xFC..0xFF`):**
  - `0x01`: Key-store lock-state synchronization event (enqueued asynchronously to update biometric unlock state).
  - `0x02`: Cached per-user context state update (`[31:16]` = 16-bit state, `[63:32]` = user ID).
  - `0x03`: Background operations / template maintenance wake-up.
  - `0x04`: Biometric subsystem event broadcast (`0xE3FF800C`).
- **Complete Command Table (`0x01`–`0x61`, Gen 26.6.2 vs Gen 27.x):**
  - *Core Protocol & Sensor Control:* `0x01` Get protocol version, `0x02` Reset sensor, `0x03` Enter enroll mode, `0x04` Enter match mode, `0x05` Read single-user catacomb, `0x08` Alignment data, `0x0C` Cancel active operation, `0x0D` Remove template, `0x0E` Enroll continue, `0x0F` Query max identity count, `0x10` Get provisioning state, `0x11` Query template topology, `0x12` Provision sensor, `0x14` Display status changed, `0x18` Thermal level changed.
  - *Calibration & Serialized Templates:* `0x19` Get signed calibration data, `0x1A` Get calibration data info, `0x1B` Get serialized templates, `0x1D` Get sensor calibration status, `0x1E` Templates exist at boot, `0x1F` Prepare serialized templates, `0x20` Set calibration data, `0x21` Request calibration data, `0x22` Get module serial number, `0x24` Cache custom patch, `0x25` Calibrate finger-detect, `0x26` Finger-detect mode.
  - *Lock State, Diagnostics & Config:* `0x27` Get key-store lock state, `0x28` Get daemon info, `0x29` Diagnostics, `0x2B` Request message data, `0x2E` Get protected config, `0x2F` Set protected config, `0x30` Get enabled-for-unlock, `0x31` No catacomb, `0x32` Get templates validity, `0x33` Get timestamp collection, `0x35` Get sensor info, `0x36` Query dev-GID disable flag, `0x37` Unprovision sensor.
  - *Catacomb Storage & Identity Management:* `0x38` Get catacomb ID, `0x39` Drop unlock token, `0x3A` Get catacomb hash, `0x3B` Get sensor serial number, `0x3C` Get catacomb state, `0x3D` Prepare save catacomb, `0x3E` Complete save catacomb, `0x3F` Confirm save catacomb, `0x40` Load catacomb, `0x41` Get free identity count, `0x42` Get identities list, `0x43` Get system protected config, `0x44` Set system protected config, `0x45` Enable background finger-detect, `0x46` Button pressed, `0x48` Remove user data.
  - *Lockout, Anti-Replay & Multi-Sensor (External Keyboard):* `0x49` Force biometric lockout, `0x4A` Save lockout record, `0x4B` Load lockout record, `0x4C` Query anti-replay availability, `0x4D` Handle accessory relay message, `0x4E` Get last match event, `0x4F` Get last hibernation wake, `0x50` Get catacomb group state, `0x51` Get identity records, `0x52` Get biometric device list, `0x53` Query sensor ready, `0x54` Get biometric device info, `0x55` Get biometric device sensor info, `0x56` Get biometric device calibration data, `0x57` System sleep state changed.
  - *Factory & Power Control:* `0x59` Set factory options, `0x5A` Physical presence assertion, `0x5B` Get factory options, `0x5C` Set sensor root key data, `0x5D` Set sensor power state.
  - **Gen 26.6.2 Only (Deprecated / Unassigned in Gen 27.x):** `0x09` Request capture buffer, `0x0A` Request pre-image, `0x0B` Request post-image, `0x2A` Get logging type, `0x2C` Query bio-log enabled.
  - **NEW IN GEN 27.x (M5 / M6):**
    - `0x5E`: Load neural-engine biometric network model (paired with host ANE power assertion)
    - `0x5F`: Get biometric enclave subsystem info
    - `0x60`: Set structured biometric logging configuration
    - `0x61`: Get structured biometric logging data
    - *(Template update & background-op result payloads also advance from v2 to v3.)*
- **Legacy Provenance (A7):** Present at fixed endpoint `0x08` with 58 commands (`0x02`–`0x3B`), using direct single-page OOL transfers rather than Generic Chunked Transfer, bound to `sks ` and hardware EEPROM anti-replay tokens.

### 4.7 Endpoint `stac` — Authenticated Peripherals

- **Direction:** Host-initiated transactions over **Generic Chunked Transfer** (Section 2.1).
- **OOL Layout:** 2 pages (`32 KiB`, `0x8000`) send and receive (`0x02020202`); max logical transaction `0x100000` bytes (1 MiB).
- **Complete Opcode Table (Gen 26.6.2 & Gen 27.x — Wire-Identical):**

| Command | Input Length | Output | Purpose |
| --- | --- | --- | --- |
| `0x02` | 16 B (UUID) | Variable | Query peripheral pairing status / initiate pairing handshake |
| `0x03` | 146 B (`0x92`) | Variable | Complete cryptographic pairing exchange |
| `0x04` | 16 B (UUID) | None | Unpair a single authenticated peripheral |
| `0x05` | 21 B (`0x15`) | None | Deliver signed peripheral manifest to enclave |
| `0x06` | 81 B (`0x51`) | Variable | Authenticate / verify peripheral challenge response |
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
| `0x15` | Variable | None | Finalize / commit peripheral pairing record |
| `0x16` | 16 B | Variable | Extended peripheral state query |

- **Versioning:** Absent on A7. Wire-identical between 26.6.2 and 27.x (27.x only changes internal host gate-locking and termination cleanup).

### 4.8 Endpoint `hdcp` — Display Link Content Protection

- **Direction:** Host-initiated synchronous RPC (2000 ms timeout; serialized one request in flight).
- **OOL Layout:** 1 page (`16 KiB`) send + 1 page (`16 KiB`) receive (`0x01010101`).
- **Mailbox Framing:**
  - **Request:** `[7:0] = ep`, `[15:8] = request_id`, `[31:16] = channel / protocol / role flags`, `[47:32] = u16 send_ool_len` (`<= 16 KiB`), `[63:48] = u16 extra_param`.
  - **Reply:** `[7:0] = ep`, `[15:8] = result_status` (`0` = OK; e.g., `0x08` = no stored master key), `[31:16] = u16 recv_ool_len`, `[63:32] = u32 inline_data`.
- **Complete Opcode Table (38 Operations, `0x00`–`0x27`):**

| Opcode | Operation | Payload Size | Phase |
| --- | --- | --- | --- |
| `0x00` / `0x01` | Open interface session | 0 B (args in word) | Session lifecycle |
| `0x02` | Close interface session | 0 B | Session lifecycle |
| `0x03` / `0x04` | Generate receiver (`Rrx`) / transmitter (`Rtx`) nonce | 8 B out | AKE init |
| `0x05` / `0x06` | Consume receiver (`Rrx`) / transmitter (`Rtx`) nonce | 8 B in | AKE init |
| `0x07` / `0x08` | Read / write receiver certificate (`cert_rx`) | 522 B (`0x20A`) | Certificate exchange |
| `0x09` / `0x0A` / `0x0B` | Load / clear (5B ReceiverID) / consume stored master key (`Km`) | 32 B / 5 B / 32 B | Pairing cache |
| `0x0C` / `0x0D` | Generate / consume RSA-encrypted master key (`Ekpub(Km)`) | 128 B (`0x80`) | Master key exchange |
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
| `0x27` | Enumerate hardware display protection interfaces | Up to 4096 B out | Initialization |

- **Versioning:** Absent on A7. Byte-for-byte identical between 26.6.2 and 27.x.

### 4.9 Endpoint `skdl` — Secure Kernel Extension Deny List

- **Direction:** Host-initiated transactions over **Generic Chunked Transfer** (Section 2.1), plus unsolicited enclave-to-host update notifications.
- **OOL Layout:** 1 page (`16 KiB`, `0x4000`) send and receive (`0x01010101`); max logical transaction `0x100000` bytes (1 MiB).
- **Commands:**
  - `0x01`: Set deny-list protocol version (8-byte request payload).
  - `0x04`: Query offending extension info (8-byte request payload; returns offending extension records).
  - `0x06`: Submit signed kernel extension receipt to enclave (variable-length payload).
  - `0x07`: Initialize deny-list service (16-byte request payload).
  - Additional authorized user-client commands are forwarded transparently through Generic Chunked Transfer.
- **Unsolicited Enclave-to-Host Notifications (`[15:8]`):** Tag `0x01` or `0x02` signals a deny-list update request to the host service.
- **Versioning:** Absent on A7. Identical between 26.6.2 and 27.x.

### 4.10 Endpoint `sse ` — Secure Element & Attestation Service

- **Direction:** Host-initiated synchronous RPC (10s timeout) plus unsolicited enclave-to-host events.
- **OOL Layout:** 1 page (`16 KiB`, `0x4000`) send + 1 page (`16 KiB`) receive (`0x01010101`).
- **Mailbox Framing:**
  - **Request:** `[7:0]=ep`, `[15:8]=tag`, `[31:16]=u16 in_len`, `[47:32]=u16 param`.
    - `tag = 0x01`: Standard command call (OOL begins with `'SSEc'` header).
    - `tag = 0x03`: Communication probe (no OOL payload; verifies enclave readiness).
    - `tag = 0x04`: **Continuation read** (zero input bytes; retrieves next up-to-16 KiB chunk of a multi-chunk response).
  - **Reply / Event:** `[7:0]=ep`, `[15:8]=tag`, `[31:16]=u16 out_len` (`<= 0x4000`), `[63:32]=u32 status`.
    - `tag = 0x02`: Unsolicited asynchronous event from the enclave.
- **Inner OOL Command Framing:** Begins with 4-byte magic `0x53534563` (`'cESS'` little-endian / `'SSEc'` big-endian) + `u16` inner command ID:
  - `0x01`: Query protocol version (returns 4-byte version).
  - `0x0C`: Retrieve signed enclave security scores (returns 3 length-prefixed blobs).
  - `0x0E`: Set blessed user / post-hibernation user sync (28-byte payload: 6B header + 2B pad + 4B UID + 16B user UUID).
  - `0x14`: Query attestation certificate validity-end timestamp (12-byte request -> 8-byte timestamp).
  - `0x19`: Retrieve hardware attestation certificate chain (12-byte request -> up to 16 KiB DER chain).
  - `0x24`: Special administrative/event trigger (sets post-hibernation notification flag on success).
  - Additional authorized user-client commands sharing the `0x53534563` magic prefix are forwarded directly.
- **Versioning:**
  - **Legacy (A7):** Present in the enclave access-control table (`'sse '`), serving early secure-element operations.
  - **Gen 26.6.2 vs Gen 27.x:** Gen 27.x adds explicit multi-chunk long-response support on the host: whenever a `tag=0x01` reply fills the entire `0x4000`-byte receive buffer, the host loops issuing `tag=0x04` continuation requests and appending chunks until a short read (`< 0x4000` bytes) terminates the transfer.

### 4.11 Endpoint `srep` — Secure Hardware Repair (**NEW IN GEN 27.x**)

- **Availability:** **Absent** on A7 and **absent** on Gen 26.6.2 (M4 / A18 Pro). **Introduced in Gen 27.x (M5 and M6)**.
- **Direction:** Host-initiated transactions over **Generic Chunked Transfer** (Section 2.1).
- **OOL Layout:** 2 pages (`32 KiB`, `0x8000`) send and receive; max logical transaction `0x4B000` bytes (300 KiB).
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
- **Versioning:** Present since A7 (`EP 0x01`); unchanged in 26.6.2 and 27.x.

### 5.2 Endpoint `debu` — Enclave Object & Diagnostics Interface

- **Direction:** Host-initiated synchronous RPC (internal / development builds).
- **OOL Layout:** 1 page send + 1 page receive; max 1024-byte (`0x400`) payload after an 8-byte header.
- **Framing:** `[15:8] = opcode` in request; reply carries 8-bit status in `[15:8]` (`0x00` = OK).
- **Opcodes:** `0x00` Copy from object, `0x01` Copy to object, `0x02` Stat object, `0x03` Create object, `0x04` Share object (used to implement process info inspection, RNG raw data dump, and code-coverage export).
- **Versioning:** Unchanged between 26.6.2 and 27.x.

### 5.3 Endpoint `unit` — Enclave Unit-Test & Trace Recording Harness

- **Direction:** Host-initiated synchronous RPC over fixed endpoint `0x0F`, 1-page (`16 KiB`) OOL send and receive, default 240s timeout.
- **Framing:** `[7:0] = 0x0F`, `[15:8] = seq` (`mod 127`), `[23:16] = cmd`, `[63:24] = 40-bit inline payload`. Reply echoes `seq` in `[14:8]`.
- **Opcode Table (Gen 26.6.2 vs Gen 27.x):**

| Opcode | Operation | Gen 26.6.2 | Gen 27.x | Notes |
| --- | --- | --- | --- | --- |
| `0x03` / `0x04` | Select & execute individual test | Yes | Yes | `0x04` selects, `0x03` runs |
| `0x05` / `0x07` | Set test input data | Yes | Yes | Writes to send OOL |
| `0x06` | Get test output data | Yes | Yes | Reads from receive OOL |
| `0x09` | Query available tests | Yes | Yes | Returns test count/list |
| `0x0A` | Run all tests | Yes | Yes | Returns summary |
| `0x0B` | Run test category | Yes | Yes | Category ID in payload |
| `0x0C` | Get test result | Yes | Yes | Fetches structured result |
| `0x0D` | List debug variables | Yes | Yes | Filter in OOL `[0..3]` |
| `0x0E` | Get debug variable | Yes | Yes | Domain + name in OOL |
| `0x0F` | Set debug variable | Yes | Yes | Domain + name + `u64` value in OOL |
| `0x10` | Set tunable check mode | Yes | Yes | Boolean in payload |
| `0x11` | **Get trace record decode info** | **Absent** | **NEW** | Replaces removed EP0 CPU trace ops |
| `0x12` | **Start trace recording** | **Absent** | **NEW** | Replaces EP0 `0x32` |
| `0x13` | **Stop trace recording** | **Absent** | **NEW** | Replaces EP0 `0x32` |
| `0x14` | **Get trace record state** | **Absent** | **NEW** | Replaces EP0 `0x35` |

### 5.4 Endpoint `pair` — Component Cryptographic Pairing

- **Direction:** Host-initiated synchronous RPC with 1-page OOL send/receive buffers (internal/factory provisioning).
- **Mailbox Framing:** `[15:8] = op_code`, `[31:16] = u16 length/param`, `[63:32] = optional 4CC tag`.
- **Opcodes:** `0x00` Query `STCK` pairing info or send generic 4CC pairing message (`[63:32] = 4CC`), `0x02` Query `SAMP` pairing info, `0x03` Get `PSKI`, `0x04` Get signing key, `0x05` Query `LYNX` pairing info.
- **Versioning:** Present as an enclave service since A7; wire-identical in 26.6.2 and 27.x.

### 5.5 Legacy / Retired Endpoints (`arts`, `artr`, `hilo`)

- **`arts` & `artr` (Legacy Anti-Replay Storage & Requests):** Implemented on A7-era hardware backed by dedicated on-board I2C EEPROM anti-replay counters. Completely superseded on modern silicon by `xarm` and `xars` (Gigalocker).
- **`hilo`:** Legacy internal auxiliary endpoint name; no active host driver implementation exists in production 26.6.2 or 27.x system software.

---

## 6. Consolidated Version-Delta Summary (26.6.2 M4/A18 Pro -> 27.x M5/M6)

For a clean-room driver targeting both Generation 26.6.2 (M4-class / A18 Pro) and Generation 27.x (M5 / M6), only **seven concrete wire/interface deltas** exist across the entire enclave surface:

- **New Endpoint `srep`:** Added in 27.x for secure hardware repair over Generic Chunked Transfer (32 KiB OOL, init command `0x00` payload `u32 = 5`).
- **`pnon` Framing Upgrade:** Migrated from `tag = 0x01` (16-bit length, 32 KiB max, 32-bit status in `[63:32]`) to `tag = 0x02` (32-bit length in `[63:32]`, 80 KiB max, 8-bit status in `[23:16]`). Clean-room clients targeting 27.x should use `tag = 0x02` (which modern M-series enclave firmware already supports).
- **`cntl` (`0x00`) & `unit` (`0x0F`) Updates:** Added `0x2A` (Host Sleep Ready) on `cntl`; migrated CPU trace control (`0x32`–`0x35`) off `cntl` and onto `unit` (`0x11`–`0x14`).
- **`xarm` Analytics:** Added enclave-initiated opcode `0x21` on `xarm` (host should acknowledge cleanly or log).
- **`sks ` Expansion:** Added bulk per-file key creation (`0x5F`) and five new PKI/smartcard operations (`0x5A`–`0x5E`); upgraded `0x33`–`0x38` to v1 schemas; retired `0x4E` (sibling VEK).
- **`sbio` Expansion:** Added ANE biometric model loading (`0x5E`), enclave info (`0x5F`), and structured logging (`0x60`–`0x61`); deprecated five legacy capture/logging commands (`0x09`–`0x0B`, `0x2A`, `0x2C`); bumped template-update/background-op result structs to v3.
- **`sse ` Continuation Reads & `scrd` Sideband v2:** `sse ` now explicitly loops `tag = 0x04` continuation reads when a reply saturates the 16 KiB OOL buffer; `scrd` advances its response metadata sideband from v1 to v2 without changing the PMU double-click acknowledgement trigger.
- **M5 vs M6 Parity:** Zero protocol, endpoint, or capability differences were observed between M5 and M6 under Generation 27.x.
