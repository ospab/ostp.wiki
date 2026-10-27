# Protocol Design

[Русская версия](Protocol-Design_ru)

A summary of how OSTP (Ospab Stealth Transport Protocol) works and, just as important, what it does not hide. The byte-level reference is the
[specification](https://github.com/ospab/ostp/blob/alpha/docs/en/specification.md); the reasoning behind the masking is in
[obfuscation.md](https://github.com/ospab/ostp/blob/alpha/docs/en/obfuscation.md).

## Layers

```
application traffic (TCP connections, UDP flows)
  └ RelayMessage: Connect / Data / Close / UdpData / Ping ... (many flows in one session)
    └ inner frame: kind, stream id, length, random padding          ← encrypted
      └ ChaCha20-Poly1305 with the session keys
        └ outer header: session id + nonce, XOR-masked per packet
          └ carrier: UDP datagram, or a length-prefixed frame in TCP (UoT), optionally inside TLS
```

## Keys

Everything comes from the access key through HKDF-SHA256: an 8-byte header-masking key, the 32-byte PSK for the handshake, the key's own
handshake padding range, and a junk-packet marker that changes every 60 seconds. The protocol version (currently 5) is mixed into the
derivation instead of being sent, so peers of different versions simply fail to handshake; there is no version byte on the wire.

## Handshake

`Noise_NNpsk0_25519_ChaChaPoly_BLAKE2s`: the client sends an ephemeral X25519 key authenticated with the PSK, the server answers with its own,
and the transport keys come from the final chaining key, so each session has forward secrecy (a later leak of the access key does not
decrypt recorded sessions). It is one round trip, not zero-RTT. The first message carries a timestamp and the session id; the server
rejects timestamps more than 300 s off and exact replays.

The handshake packet is `[session id 4][length 2][Noise message][random padding]`, with the first 6 bytes masked. Its padding range differs per
access key, so there is no single handshake size across all servers.

## Data packets

`[session id 4][nonce 8][ciphertext + 16-byte tag]`. The 12-byte header is XORed with `HMAC-SHA256(masking key, first 32 bytes of the
ciphertext)`, so it changes with every packet and looks as random as the ciphertext after it. The nonce is also the sequence number for
reliability. Inside, padding rounds messages up and adds a little jitter, so exact message sizes are not visible.

## Reliability and congestion

OSTP brings its own reliability, because UDP has none: cumulative + selective ACKs (up to 8 ranges), rate-limited NACKs for fast
retransmission, an RFC 6298 retransmission timer (50 ms to 16 s) with capped backoff, and recovery that skips a frame lost for good instead
of freezing the session. Congestion control is slow start from 32 packets, which tolerates isolated loss, then CUBIC (RFC 9438, ×0.7 on loss), with pacing so a
full window is not sent in one burst.

Over UoT and TLS this reliability runs on top of TCP's own, which costs some efficiency on lossy links; UDP is the most efficient carrier
where it works.

## Roaming

A session is identified by its session id, not the client's address. When the client's network changes, it moves the session to a new
socket of the same transport; the server switches the session's address only on a packet that passed authentication and carries a nonce
newer than any it has seen, so a replayed packet cannot steal the session. Open connections survive the move.

The client moves the session to a new socket after 10 seconds without an authenticated packet from the server, and on a network change
or after resume from sleep. If the moved session gets no answer, the client reconnects to the same server over the same transport,
with pauses of 1, 2, 5, 10, 20 and then 30 seconds. A first connection that fails is not retried. The client never switches transport or
server by itself; that is the user's choice.

## Carriers

- UDP: one OSTP packet per datagram.
- UoT: a TCP stream of `[2-byte length][packet]`. Without TLS, the client may first send random-size junk frames (dropped by the server by
  their marker) and split the head of its first frame into small delayed writes.
- TLS: the UoT stream inside real TLS with a real certificate on 443, optionally behind a web server on a secret HTTP-upgrade path. See
  [Domains & TLS](TLS-and-Domains).
- On UDP, an opt-in *TTL-desync* sends decoy packets with a TTL too low to reach the server before the handshake.

## What it does not hide

Being honest about this is part of the design:

- "Random-looking" is itself a category. UDP and plain UoT carry no fixed bytes, but a filter can flag any traffic it cannot identify
  and that looks fully random from the first byte. OSTP does not imitate other protocols on UDP/UoT. Where filtering targets unknown
  traffic, use TLS.
- Traffic shape. Volume, direction and timing still reveal that a tunnel is in use; padding blurs sizes but does not make a tunnel
  look like a website. Keepalives go out at a regular interval.
- TLS fingerprint. The TLS transport uses a real certificate and TLS stack, but the client's TLS handshake comes from `rustls`, not a
  browser, and can in principle be told apart from Chrome or Firefox.
- The server's address. Once a filtering system classifies traffic to an IP and port, it can block that address for everyone. Services
  used through the tunnel also see the server's IP. Protocol changes cannot unblock an address.
- Not a hidden service. An active prober cannot complete a handshake without a key, and non-OSTP TCP gets the fallback website or a
  decoy, but the server's ports are still open and answer.

---

[← Management API](Management-API) | [Desktop & Android apps →](GUI-Client)
