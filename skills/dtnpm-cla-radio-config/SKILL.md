---
name: dtnpm-cla-radio-config
description: >-
  Configures Convergence Layer Adapters (`tcpclv4`, `hqfbp`, `mercury-arq`, `cscl-bluetooth`, `aprs-kiss`, `ltp`, `file-cla`) inside `dtnpm` or standalone (`dtnpm-cla-hqfbp-kiss`, `dtnpm-cla-mercury-arq`, `dtnpm-cla-ltp-kiss`), including KISS TCP/Serial, Direwolf, APRS/AX.25 messaging & SenML ingress (`dtn.aprs.ingress` Rego policy), Mercury TNC, Bluetooth RFCOMM/SPP (`DTN-Android-Messenger` CSCL-02), `esp-pdu-tnc` (ESP-NOW 250-byte MTU, RaptorQ vs Reed-Solomon encoding selection), half-duplex pacing, rate limits, file-based sneakernet/external-tool spooling, and explicit safety opt-ins (`--require-callsign`, `--allow-unidentified-rf`, `--allow-unauthenticated-udp`, `allow-ip-migration`). Use when wiring radio modems, KISS TNCs, APRS gateways, Bluetooth SPP peers, UDP links, Hamnet TCPCLv4 peers, or filesystem bundle bridges.
---

# Radio & Network CLA Configuration (`dtnpm-cla-*`)

This skill covers configuring the Convergence Layer Adapter (CLA) families in the `dtn-postmaster` ecosystem (`tcpclv4`, `hqfbp`, `mercury-arq`, `cscl-bluetooth`, `aprs-kiss`, `ltp`, `file-cla`), either in integrated mode (`[[clas]]` inside `dtnpm`) or as a standalone daemon over gRPC/UDS.

## 1. TCPCLv4 over Hamnet / 44Net / Internet

In `dtnpm`'s `config.toml`:

```toml
[[clas]]
name = "tcpcl-hamnet"
type = "tcpclv4"
address = "[::]:4556"
# Cleartext mode compliant with amateur radio regulations (disable TLS)
require-tls = false
peers = ["44.27.131.233:4556"]
```

## 2. HQFBP over KISS (Direwolf, Soundmodem, ESP-NOW, Serial TNC)

Suitable for VHF/UHF/HF modems via KISS TCP (`127.0.0.1:8001` under Direwolf, `127.0.0.1:18001` under `esp-pdu-tnc`) or serial port (`/dev/ttyUSB0`).

### Integrated Configuration in `dtnpm` (`config.toml`)

```toml
[[clas]]
name = "kiss-vhf"
type = "hqfbp"
callsign = "F4TEST-1"

[clas.transport]
type = "kiss-tcp"
server-addr = "127.0.0.1:8001"
port = 0
```

### Channel-Matched HQFBP Encoding Pipelines

Select the encoding pipeline to match the physical link's error behavior and MTU:

- **Direwolf / AFSK / G3RUH (bit-error channel)**:
  Use chunking plus Reed-Solomon error correction:
  `hailing-encodings = "gzip, chunk(150), crc32, h, rs(255, 233)"`
  `default-bundle-encodings = "gzip, chunk(150), crc32, h, rs(255, 233)"`
- **ESP-NOW via `esp-pdu-tnc` (250-byte max PDU, hardware 802.11b CRC-32 FCS packet-erasure channel over 115200-baud UART)**:
  **Do not** use `rs(255, 233)` — 255-byte codewords exceed the 250-byte ESP-NOW MTU (causing silent drops in `esp-pdu-tnc`), and intra-frame RS cannot recover frames already discarded by the 802.11 MAC FCS. Instead use RaptorQ erasure coding with UART rate pacing (see `dtnpm/examples/stata-esp-hqfbp.yaml` / `statb-esp-hqfbp.yaml`):
  - `hailing-encodings = "h"`
  - `default-bundle-encodings = "gzip, crc32, rq(dlen, 140, 2), h"` (`140`-byte symbols + 4 B PayloadId + ~65–80 B CBOR header fit inside 250 bytes, with 2 repair symbols and self-describing headers)
  - `rate-limit-bytes-per-sec = 4000`, `burst-capacity-bytes = 512`

### Standalone Configuration (`dtnpm-cla-hqfbp-kiss`)

`Config` fields (`kebab-case` in TOML/YAML) cover:
- `callsign` and `require-callsign` (rejects `N0CALL` / empty if enabled).
- `max-concurrent-senders` (default `64`), `max-in-flight-bytes` (default 16 MiB), `session-ttl` (default `60s`), `sweep-interval` (default `5s`).
- `[transport]`:
  - `type = "kiss-tcp"`: `server-addr`, `bind-addr`, `port`, `tx-delay`, `persistence`, `slot-time`, `tx-tail`, `reconnect-initial`, `reconnect-max`, `rate-limit-bytes-per-sec`, `burst-capacity-bytes` (default `2048`).
  - `type = "kiss-serial"`: `path` (e.g., `"/dev/ttyUSB0"`), `baud-rate` (default `9600`), same KISS timings and rate limiter.
  - `type = "udp"`: `bind-addr`, `peer-addr` (reserved for GNURadio streams or local testbenches).

Secure standalone startup:

```bash
dtnpm-cla-hqfbp-kiss \
  --socket /run/dtnpm/grpc.sock \
  --token-file /etc/dtnpm/cla-token.secret \
  --config /etc/dtnpm/hqfbp.toml \
  --require-callsign
```

Testbench / listen-only exception (`N0CALL`): `--allow-unidentified-rf`.

## 3. Mercury Connected ARQ (`dtnpm-cla-mercury-arq`)

Designed for Mercury HF modems exposing a control port (`127.0.0.1:8300`) and an ARQ data port (`127.0.0.1:8301`).

Main fields (`kebab-case`):
- `my-callsign`, `require-callsign`
- `control-addr` (`127.0.0.1:8300`), `data-addr` (`127.0.0.1:8301`)
- `bandwidth` (Hz, e.g., `500`, `2300`, `2750`; default `2300`)
- `connect-timeout` (`30s`), `grace-period` (`30s`), `idle-timeout`
- `[[peers]]`: `callsign`, `node-id` (optional, default `dtn://<callsign>/`)

Standalone launch:

```bash
dtnpm-cla-mercury-arq \
  --socket /run/dtnpm/grpc.sock \
  --token-file /etc/dtnpm/cla-token.secret \
  --config /etc/dtnpm/mercury.toml \
  --require-callsign
```

Explicit opt-in option for testbench without a valid callsign: `--allow-unidentified-rf`.

## 3b. Bluetooth RFCOMM/SPP CSCL-02 (`dtnpm-cla-cscl-bluetooth`)

Embedded in `dtnpm` under the `cla-bluetooth` feature (included in `desktop`) for exchanging BPv7 bundles over Bluetooth Classic SPP (`00001101-0000-1000-8000-00805f9b34fb`) using CSCL-02 (`dtnpm-cscl`), including interoperability with `DTN-Android-Messenger`.

Pair and trust the remote device before use:

```bash
bluetoothctl power on
bluetoothctl pair <PEER_MAC>
bluetoothctl trust <PEER_MAC>
```

`config.toml` (`[[clas]]` with `type = "cscl-bluetooth"`):

```toml
[[clas]]
name = "bt0"
type = "cscl-bluetooth"
enabled = true
listen = true
require-authentication = true
max-sessions = 16
connect-timeout = "30s"
session-idle-close = "25s"

[clas.cscl]
local-mru = 16384
ack-enabled = true
ack-rto = "15s"
ack-max-retries = 3

[[clas.peers]]
mac = "04:29:2E:CF:DF:B4"
node-id = "dtn://f4jxq-15/"
enabled = true
```

## 3c. APRS/AX.25 over Direwolf KISS TCP (`dtnpm-cla-aprs-kiss`)

Embedded as a library-only CLA in `dtnpm` under the `cla-aprs` feature (included in `desktop` and `node-headless`) with `type = "aprs-kiss"` (or `"aprs"`). Connects to a Direwolf KISS TCP TNC (`127.0.0.1:8001`, zero unsolicited KISS control frames) using AX.25 UI (`Control 0x03`, `PID 0xF0`), experimental tocall `APZDTN`, and configurable `tx-path` (up to 8 hops).

- **Phase 1 — Bidirectional APRS Messaging <-> `/chat`**:
  - Inbound `:ADDR9    :text{msgno` frames matching `local-callsigns` route to `local-target-eid`; frames whose final unrepeated digipeater alias is `"DTN"` forward to `dtn://<addressee_dtn_node>/chat`.
  - Registers a single virtual gateway peer `dtn://aprs-gw/` (`gateway-eid`) carrying the canonical `APRS` alias (for explicit `[[routes]]`, `explicit-destinations`, or Block 200 `APRS1-1` trajectories). Bare callsigns in `explicit-destinations` (e.g. `"F4ABC-7"`) map to `dtn://f4abc-7/chat` while active and withdraw cleanly when paused/disabled.
  - Outbound UTF-8 `/chat` payloads are transliterated to printable 7-bit ASCII (`<= 67` bytes, no RF fragmentation; `{`, `|`, `~` stripped).
  - Pre-policy guards enforce anti-echo, `ack`/`rej` filtering and `{msgno}` retry correlation (`tx-retry-delays-secs = [15, 30, 60]`), bounded `(kind, src, dst, msgno, hash)` deduplication (`dedup-ttl-secs = 120`, `dedup-max-entries = 1024`), and shared RF leaky-bucket pacing (`rate-limit-bytes-per-sec = 120`, `burst-capacity-bytes = 256`).
  - Inbound APRS frames have no cryptographic BPSec signature and are **never** signed with the local station key; BPSec verification policy (`policy = "warn"`, the default) is configured in `<data-dir>/keystore.toml` or via WebUI **Station -> BPSec Security** to ingest them with the unsigned badge (`policy = "strict"` drops them fail-closed).
- **Phase 2 — Opt-In APRS Weather & Telemetry -> RFC 8428 SenML**:
  - Disabled by default (`senml-target-eid` unset). Set `senml-target-eid = "dtn://<station>/senml"` to convert APRS 1.01 Ch. 12 weather reports (positionless `_` and position-prefixed `!`/`=`/`/`/`@` with `_` symbol, imperial -> SI units) and Ch. 13 telemetry (`T#seq,a1..a5,bits` calibrated with per-station bounded `PARM.`/`UNIT.`/`EQNS.`/`BITS.` metadata) into RFC 8428 SenML JSON (`"bn": "urn:dev:aprs:<CALLSIGN>:"`).
  - Broadcast sensor packets unconditionally enforce `send_ack = false`.
- **Pre-Bundle `package dtn.aprs.ingress` & Upstream Rego Filtering**:
  - Evaluates `data.dtn.aprs.ingress.decision` before bundle creation (embedded fail-closed default or external `ingress-policy-path`) with `#[serde(deny_unknown_fields)]`, strictly separated from `dtn.routing` (no `next_hop`/`peer_id`/`cla`), and clamped by non-bypassable Rust anti-amplification ceilings (`max-spray-quota = 4`, `max-lifetime-secs = 3600`, `max-hop-limit = 8`).
  - Upstream `dtn.routing` excludes `aprs-kiss` peers from Spray-and-Wait by default (`aprs_snw_allowed_peers` opt-in), and `dtn.egress` admits only `/chat` bundles `<= 67` bytes (`SKIP` otherwise).

`config.toml` (`[[clas]]` with `type = "aprs-kiss"`):

```toml
# BPSec verification policy (`policy = "warn"`, the default) is configured in
# `<data-dir>/keystore.toml` or via WebUI **Station -> BPSec Security**.

[[clas]]
name = "aprs0"
type = "aprs-kiss"
enabled = true
aliases = ["2M", "VHF"]
kiss-addr = "127.0.0.1:8001"
kiss-port = 0
callsign = "N0CALL-10"
tocall = "APZDTN"
tx-path = ["WIDE1-1", "WIDE2-1"]
gateway-eid = "dtn://aprs-gw/"
local-callsigns = ["N0CALL", "N0CALL-10"]
local-target-eid = "dtn://n0call-10/chat"
explicit-destinations = ["F4ABC-7"]
# Opt-in Phase 2 Weather & Telemetry -> SenML JSON
# senml-target-eid = "dtn://n0call-10/senml"
# Optional custom pre-bundle Rego policy (`package dtn.aprs.ingress`)
# ingress-policy-path = "/etc/dtnpm/aprs_ingress.rego"
max-spray-quota = 4
max-lifetime-secs = 3600
max-hop-limit = 8
rate-limit-bytes-per-sec = 120
burst-capacity-bytes = 256
```

## 4. LTP (RFC 5326 / RFC 7122) over UDP or KISS (`dtnpm-cla-ltp-kiss`)

### Main Parameters

- `engine-id`: local LTP engine identifier (e.g., `1001`).
- `max-segment-payload-len`: maximum LTP data segment payload in bytes (default `1400`). Must be lowered to match link MTU: e.g., `200` for 250-byte ESP-NOW `esp-pdu-tnc` links (`dtnpm/examples/stata-esp-ltp.yaml` / `statb-esp-ltp.yaml`), or `80` for narrowband Mercury HF links (`stata-ltp.yaml`).
- `[transport]`:
  - `type = "udp"`: `bind-addr` (default `0.0.0.0:1113`).
  - `type = "kiss-tcp"`: `server-addr`, `port`, `min-frame-len` (e.g., `15` bytes minimum required by Direwolf, `0` by default), `rate-limit-bytes-per-sec`, `burst-capacity-bytes` (`2048`), `half-duplex` (`true` on simplex radio link), `turnaround-mode` (`"wait-for-report"` or `"fixed-dwell"`), `turnaround-timeout` (`3s`), `dwell-time` (`500ms`).
- `[[peers]]`: `engine-id`, `address`, `node-id`, `rtt`, `ack-margin`, `allow-ip-migration` (default **`false`**).

### UDP Security and Explicit Opt-In

By default, LTP over UDP **rejects** unconfigured dynamic peers and source IP migrations (`allow-ip-migration = false`) in order to block routing spoofing.

If the environment is already secured (closed WireGuard/IPsec tunnel) or in a lab:
- Per peer: set `allow-ip-migration = true` in `[[peers]]` only for that peer.
- Global unauthenticated mode: pass `--allow-unauthenticated-udp` (or `DTN_LTP_ALLOW_UNAUTHENTICATED_UDP=1`) to the `dtnpm-cla-ltp-kiss` binary with full awareness of the risk.

## 5. File-Based CLA (`file-cla` — Sneakernet / USB / External Tools)

Integrated in `dtnpm` via the `cla-file` feature (`desktop`, `amsat`, `node-headless`, and `minimal` profiles). You can instantiate multiple `file-cla` entries with distinct `name`, directories, and APRS `aliases`.

```yaml
clas:
  - name: "file-usb"
    type: "file-cla"          # or "file"
    aliases: ["USB"]          # automatic transport tag "FILE" is also added
    max-bundle-size: "64MB"   # optional size cap (default: 64MB; prevents OOM on oversized files)
    outbox: "~/dtn-spool/usb/outbox"   # watched for incoming raw BPv7 files (deleted after dispatch)
    peers:
      "dtn://f4usb/": "~/dtn-spool/usb/inbox"  # dtnpm writes forwarded bundles here

  - name: "file-ext-tool"
    type: "file-cla"
    aliases: ["EXT"]
    outbox: "/var/lib/dtnpm/spool/ext/outbox"
    peers:
      "dtn://f4ext/": "/var/lib/dtnpm/spool/ext/inbox"
```

- `~/` is expanded against `$HOME`. Missing `outbox` and `peers` directories are created eagerly at startup with `0700` permissions on Unix. Existing group/world-accessible directories (`mode & 0o077 != 0`) are **rejected by default** (fail-closed) unless `allow-permissive-spool: true` is explicitly set; if any path cannot be created or accessed, `dtnpm` fails startup with an error.
- **Pre-flight validation**: Run `dtnpm -c <config> check-config` to validate EIDs, `file-cla` fields, path-safety invariants, and permissions without creating spool directories or starting the BPA.
- **Systemd (`dtnpm.service`)**: `dtnpm.service` enforces `ProtectSystem=strict` and `ProtectHome=true`, which block writes to `~/...` and `/var/spool/...`. When running under systemd, place spool directories under `/var/lib/dtnpm/spool/...` (`StateDirectory=dtnpm`) or explicitly whitelist custom paths via `ReadWritePaths=` in a unit drop-in.
- **Path & peer safety guards**: Each peer within a `file-cla` instance must have a distinct `inbox` directory, and `outbox` cannot be empty, `"."`, a station `data-dir`/config directory, or any CLA's `refused/` quarantine directory.
- **Atomic spooling**: External tools producing bundles into `outbox` should write to a temporary file outside `outbox` and atomically `rename(2)` it into `outbox` to avoid partial reads. Conversely, `hardy-file-cla` currently writes forwarded bundles to `inbox` via `tokio::fs::write` (non-atomic), so external tools consuming from `inbox` over slow media should allow writes to settle before reading.
- APRS routing: `--aprs-path USB1-1` routes only to `file-usb`, `--aprs-path EXT1-1` routes only to `file-ext-tool`, and `--aprs-path FILE1-1` reaches all `file-cla` instances.

---

## 6. External Modem & `rigctld` Auto-Launch (`process-policy`)

- **Control-address probing:** `modem-process` and `cat-control.process` probe the CLA's control/KISS-TCP socket (`control-addr` / `transport.server-addr`) or `rigctld-addr` before spawning; if already reachable, `dtnpm` skips launching and will start on demand if the daemon later stops. Multiple CLAs targeting the same `rigctld-addr` share one supervisor.
- **Host-only `process-policy` (local `config.toml`/`config.yaml` only, never editable via WebUI):**
  - `process-policy.allowed-dirs`: non-world-writable directories whose executables may be launched and selected in the WebUI (e.g. `["/opt/hamradio/bin"]`).
  - `process-policy.allowed-binaries`: additional binary names (in system dirs) or exact absolute executable paths.
  - `process-policy.allow-custom-binaries-from-config`: `true` trusts custom binaries + exact `args`/`working-dir` declared in the local config file while still blocking WebUI tampering.
- **Hardened execution invariants:** no shell, no `/tmp` / `/var/tmp` / `/dev/shm` (including symlink targets), and non-world-writable binary, parent directory, and `working-dir`.
