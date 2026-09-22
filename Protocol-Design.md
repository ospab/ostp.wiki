# Protocol Design

![Crypto](https://img.shields.io/badge/Crypto-Noise__NNpsk0-blueviolet?style=flat-square)
![Transport](https://img.shields.io/badge/Transport-UDP-informational?style=flat-square)
![DPI](https://img.shields.io/badge/DPI-Resistant-brightgreen?style=flat-square)

[Russian / Русский](Protocol-Design_ru)

## Overview

OSTP (Obfuscated Secure Transport Protocol) is a UDP-based encrypted tunnel designed for maximum resistance to Deep Packet Inspection (DPI) and Traffic Shaping (TSPU) systems.

### Design Principles

1. **Kerckhoffs's Principle** — Security depends solely on the access key. The binary contains no protocol-specific strings or magic constants.
2. **Per-packet indistinguishability** — Every byte on the wire is cryptographically random. No handshake signatures, version fields, or fixed patterns.
3. **Key-derived everything** — Obfuscation masks, PSK, and even padding ranges are derived from the access key via HKDF-SHA256.

## Wire Format

### Handshake Packet

```
[session_id:4][noise_len:2][noise_payload:N][random_padding:var]
 ↑ XOR-masked                ↑ Cleartext (used to derive mask)
```

- **session_id** (4 bytes) — Random per-session identifier, XOR-masked
- **noise_len** (2 bytes) — Length of Noise payload, XOR-masked
- **noise_payload** (N bytes) — Noise_NNpsk0 handshake message
- **random_padding** (key-derived range) — Random bytes to prevent size fingerprinting

### Data Packet (Post-Handshake)

```
[session_id:4][nonce:8][AEAD_ciphertext:N]
 ↑ XOR-masked   ↑ XOR-masked   ↑ ChaCha20-Poly1305 encrypted
```

### Obfuscation Mask Derivation

The 6-byte header mask for handshake packets is derived from the Noise payload:

```
sample = packet[6..38]  // First 32 bytes of payload
mask   = HMAC-SHA256(obfuscation_key, sample)[0..6]
header ^= mask
```

For data packets, the mask is derived from the ciphertext:

```
sample = packet[12..44]  // First 32 bytes of ciphertext
mask   = HMAC-SHA256(obfuscation_key, sample)[0..12]
header ^= mask
```

Since the Noise ephemeral key is cryptographically random and the AEAD ciphertext is indistinguishable from random, the mask is unique per packet.

## Inner Frame (Post-Decryption)

The `AEAD_ciphertext` in the Data Packet layout above isn't the raw application payload — it's itself a small framed record, decrypted only after the outer envelope's mask and AEAD tag both check out:

```
[12-byte FrameHeader: version, kind, 2 random bytes, stream_id, payload_len, pad_len]
[payload: payload_len bytes]
[padding: pad_len random bytes]
```

`kind` is one of `Handshake`(unused on the wire), `Data`, `Close`, `KeepAlive`, `Nack`, `Ack`. A `Data` frame's payload is a tag-length-value **`RelayMessage`** — `Connect(addr)`, `Data(bytes)`, `Close`, `ConnectOk`, `Error(msg)`, `Ping`/`Pong(ts)`, `UdpAssociate`, `UdpData(addr, bytes)` — this is the layer that actually multiplexes many proxied TCP connections and UDP flows over the one encrypted session. Full field-by-field layout: [`specification.md`](https://github.com/ospab/ostp/blob/master/docs/en/specification.md).

## Key Derivation

All secrets are derived from a single `access_key` using HKDF-SHA256 (RFC 5869):

```
key_hash = SHA-256(access_key)
salt     = key_hash[0..16]
info     = key_hash[16..32]
prk      = HMAC-SHA256(salt, access_key)

obfuscation_key = HKDF-Expand(prk, info || 0x01, 8)
psk             = HKDF-Expand(prk, info || 0x02, 32)
pad_params      = HKDF-Expand(prk, info || 0x03, 2)
```

The padding range is computed from `pad_params`:
- `pad_min = 16 + (pad_params[0] % 64)`  → range [16, 79]
- `pad_max = pad_min + 48 + (pad_params[1] % 128)` → pad_min + [48, 175]

Different access keys produce different padding distributions, making universal size-based filters impossible.

## Noise Protocol

OSTP uses the **Noise_NNpsk0** pattern:

```
Noise_NNpsk0(psk):
  → psk, e
  ← e, ee
```

- **NN** — No static keys (anonymous)
- **psk0** — Pre-shared key injected at position 0
- **Primitives**: X25519, ChaChaPoly, BLAKE2s

The PSK is derived from the access key, preventing unauthorized parties from completing the handshake.

### Transport keys & forward secrecy

The two directional transport keys come from Noise's `Split()` over the final
chaining key `ck` — **not** from the handshake hash `h`. This matters:

- `ck` absorbs the ephemeral `ee` Diffie-Hellman result; `h` never does (it only
  mixes public transcript data — the ephemeral public keys and on-wire
  ciphertexts). Keys derived from `h` would depend only on the PSK and public
  data, so anyone with the access key could decrypt any recorded session — and
  the ephemeral key exchange would be cryptographically pointless.
- Deriving from `ck` binds each session to its ephemeral private keys, which are
  discarded after the handshake, giving the session **forward secrecy**: a later
  PSK compromise does not expose past traffic.

This is a wire-breaking property gated by the internal protocol version
(currently **5**); peers on an older version derive different keys and cannot
interoperate — there is no plaintext version byte on the wire.

## ARQ (Automatic Repeat Request)

OSTP includes a selective-acknowledgment ARQ layer over an unreliable datagram substrate:

| Parameter | Default | Description |
|---|---|---|
| `max_reorder` | 16384 | Maximum gap between expected and received nonce before an immediate `Nack` |
| `reorder_buf` | 8192 | Maximum buffered out-of-order frames |
| `rto` | 100ms (adaptive) | RFC 6298 `SRTT + 4×RTTVAR`, clamped to `[50ms, 16s]`, backoff up to 64× on retransmit |
| `max_retries` | 8 | Retries before zombie eviction (actual cutoff is `max_retries + 2` = 10 attempts) |
| `max_sent_history` | 32768 | Cap on cached sent frames awaiting ACK |

Acknowledgment is cumulative + SACK (up to 7 selective ranges plus the cumulative range, 8 total). NACKs are rate-limited to at most once per `max(10ms, RTO/2)` to trigger fast retransmit without storming under bursty loss.

**Gap recovery**: a frame evicted after exhausting its retries can never be retransmitted again. If that leaves the receiver's expected-nonce cursor stalled with no forward progress for `clamp(8×RTO, 2s, 10s)`, it deliberately skips the unrecoverable nonce and delivers everything already buffered behind it — trading one lost `RelayMessage` chunk for a session that would otherwise freeze permanently.

**Congestion control**: a BBR-inspired controller governs how much data may be in flight — exponential slow start from a 32-packet window (tolerant of isolated loss; only 3+ losses within 500ms count as sustained congestion), additive-increase/×0.7-multiplicative-decrease probe-bandwidth phase, and Karn's-algorithm RTT sampling (never from a retransmitted frame).

## Transport Modes

The masked/encrypted datagram described above is carried over one of two carrier transports, chosen independently of everything above it:

- **UDP** (default) — each OSTP datagram is one UDP datagram.
- **UoT (UDP-over-TCP)** — each OSTP datagram is carried inside a plain TCP byte stream, framed with a 2-byte big-endian length prefix. No protocol is mimicked; the TCP stream is just length-prefixed opaque blobs, for networks that block or throttle unrecognized UDP. Optionally, the first (handshake) TCP segment can be split into small delayed chunks so DPI inspecting only the first segment never sees a complete handshake — see [Configuration](Configuration) (`transport.tcp_fragmentation`).

Before the handshake, on either transport, the client may also send a configurable number of random-size junk datagrams stamped with a time-rotating, key-derived marker (`JUNK_MARKER_WINDOW_SECS` = 60s) rather than a fixed constant — see [`obfuscation.md`](https://github.com/ospab/ostp/blob/master/docs/en/obfuscation.md) for the derivation.

## DPI Resistance Analysis

### What a DPI system sees

- **No magic bytes** — First bytes are XOR-masked with key-derived randomness
- **No fixed packet sizes** — Padding range varies per access key
- **No protocol strings in binary** — HKDF salt/info derived from key hash
- **No version fields** — Entire header is masked
- **UDP packets** — Indistinguishable from QUIC, WireGuard, or random UDP traffic

### What remains identifiable

- **UDP traffic on a fixed port** — Mitigated by using common ports (443, 8443)
- **Traffic patterns** — Mitigated by adaptive padding strategy
- **Noise pattern string in binary** — `"Noise_NNpsk0_25519_ChaChaPoly_BLAKE2s"` is standard and shared by thousands of projects

---

[← Configuration](Configuration) | [Share Links →](Share-Links)
