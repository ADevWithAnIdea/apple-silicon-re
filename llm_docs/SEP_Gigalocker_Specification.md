# Secure Enclave Persistent Storage (`xarm`/`xars`), Biometric Scoping (`sbio`), and Boot Handoff Specification

> **Clean-Room Interface Specification — Safe for Untainted Implementation.**
> This document specifies wire formats, endpoint semantics, on-disk storage layouts, persistence invariants, failure handling, and platform-generation differences only. It contains no vendor source code, no vendor symbol names, and no implementation details.

| Property | Value |
|---|---|
| **Subsystem** | Secure Enclave anti-replay storage (`xarm`, `xars`), biometric engine (`sbio`), and boot shared-memory handoff (`EP 0xFE`) |
| **Target Baselines** | System Software 13.5 (Build `22G74`, M1 and M2 families); System Software 14.8.3 (Build `23J220`, M3 base / Pro / Max); System Software 26.6.2 (M4-class and A18 Pro); System Software 27.x (M5 and M6, covering 27.0.1, 27.2, and 27.3) |
| **Legacy Architectural Reference** | First-generation (A7-class) enclave anti-replay and biometric architecture |
| **Scope** | Authoritative protocol specification covering wire framing, on-disk `.gl` container format, crash-recovery guarantees, dual-boot biometric scoping, and boot handoff across M1 through M6 |

---

## 1. Unified Anti-Replay Endpoints (`xarm` and `xars`): Opcodes, Framing, and Error Replies

### 1.1 Dual-Endpoint Split, Cross-SoC Parity, and Architectural Continuity

Persistent anti-replay storage is split across two mailbox endpoints that share a single command-number space (`0x00` through `0x21`), mirroring the original two-endpoint design from first-generation enclave firmware (where one endpoint carried enclave-initiated save pushes and a second endpoint carried host-initiated requests):

- **`xarm` (enclave-initiated / enclave-master channel)**: The enclave sends storage, identity, disable-notification, and analytics requests to the host. The host must provision 32 KiB (`0x8000` bytes) inbound and outbound out-of-line DMA buffers and serve every enclave request synchronously.
- **`xars` (host-initiated / host-master channel)**: The host sends administrative, nonce, boot-policy epoch, slot-management, shutdown, and obliteration requests to the enclave. Provisioning `xars` is separate from `xarm`; normal boot and biometric operation do not require host-initiated `xars` transactions.

**Cross-SoC Protocol Parity:** Within each OS generation, the entire `xarm`, `xars`, `.gl` storage, and `EP 0xFE` boot shared-memory protocol is **identical across all SoC variants**:
- Under **System Software 13.5 (`22G74`)**, M1 base, M1 Pro/Max/Ultra, M2 base, and M2 Pro/Max/Ultra share identical wire framing, opcode sets, timeouts, `.gl` container layout, and `GALF` flag encoding.
- Under **System Software 14.8.3 (`23J220`)**, M3 base, M3 Pro, and M3 Max share identical wire framing, opcode sets, timeouts, `.gl` container layout, and `GALF` flag encoding.
- Under **System Software 26.6.2** (M4-class / A18 Pro) and **System Software 27.x** (M5 / M6), all SoC variants within each generation likewise expose identical wire protocols.

Platform device-tree differences across M1/M2 (13.5) and M3 (14.8.3) are confined to hardware integration properties (mailbox wrapper compatible `` `iop-sep,ascwrap-v4` `` on M1/M2 vs. `` `iop-sep,ascwrap-v6` `` on M3; enclave I/O MMU compatible `` `dart,t8020` `` on M1, `` `dart,t6000` `` on M1 Pro/Max, and `` `dart,t8110` `` on M2/M3 with `vm-base = 0x4000` on M2 base vs. `1 TiB + 16 KiB` on M2 Pro and M3/Pro/Max, all using 16 KiB pages; HMAC-invalidation `config = 0` on M1/M1 Pro vs. `config = 1` on M2/M3; and `rom-panic-bytes = 392` on M1/M2/M3/M3 Pro vs. `424` on M3 Max). All M1, M2, and M3 configurations expose `/chosen/apfs-preboot-uuid`, `/chosen/protected-data-access = 1`, `/chosen/sepfw-load-at-boot = 1`, `/chosen/ephemeral-storage = 0`, and `/chosen/enable-sep-rm = 0`, and none instantiate an isolated co-environment mailbox proxy node.

In the first-generation enclave protocol, the enclave-initiated channel carried only a single save command (`0x14`, acknowledged with bit `0` set as `0x15`) while the host-initiated channel carried seven commands (ingest token, format fresh token, ingest manifest, generate nonce, invalidate nonce, non-volatile hardware self-test, and restore-mode query), using bit `0` of byte `2` as a reply bit and byte `3` as a 3-value status (`0x00` success, `0x01` error, `0x02` unsupported command). Across System Software 13.5, 14.8.3, 26.6.2, and 27.x, both endpoints use the unified 8-byte wire frame below.

### 1.2 Wire Frame Layout (`xarm` and `xars`)

Every mailbox message carries a 64-bit primary word (`msg0`, little-endian byte order) and a zero auxiliary word (`msg1 = 0`). This 8-byte frame layout is unchanged across System Software 13.5, 14.8.3, 26.6.2, and 27.x:

| Byte Offset | Bit Range | Request Field | Reply Field | Notes |
|---|---|---|---|---|
| `0` | `[7:0]` | `endpoint` | `endpoint` | Dynamically discovered endpoint ID for `xarm` or `xars` |
| `1` | `[15:8]` | `tag` | `tag` | Transaction tag; host replies echo the request `tag` verbatim |
| `2` | `[23:16]` | `opcode` | `status` | Request opcode (`0x00`–`0x21`); reply carries a POSIX `errno` byte (`0x00` = success) |
| `3..4` | `[39:24]` | `length` | `length` | Little-endian 16-bit byte count of out-of-line payload |
| `5` | `[47:40]` | `bank` / `flags` | `bank` / `flags` | For storage ops (`0x00`, `0x01`, `0x05`, `0x06`, `0x07`), bit `0` selects bank (`0` = Bank 0, `1` = Bank 1); for `0x0e` reply, holds protected-data-access flag (`0` or `1`); for `0x0f` (26.6.2+), bit `0` requests slot output |
| `6..7` | `[63:48]` | `crc16` / `slot`+`flag` | `0x0000` (or op-specific) | For `0x01` and `0x06` writes (all generations 13.5 through 27.x), little-endian **CRC-16/CCITT-FALSE** over the outbound payload (not a request ID); for slot-management ops (`0x15` in 14.8.3+; `0x12`, `0x18`–`0x1c` in 26.6.2+), byte `6` is slot index and byte `7` is a boolean flag |

**Write-payload CRC-16 definition (`0x01` and `0x06`) — active identically from System Software 13.5 through 27.x:**
- Algorithm: **CRC-16/CCITT-FALSE** — polynomial `0x1021`, initial value `0xffff`, no input reflection, no output reflection, final XOR `0x0000`.
- Coverage: All `length` bytes of the enclave-to-host out-of-line buffer (for `0x06`, this includes both the leading 16-byte UUID and the record payload).
- Validation requirement: The host must compute the CRC-16 over the outbound buffer and compare it against bytes `6..7` **before** modifying the persistent store. If the checksum mismatches, the host must reject the write without modifying disk storage.

### 1.3 Complete `xarm` Opcode Table (Enclave to Host)

| Opcode | Direction | Name | 13.5 (M1/M2) | 14.8.3 (M3) | 26.6.2 (M4/A18 Pro) | 27.x (M5/M6) | Outbound Payload (Enclave -> Host) | Inbound Payload (Host -> Enclave) | Reply Format & Semantics |
|---|---|---|---|---|---|---|---|---|---|
| `0x00` | Enclave -> Host | Read singleton root | Yes | Yes | Yes | Yes | None (`length = 0`) | `17` zero bytes + opaque payload (max payload `0x7fef`, max total `0x8000`) | Maps `bank & 1` to record kind `1` (Bank 0) or `2` (Bank 1) with all-zero UUID. On hit: `status = 0x00`, `length = 17 + payload_len`. On miss (record absent): `status = 0x00`, `length = 17` (`0x11`) with 17 zero bytes in inbound buffer. |
| `0x01` | Enclave -> Host | Write singleton root | Yes | Yes | Yes | Yes | Opaque payload (`1 <= length <= 0x7fef`; `(length >> 4) < 0x7ff`) | None | Verify CRC-16 in bytes `6..7` over `length` bytes. Persist to kind `1` (`bank=0`) or `2` (`bank=1`) with all-zero UUID. Reply `status = 0x00`, `length = 0` only after durable flush. |
| `0x05` | Enclave -> Host | Read UUID record | Yes | Yes | Yes | Yes | 16-byte binary UUID (`length == 16`) | Raw opaque payload, **no** 17-byte prefix (max `0x7ff0`) | Maps `bank & 1` to record kind `3` (Bank 0) or `4` (Bank 1). On hit: `status = 0x00`, `length = payload_len`. On miss: `status = 0x00`, `length = 0`. |
| `0x06` | Enclave -> Host | Write UUID record | Yes | Yes | Yes | Yes | 16-byte UUID + opaque payload (`16 <= length <= 0x8000`; payload `<= 0x7ff0`) | None | Verify CRC-16 in bytes `6..7` over all `length` bytes. Persist `payload` (bytes `16..length`) under kind `3` (`bank=0`) or `4` (`bank=1`) and the 16-byte UUID. Reply `status = 0x00`, `length = 0` only after durable flush. |
| `0x07` | Enclave -> Host | Delete UUID record | Yes | Yes | Yes | Yes | 16-byte UUID (`16 <= length <= 0x8000`) | None | Maps `bank & 1` to kind `3` or `4`. If found, erase slot durably; if absent, succeed without error. Reply `status = 0x00`, `length = 0`. |
| `0x0e` | Enclave -> Host | Storage readiness query | Yes | Yes | Yes | Yes | None | None | Host sets `status = 0x00`, `length = 0`, byte `5` = `protected_data_access` (`1` when persistent storage is enabled, `0` otherwise). **Deferral rule**: when persistent storage is enabled and the host has not yet opened and repaired the store, the host must hold the `0x0e` reply until store initialization and crash-repair finish, then send the reply. |
| `0x13` | Enclave -> Host | Get OS identity UUID | Yes | Yes | Yes | Yes | None | 16-byte binary OS UUID | Reads `/chosen/apfs-preboot-uuid`. If present and non-zero: write 16 bytes to inbound buffer, reply `status = 0x00`, and **echo request `length` (`0`)** in bytes `3..4` (do not overwrite `length` with `16`). If absent or all-zero: reply `status = 0x02` (`ENOENT`), `length = 0`. |
| `0x1d` | Enclave -> Host | Register disable client | **Absent** | **Absent** | Yes | Yes | None (`bytes 3..6` carry 4-byte ASCII client tag) | None | **Added in 26.6.2.** **One-way notification; send NO reply.** Records an enclave subsystem participating in storage-disable synchronization (up to 16 entries). Rejected with `0x16` (`EINVAL`) on 13.5 and 14.8.3. |
| `0x1e` | Enclave -> Host | Disable sequence begin | **Absent** | **Absent** | Yes | Yes | None | None | **Added in 26.6.2.** **One-way notification; send NO reply.** Signals start of an enclave storage-disable sequence and clears pending client acknowledgements. Rejected with `0x16` on 13.5 and 14.8.3. |
| `0x1f` | Enclave -> Host | Disable client acknowledged | **Absent** | **Absent** | Yes | Yes | None (`bytes 3..6` carry 4-byte ASCII client tag) | None | **Added in 26.6.2.** **One-way notification; send NO reply.** Marks the named enclave subsystem as having acknowledged storage disable. Rejected with `0x16` on 13.5 and 14.8.3. |
| `0x21` | Enclave -> Host | Secure storage analytics | **Absent** | **Absent** | **Absent** | Yes | `version` (`u8` at byte `0`) + version-specific body; for `version == 1`, `length == 5` with little-endian `u32` wear counter at bytes `1..4` | None | **Added in 27.x (27.0.1 / 27.2 / 27.3).** Read-only telemetry; no persistent store changes. Reply `status = 0x00`, `length = 0` (even if `version` is unrecognized, after ignoring payload). |

System Software 13.5 (M1/M2) and System Software 14.8.3 (M3) have **100% identical `xarm` opcode support** (`0x00`, `0x01`, `0x05`, `0x06`, `0x07`, `0x0e`, `0x13`). No other enclave-to-host opcodes exist in the `0x00`–`0x21` space across System Software 13.5, 14.8.3, 26.6.2, or 27.x.

### 1.4 Complete `xars` Opcode Table (Host to Enclave)

All remaining opcodes in `0x00`–`0x21` are host-initiated RPCs sent over `xars`. Each waits for a reply on `xars` matching its `tag` (default timeout 80 s / `` `0x13880` `` ms across 13.5, 14.8.3, 26.6.2, and 27.x; early-boot queries `0x17` and `0x18` allow unbounded wait in 27.x). A non-zero reply byte `2` indicates enclave rejection.

| Opcode | Name | 13.5 (M1/M2) | 14.8.3 (M3) | 26.6.2 (M4/A18 Pro) | 27.x (M5/M6) | Request Fields & Inbound Payload (Host -> Enclave) | Outbound Payload (Enclave -> Host) | Purpose |
|---|---|---|---|---|---|---|---|---|
| `0x02` | Erase session seeds for UUID | Yes | Yes | Yes | Yes | `length = 16`, byte `5` = bank; 16-byte UUID | None | Erases anti-replay session seeds for one UUID |
| `0x03` | Erase all seeds | Yes | Yes | Yes | Yes | Byte `5` = bank; no payload | None | Erases all anti-replay seeds in the selected bank |
| `0x04` | Fetch known sessions | Yes | Yes | Yes | Yes | Byte `5` = bank; no payload | Session list blob | Enumerates known session identifiers in the selected bank |
| `0x08` | Setup OS UUID | Yes | Yes | Yes | Yes | `length = 16`; 16-byte binary UUID | None | Explicitly supplies the OS identity UUID to the enclave |
| `0x09` | Auxiliary SE authenticate | Yes | Yes | Yes | Yes | `length <= 0x8000`; authentication blob | None | Authenticates an auxiliary secure element |
| `0x0a` | Auxiliary SE get CPSN | Yes | Yes | Yes | Yes | No payload | Serial number bytes | Retrieves auxiliary secure element serial number |
| `0x0b` | Auxiliary SE get public key | Yes | Yes | Yes | Yes | No payload | Public key bytes | Retrieves auxiliary secure element public key |
| `0x0c` | Flush cached storage | Yes | Yes | Yes | Yes | `length = 1`; 1-byte boolean flag | None | Flushes cached anti-replay state to persistent storage |
| `0x0d` | Shutdown / volume unmount | Yes | Yes | Yes | Yes | No payload | None | Notifies enclave before persistent storage volume unmount / shutdown |
| `0x0f` | Generate nonce (`snon`) | Base | Base | +Slot flag | +Slot flag | 13.5/14.8.3: no flags (`byte 5 = 0`); 26.6.2+: `byte 5 = 0` (standard) or `1` (with slot output) | Nonce (`>= 20` bytes) + optional slot byte (26.6.2+) | Generates a boot/restore nonce (with optional slot assignment starting in 26.6.2) |
| `0x10` | Read nonce | Yes | Yes | Yes | Yes | No payload | Nonce (`>= 20` bytes) | Reads the currently active nonce |
| `0x11` | Invalidate nonce | Yes | Yes | Yes | Yes | No payload | None | Invalidates the currently active nonce |
| `0x12` | Commit manifest hash | Zero-len | Hash OOL | +Slot/Flag | +Slot/Flag | **13.5**: `length = 0`, no OOL payload; **14.8.3**: optional manifest hash (`<= 48` / `0x30` bytes), bytes `6..7 = 0`; **26.6.2+**: byte `6` = slot, byte `7` = has-hash flag, optional manifest hash (`<= 48` bytes) | None | Commits an AP boot manifest digest (or commit signal on 13.5) to the enclave / boot slot |
| `0x14` | Disable for obliteration | Yes | Yes | Yes | Yes | No payload | None | Disables anti-replay storage for factory erase / obliteration |
| `0x15` | Generate boot nonce (`bncn`) | **Absent** | **NEW** | Yes | Yes | Byte `6` = slot | 8-byte boot nonce | **Added in 14.8.3.** Generates an 8-byte boot nonce bound to a boot slot |
| `0x16` | Commit security epochs | **Absent** | **NEW** | Yes | Yes | `length = count * 2`; array of 16-bit epoch entries | None | **Added in 14.8.3.** Advances monotonic security-epoch registers |
| `0x17` | Get full security epochs | **Absent** | **NEW** | Yes | +Wait | No payload | `count * 4` bytes of epoch-slot records | **Added in 14.8.3.** Queries current monotonic security-epoch slots (unbounded early-boot wait in 27.x) |
| `0x18` | Get AP boot-slot info | **Absent** | **Absent** | **NEW** | +Wait | Byte `6` = slot | 56-byte (`0x38`) slot descriptor | **Added in 26.6.2.** Reads boot-policy metadata and digest for a boot slot (unbounded early-boot wait in 27.x) |
| `0x19` | Delete AP boot slot | **Absent** | **Absent** | **NEW** | Yes | Byte `6` = slot | None | **Added in 26.6.2.** Deletes a boot-policy slot |
| `0x1a` | Promote AP boot slot | **Absent** | **Absent** | **NEW** | Yes | Byte `6` = slot | None | **Added in 26.6.2.** Promotes a provisional boot-policy slot to active |
| `0x1b` | Set provisional AP slot | **Absent** | **Absent** | **NEW** | Yes | Byte `6` = slot, byte `7` = boolean flag | None | **Added in 26.6.2.** Marks or clears a boot slot's provisional state |
| `0x1c` | Get provisional AP slot | **Absent** | **Absent** | **NEW** | Yes | Byte `6` = slot | Boolean provisional state | **Added in 26.6.2.** Queries whether a boot slot is provisional |
| `0x20` | Auxiliary SE get app hash | **Absent** | **Absent** | **NEW** | Yes | No payload | Application digest bytes | **Added in 26.6.2.** Retrieves auxiliary secure element application digest |

*(Note: On 13.5 and 14.8.3, host AP boot-nonce storage uses NVRAM without multi-slot AP boot-slot management; full AP boot-slot management via `xars` `0x18`–`0x1c` was introduced in 26.6.2.)*

### 1.5 Exact Error / NACK Reply Format for Safe Abort

When a host storage operation fails (NVMe I/O error, full store, read-only store, guard refusal, CRC-16 mismatch, invalid length) or an unknown `xarm` opcode arrives (identical across 13.5, 14.8.3, 26.6.2, and 27.x):

- **Echo `endpoint` (byte `0`) and `tag` (byte `1`)** from the request.
- **Set `status` (byte `2`) to a non-zero POSIX `errno` byte**:
  - `0x05` (`EIO`): block I/O failure, write/flush failure, memory allocation failure, or no free slot available.
  - `0x16` (`EINVAL`): unknown/unsupported opcode, malformed length, CRC-16 mismatch, or policy-refused write.
  - `0x02` (`ENOENT`): OS identity UUID unavailable (specifically for `0x13`).
- **Set `length` (bytes `3..4`) to `0x0000`** and bytes `5..7` to `0x00` (or preserve byte `5` bank).
- **Never send any reply** to silent notification opcodes `0x1d`, `0x1e`, or `0x1f` (on 26.6.2+).

Returning a non-zero `status` byte causes the enclave to abort the pending transaction cleanly **without** committing the proposed counter in the secure storage component.

---

## 2. On-Disk `.gl` Container Format and Crash-Recovery Contract

### 2.1 On-Disk `.gl` Slot Layout (Byte-Identical Across 13.5, 14.8.3, 26.6.2, and 27.x)

The persistent `.gl` Gigalocker container is a contiguous, 4 KiB-aligned extent accessed directly over the underlying block device (resolved on host systems via raw-extent block device access, ioctl `` `0x40044a37` ``). The container is partitioned into an array of fixed **`0x9000`-byte (36 KiB = 9 x 4 KiB blocks)** slots. Every slot begins with a **packed 34-byte (`0x22`) little-endian header** immediately followed by up to 32 KiB (`0x8000` bytes) of opaque enclave payload and zero-filled padding:

| Byte Offset | Size | Type (LE) | Field | Encoding & Validation Rules |
|---|---|---|---|---|
| `0x00` | `1` B | `u8` | `reserved` | Format/version byte; always `0x00` |
| `0x01` | `1` B | `u8` | `kind` | Record type: `0` = empty/free slot; `1` = Bank 0 (`USER`) singleton; `2` = Bank 1 (`SEP`) singleton; `3` = Bank 0 (`USER`) UUID record; `4` = Bank 1 (`SEP`) UUID record. Values `> 4` are invalid. |
| `0x02..0x11` | `16` B | `u8[16]` | `uuid` | 16-byte binary record UUID for `kind` `3` and `4`. Must be 16 zero bytes for `kind` `0`, `1`, and `2`. |
| `0x12..0x15` | `4` B | `u32` (unaligned) | `payload_size` | Byte length of valid payload (`1 <= payload_size <= 0x8000`; `0` on empty slots). Values `0` or `> 0x8000` on a non-empty slot are invalid. |
| `0x16..0x19` | `4` B | `u32` (unaligned) | `payload_crc32` | Standard **CRC-32/ISO-HDLC** (polynomial `0xedb88320`, init `0`) computed over `payload[0 .. payload_size - 1]`. |
| `0x1A..0x21` | `8` B | `u64` (unaligned) | `generation` | Strictly monotonic 64-bit write generation (`max_generation + 1` on every write). Used to break ties when duplicate slots exist after power loss. |
| `0x22..0x8FFF` | `36,830` B | `u8[]` | `payload` + pad | `payload_size` bytes of opaque enclave data (`<= 0x8000` bytes; for `kind` `1`/`2` max `0x7fef`, for `kind` `3`/`4` max `0x7ff0`), followed by zero-filled trailing bytes through offset `0x8FFF`. |

This 34-byte header layout, `0x9000`-byte slot stride, `kind` `0`–`4` taxonomy, CRC-32/ISO-HDLC checksum, and copy-on-write repair algorithm are **100% identical across System Software 13.5 (M1/M2), 14.8.3 (M3), 26.6.2 (M4/A18 Pro), and 27.x (M5/M6)** — ensuring seamless container interoperability across OS upgrades and dual-boot environments.

### 2.2 Enclave-Side Two-Phase Counter Protocol (Established in First-Generation Firmware)

The secure storage component maintains **two persistent monotonic counter values** for an active anti-replay chain: a **committed counter** (`N`) and a **proposed counter** (`P`). At rest, `P == N`.

Each enclave persistence write executes a strict two-phase protocol:

- **Phase 1 — Propose (before host I/O):** The enclave instructs the non-volatile storage hardware to advance the proposed counter to `P = N + 1` while leaving the committed counter at `N`. The enclave then seals the new storage blob stamped with counter `N + 1` and transmits the write request (`xarm` `0x01` or `0x06`) to the host.
- **Phase 2 — Host Durability:** The host validates the CRC-16, writes the new blob durably to non-volatile storage, and sends the `xarm` reply with `status = 0x00`.
- **Phase 3 — Commit (only after host ACK):** Only after receiving the matching success ACK from the host does the enclave instruct the non-volatile storage hardware to advance the committed counter to `N + 1` (restoring `P == N + 1`).

**Boot validation rule:** On boot, the enclave accepts a persisted blob if and only if its embedded counter equals **either the committed counter (`N`) OR the proposed counter (`N + 1`)**. The valid recovery window is therefore strictly the two-value set **`{N, N + 1}`** (the half-open interval between committed and proposed), **not** a symmetric `±1` window around `N`.

- **Power loss before host disk write completes:** Non-volatile hardware holds `(committed = N, proposed = N + 1)` and disk holds `N`. On reboot, `N` matches `committed` -> recovery succeeds.
- **Power loss after host disk write completes, before `TX xarm status = 0x00` reaches enclave (or before Phase 3 completes):** Non-volatile hardware holds `(committed = N, proposed = N + 1)` and disk holds `N + 1`. On reboot, `N + 1` matches `proposed` -> recovery succeeds.
- **Power loss after Phase 3 completes:** Non-volatile hardware holds `(committed = N + 1, proposed = N + 1)` and disk holds `N + 1`. On reboot, `N + 1` matches `committed` -> recovery succeeds.
- **Fatal desynchronization condition (must be prevented):** If the host sends `status = 0x00` **before** the new slot is durably committed to NVMe media, the enclave executes Phase 3 (`committed = N + 1`, `proposed = N + 1`). A subsequent power loss that drops the uncommitted host disk write leaves `N` on disk against hardware `(N + 1, N + 1)`, causing permanent boot-time counter validation failure.

**Why consecutive writes appear during biometric operations:** Operations that update two distinct state items (for example, incrementing a biometric anti-replay subcounter and persisting a template/catacomb commit or lockout state) execute two sequential, independent two-phase transactions. The second write does not begin until the first write's ACK has been received and committed, so at any instant at most one `{k, k + 1}` window is open.

### 2.3 Host-Side Slot Copy-on-Write and Boot Repair Contract

To guarantee that disk state after any power loss always presents either an intact version `N` or an intact version `N + 1` (never a torn blend of both), the host `.gl` store enforces four invariants (identical across 13.5, 14.8.3, 26.6.2, and 27.x):

- **Reserved spare slot invariant:** When allocating a destination slot for a **new** `(kind, uuid)` key (no existing slot to replace), the allocator skips the first free slot (`skip = 1`) and requires at least **two** free slots to exist. When updating an existing key, `skip = 0`. This guarantees at least one spare slot always remains available for copy-on-write updates of existing records, preventing out-of-space failure during critical root updates.
- **Copy-on-write ordering:** For an update of an existing `(kind, uuid)`, the host writes the complete `0x9000`-byte new slot (carrying `generation = max_generation + 1` and `CRC-32/ISO-HDLC` over the payload) to a free slot and flushes it durably to NVMe **before** erasing the old slot.
- **Old-slot erasure:** After the new slot is durable, the host zeroes the first 4 KiB (`0x1000`) block of the old slot and flushes durably, and only then transmits the `xarm` `status = 0x00` ACK.
- **Pre-handshake boot repair:** On every boot, **before** replying to the deferred `xarm` `0x0e` readiness query, the host scans every `0x9000`-byte slot in the `.gl` extent:
  - Any slot with an invalid `kind` (outside `1`–`4`), a non-zero UUID on a `kind = 0` empty slot, an out-of-range payload length (`0` or `> 0x8000`), or a payload `CRC-32/ISO-HDLC` mismatch is wiped (eliminating torn new-slot writes so the intact previous slot `N` survives).
  - If two valid slots carry the same `(kind, uuid)` (power loss between flushing the new slot and erasing the old slot), the host keeps the slot with the **higher `generation`** (on equal generation, the later physical slot index) and wipes the older duplicate, yielding intact `N + 1`.

---

## 3. Bank 0 vs. Bank 1 Architecture and Blast Radius

### 3.1 Evolution from Subcounters to Dual Banks

In the first-generation enclave architecture, a single signed anti-replay container held four 64-bit subcounters protected by per-process access control:

| Subcounter ID | Owning Enclave Service | Purpose |
|---|---|---|
| `0` | `sbio` | Biometric template/catacomb anti-replay counter |
| `1` | `sse` | Secure element anti-replay counter |
| `2` | `sks` | Default key-store counter (user keybags, passcode lockout, credentials) |
| `3` | `sks` | Stash key-store counter (system/stashed key material) |

Because all four subcounters lived inside one container, any counter mismatch prevented the entire anti-replay subsystem from initializing.

### 3.2 Modern Dual-Bank Split (`USER` vs. `SEP`)

Modern `.gl` storage (identical across 13.5, 14.8.3, 26.6.2, and 27.x) separates anti-replay state into two distinct banks, each containing one singleton root (`uuid = 0`) and zero or more per-UUID session/locker records:

| Bank | Host Designation | Singleton Kind (`uuid = 0`) | UUID Record Kind | Domain & Contents |
|---|---|---|---|---|
| **Bank 0** (`bank = 0`) | **`USER`** | `kind = 1` | `kind = 3` | User-domain and OS-session anti-replay state: biometric catacomb/template and lockout anti-replay (`sbio`), boot/recovery nonces (`pnon`), and user-scoped key-store state (`sks`). |
| **Bank 1** (`bank = 1`) | **`SEP`** | `kind = 2` | `kind = 4` | Enclave-internal, device-wide, and system/volume policy state: system and volume identity keybag anti-replay (`sks`), boot-policy epochs, and enclave-internal persistent secrets. |

### 3.3 Blast Radius Analysis

- **Corruption or desynchronization of Bank 0 (`kind = 1`) alone:** At boot, the enclave fetches **both** Bank 1 (`kind = 2`) and Bank 0 (`kind = 1`) singletons before exposing post-boot endpoints (`sbio`, `sks`, `scrd`, `skdl`, `sse`). Both roots are mandatory for healthy initialization. Desyncing Bank 0 against the secure storage hardware causes boot-time verification of the `USER` bank to fail, locking out biometric authentication, user-domain keybag unlock, and nonce services across **every** OS installation sharing the machine — even if Bank 1 remains intact.
- **Corruption or deletion of a single UUID record (`kind = 3` or `kind = 4`):** Impact is scoped to the specific OS volume or keybag session bound to that UUID. On dual-boot machines, a Linux driver must therefore allow updates to the shared root records (`kind = 1`, `kind = 2`) only when writes are properly flushed, while refusing to overwrite or delete pre-existing `kind = 3` / `kind = 4` session records created by another OS installation (unless explicitly authorized for a boot-policy transition on Linux's own keybag).
- **Serving a blank or synthetic `.gl` store:** Never present an empty or fabricated `.gl` image when valid `kind = 1` and `kind = 2` singletons already exist on the device. Require both roots to validate before enabling `xarm` writes.

---

## 4. Per-OS Identity Scoping of `sbio`, Dual-Boot Behavior, and Service Dependencies

### 4.1 OS Identity Source and Anti-Replay Lanes

When the enclave issues `xarm` `0x13` (Get OS identity UUID), the host reads the device-tree property **`/chosen/apfs-preboot-uuid`** (parsed from its canonical UUID string into 16 binary bytes; on standard dual-boot configurations this corresponds to the booted OS's LocalPolicy volume UUID). If the property is absent or all-zero, the host returns `status = 0x02` (`ENOENT`). This mechanism is identical across System Software 13.5 (M1/M2), 14.8.3 (M3), 26.6.2 (M4/A18 Pro), and 27.x (M5/M6).

This 16-byte OS identity selects an enclave anti-replay lane. It must remain stable across reboots for a given OS installation; changing it strands existing biometric enrollments and keybags bound to that OS.

### 4.2 Template and Lockout Isolation Across Dual-Boot OS Installations

- **Templates do not live inside `.gl`:** Biometric templates are sealed by `sbio` into encrypted, host-persisted **catacomb** blobs (master, owner, and user files stored on each OS's own filesystem), not inside the shared `.gl` file.
- **Cryptographic binding:** Each OS's catacomb is cryptographically bound to:
  - the OS's own `sks` user keybag UUID (a keybag UUID change invalidates loaded templates),
  - the user context identifier (e.g., per-user UID/DSID; multi-user isolation is enforced inside `sbio`), and
  - the monotonic biometric anti-replay counter tracked through Bank 0 (`USER`, `kind = 1`).
- **Dual-boot behavior:** Because each OS stores its own catacomb files and owns its own `sks` identity keybag, **fingerprint templates are isolated per OS installation** (and per user within an OS) — enrolling a finger on Linux does not expose or overwrite another OS installation's enrolled fingers. Per-user lockout state (the 5-attempt consecutive-failure lockout counter and before-first-unlock state) is likewise tracked per user context and persisted in an OS-side lockout record reloaded across reboots. However, **Bank 0 (`kind = 1`) in `.gl` is machine-wide**: every `sbio` commit under either OS advances the same shared Bank 0 root against the single secure storage chip, so both OSes must share the real `.gl` extent faithfully.

### 4.3 Mandatory Dependencies on `sks`, `scrd`, and `xars`

First-generation enclave firmware and all modern Apple Silicon generations (**System Software 13.5, 14.8.3, 26.6.2, and 27.x**) enforce **hard dependencies on `sks` and `scrd`**, and **no dependency on `xars`**:

| Enclave Endpoint | Required for `sbio` Enroll? | Required for `sbio` Match / Unlock? | Architectural Reason |
|---|---|---|---|
| **`sks` (Key Store)** | **Yes (mandatory)** | **Yes (mandatory)** | `sbio` registers with `sks` at startup, binds catacombs to the user's designated identity keybag UUID, tracks `sks` lock states (`BEFORE_FIRST_UNLOCK`, `DEVICE_LOCKED`, `POLICY_THRESHOLD`, `BIO_LOCKOUT`), and reports enrolled template counts to `sks`. Creating or designating a user identity keybag in `sks` also writes a Bank 1 (`kind = 4`) session record. Unlocking with a password via `sks` clears `BEFORE_FIRST_UNLOCK` after boot and re-arms the 5-attempt biometric lockout. |
| **`scrd` (Credential Service)** | **Yes (mandatory)** | **Yes (mandatory)** | **Enrollment** requires a tracked, externalized `scrd` credential context for the target user UID whose passcode/secret has been verified via `sks` and whose `TouchIdEnrollment` policy evaluation succeeded; that 32-byte context handle is passed to `sbio`. **Matching** requires both a cold-match `scrd` credential (established by password verification) and a per-verify tracked `scrd` unlock evaluation context (`device-owner-biometry` preflight); upon match, `sbio` grants the biometric-matched credential into that `scrd` context. |
| **`xars` (Host-Initiated xART)** | **No** | **No** | `xars` serves administrative host-to-enclave commands (boot nonces, epochs, AP slot management, shutdown flush, obliteration) and is not invoked during normal biometric enrollment, matching, adaptive template updates, or lockout re-arm. |

---

## 5. Semantics of `RX xarm type=0x21` (Secure Storage Analytics)

### 5.1 Generation Applicability

- **First-generation (A7-class) firmware:** Does not exist. The only hardware-health analogue in first-generation firmware was a host-initiated diagnostic request (`0x3c`) that ran an on-demand EEPROM page self-test; the enclave never pushed unsolicited wear metrics.
- **System Software 13.5 (M1/M2), 14.8.3 (M3), and 26.6.2 (M4/A18 Pro):** **Absent.** Opcode `0x21` is not defined; receiving it triggers the unknown-opcode path (`status = 0x16`, `length = 0`).
- **System Software 27.x (M5 and M6; identical in 27.0.1, 27.2, and 27.3):** **Active.** Sent once per boot (~20–35 s after boot) by the enclave over `xarm`.

### 5.2 Wire Format and Required Host Handling

- **Outbound payload (enclave -> host, OOL OUT):**
  - Byte `0`: `version` (`u8`). Currently defined version is `0x01`.
  - Bytes `1..4` (when `version == 0x01`, total `length == 5`): little-endian `u32` monotonic wear / write-count metric (`pwn`) reported by the secure storage component (explaining its gradual monotonic growth across boots).
- **Side effects:** **None.** Read-only telemetry intended for host diagnostic analytics; it never modifies `.gl` or advances secure storage counters.
- **Required host reply:** Validate `length > 0` (and for `version == 0x01`, `length == 5`). If `version != 0x01`, ignore the payload gracefully. In both cases, reply with **`status = 0x00`, `length = 0`** (echoing `tag` and `endpoint`). ACKing `0x21` with `status = 0x00` is always safe and is required on 27.x-class enclave firmware.

---

## 6. Boot Shared-Memory Handoff (`EP 0xFE`): Framing (`0x1c` vs `0x18`), `GALF` Flags, and `TOCS`

### 6.1 Architectural Evolution from Flat Boot Arguments

In first-generation (A7-class) enclave firmware, no `EP 0xFE` directory-table handoff existed. The bootloader placed a flat boot-arguments structure (`SEPA`, at least `0x68` bytes) in protected enclave RAM containing the TrustZone base/size (for out-of-line keepout and sleep hashing), a 20-byte boot manifest digest, and an optional expected anti-replay token digest; anti-replay enforcement was governed solely by a hardware fuse bit rather than a host flag.

Modern Apple Silicon (from M1 / System Software 13.5 onward) replaces that flat structure with a directory-indexed shared-memory buffer registered over `EP 0xFE`.

### 6.2 Meaning of `0x1c` vs. `0x18` on `EP 0xFE`

**`0x1c` and `0x18` are NOT command opcodes.** The `EP 0xFE` registration message does **not** use the standard `(ep, tag, type, param, data)` field split; instead, bits `[31:16]` hold a **16-bit buffer size in 4 KiB units** (identical across 13.5, 14.8.3, 26.6.2, and 27.x):

| Bit Range | Field | Encoding |
|---|---|---|
| `[7:0]` | `endpoint` | `0xfe` |
| `[15:8]` | `reserved` | `0x00` |
| `[31:16]` | `size_4k` | Little-endian `u16`: `total_shmem_bytes >> 12` |
| `[63:32]` | `iova_4k` | Little-endian `u32`: `shmem_iova >> 12` |

Both `total_shmem_bytes` and `shmem_iova` must be 4 KiB-aligned (`>> 12` without remainder), and `total_shmem_bytes >> 12` must fit in 16 bits (`<= 0xffff`).

All four generations (13.5, 14.8.3, 26.6.2, and 27.x) populate the same five production directory entries (`CINP` `0x8000` bytes panic buffer, `GALF` `0x1000` rounded up to a 16 KiB page, `OPLA` local policy manifest, `IPIS` bootloader manifest, and `TOCS` test canary) plus optional debug channels (`NSOC`, `UGDB`, `EROC`, `ACTR`, `SDIT`, `GRAD`, `GOLM`). Standalone trusted-execution-monitor channel mapping was added in 26.6.2 and is absent on 13.5 and 14.8.3.

- **`0x1c`** corresponds to `` `0x1c000` `` bytes (112 KiB): `0x4000` directory + `0x8000` `CINP` + `0x4000` `GALF` + `0x4000` `OPLA` + `0x4000` `IPIS` + `0x4000` `TOCS`.
- **`0x18`** corresponds to `` `0x18000` `` bytes (96 KiB): the same layout with one 16 KiB (`0x4000`) directory slot omitted (for example, omitting `TOCS` or `GALF`).

### 6.3 `GALF` (`FLAG`) Directory Entry Semantics and Version Delta

The `GALF` slot begins with a 4-byte little-endian byte length (`0x20` for four 8-byte entry slots), followed by `(4-byte tag, 4-byte LE u32 value)` pairs. On **System Software 13.5 (M1/M2) and 14.8.3 (M3)**, the header length is still `0x20` (and 256 bytes are copied), but **only the first entry (`TRAx`) is populated** while the remaining three 8-byte slots are zeroed; `OPES`, `spif`, and `DPES` were introduced in **26.6.2**:

| Wire Tag (4CC LE) | Logical Name | 13.5 (M1/M2) & 14.8.3 (M3) | 26.6.2 (M4 / A18 Pro) | 27.x (M5 / M6) | Bit Definitions & Host Requirement |
|---|---|---|---|---|---|
| `TRAx` | `xART` | `0` normally; `1` during obliteration | `0` normally; `1` during obliteration | `2` normally; `3` during obliteration | **Bit `0` (`0x1`)**: active obliteration flag (derived from NVRAM `oblit-inprogress`; **must remain `0`** during normal boot). **Bit `1` (`0x2`)**: host capability flag introduced in 27.0.1+ alongside 27.x `xarm` extensions (`0x21`). |
| `OPES` | `SEPO` | **Absent (zeroed)** | `0` (or `1` with hardcoded TXM channel) | `0` (or `1` with hardcoded TXM channel) | **Added in 26.6.2.** Boolean (`0`/`1`) indicating whether a hardcoded trusted-execution-monitor secure-channel device address was provisioned. Set `0` on standard Linux boots. |
| `spif` | `fips` | **Absent (zeroed)** | `0` on production builds | `0` on production builds | **Added in 26.6.2.** 9-bit FIPS self-test/mode bitmask (`<= 0x1ff`), populated only on development builds via debug configuration. Always `0` on production systems. |
| `DPES` | `SEPD` | **Absent (zeroed)** | `0` (constant) | `0` on production builds | **Added in 26.6.2; expanded in 27.x.** Debug/diagnostic hardware bitmask: bit `1` (`0x2`) enables fabric parity checking; bit `2` (`0x4`) disables internal monitors on debug builds. Always `0` on production systems. |

**Is `TRAx = 2` required for `xarm` / Gigalocker mode?**
**No.** Gigalocker mode is active regardless of `TRAx = 2`:
- System Software 13.5 (M1/M2), 14.8.3 (M3), and 26.6.2 (M4/A18 Pro) all operate Gigalocker with `TRAx = 0`.
- Minimal Linux handoffs containing only `CINP` (panic buffer), `OPLA` (local policy manifest), and `IPIS` (bootloader manifest) — omitting both `GALF` and `TOCS` entirely — successfully boot the enclave and operate `xarm` in Gigalocker mode across M1 through M6.
- If a driver targeting 27.x chooses to include `GALF` with `TRAx = 2`, it **must** also implement the `xarm` `0x21` analytics ACK handler.

### 6.4 `TOCS` (`SCOT`) Directory Entry

Identical across System Software 13.5, 14.8.3, 26.6.2, and 27.x, the `TOCS` entry carries a static 32-byte test canary string (`0x20` length prefix followed by the NUL-terminated ASCII literal `"This is my wonderful test data!\0"`). It serves solely as a built-in channel-object plumbing test alongside the real manifest objects `OPLA` and `IPIS`. It has no functional effect on boot security, persistent storage, or biometrics and may be safely omitted.

---

## 7. Platform Delta Summary (13.5 M1/M2 -> 14.8.3 M3 -> 26.6.2 M4/A18 Pro -> 27.x M5/M6)

| Interface Aspect | 13.5 (M1 / M2) | 14.8.3 (M3 / Pro / Max) | 26.6.2 (M4 / A18 Pro) | 27.x (M5 / M6) |
|---|---|---|---|---|
| Wire frame & CRC-16/CCITT-FALSE (`0x01`, `0x06`) | Active & identical | Identical | Identical | Identical |
| On-disk `.gl` format (`0x9000` slot, 34B hdr, CRC-32, COW/repair) | Active & identical | Identical | Identical | Identical |
| `xarm` storage & identity (`0x00`, `0x01`, `0x05`–`0x07`, `0x0e`, `0x13`) | Active & identical | Identical | Identical | Identical |
| `xarm` silent disable notifications (`0x1d`, `0x1e`, `0x1f`) | **Absent** (reply `0x16`) | **Absent** (reply `0x16`) | **Added** (no reply) | Identical (no reply) |
| `xarm` analytics opcode `0x21` | **Absent** (reply `0x16`) | **Absent** (reply `0x16`) | **Absent** (reply `0x16`) | **Added** (`ver=1`, ACK `0x00`) |
| `xars` core ops (`0x02`–`0x04`, `0x08`–`0x0d`, `0x10`–`0x11`, `0x14`) | Active (80 s timeout) | Identical | Identical | Identical |
| `xars` `0x0f` (Generate `snon`) | Base (`byte 5 = 0`) | Base (`byte 5 = 0`) | +Slot output flag (`byte 5 = 1`) | Identical |
| `xars` `0x12` (Commit manifest hash) | Zero-payload (`len = 0`) | +Manifest hash OOL (`<= 48 B`) | +Explicit `(slot, has_hash)` in bytes `6..7` | Identical |
| `xars` `0x15` (`bncn`) & `0x16`–`0x17` (security epochs) | **Absent** | **Added** | Identical | Identical (`0x17` unbounded early-boot wait) |
| `xars` `0x18`–`0x1c` (AP boot slots) & `0x20` (aux SE app hash) | **Absent** | **Absent** | **Added** | Identical (`0x18` unbounded early-boot wait) |
| Boot SHMEM `EP 0xFE` framing & `CINP`/`OPLA`/`IPIS`/`TOCS` | Active (`size_4k` in `[31:16]`) | Identical | Identical (+ standalone TXM map) | Identical |
| `GALF` populated tags | **`TRAx` only** (`0` / `1`; 3 zero slots) | **`TRAx` only** (`0` / `1`; 3 zero slots) | `TRAx` (`0`/`1`), `OPES`, `spif`, `DPES` (`0`) | `TRAx` (`2`/`3`), `OPES`, `spif`, `DPES` (debug bits) |
| Cross-SoC differences within generation | None (M1/M1 Pro/M2/M2 Pro identical) | None (M3/M3 Pro/M3 Max identical) | None (M4/A18 Pro identical) | None (M5/M6 identical) |
