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

## Versions: v5 and v6

There are two handshakes. A profile with the server's public key (`pk`) speaks v6; one without it speaks v5, the 0.4.x protocol, which 0.4.x
clients and servers still speak. The link decides, and the client never switches between them. Since 0.5.0 a server with a key also accepts v5
clients while `protocol.accept_v5` is on (a transitional mode that goes away in 0.6). A v5 session is exactly the 0.4.5 wire (protocol version 5).
Details of both: the [specification](https://github.com/ospab/ostp/blob/alpha/docs/en/specification.md).

## Keys

Everything comes from the access key through HKDF-SHA256: the header-masking key, the 32-byte PSK for the handshake, the key's own handshake
padding range and, in v5, a junk-packet marker that changes every 60 seconds. In v5 the protocol version is mixed into the derivation instead
of being sent, so peers of different versions simply fail to handshake; there is no version byte on the wire. v6 derives its secrets with
public HKDF labels.

## Handshake

- v5: `Noise_NNpsk0_25519_ChaChaPoly_BLAKE2s`. The client and the server exchange ephemeral X25519 keys authenticated with the PSK. The client
  does not learn who the server is: anyone with the access key can run a server.
- v6: `Noise_NKpsk0_25519_ChaChaPoly_BLAKE2s`. The client also knows the server's static public key (`pk`) and the handshake fails against any
  other server. The handshake packet is masked, and each resend is the same message sealed anew, so repeats are not byte-identical.

Either way the transport keys come from the final chaining key, so each session has forward secrecy (a later leak of the access key does not
decrypt recorded sessions). It is one round trip. The first message carries a timestamp and the session id; the server rejects timestamps
more than 300 s off and exact replays. The handshake packet is `[session id 4][length 2][Noise message][random padding]` with the first 6
bytes masked; the padding range differs per access key, so there is no single handshake size across all servers.

## Data packets

`[session id 4][nonce 8][ciphertext + 16-byte tag]`. The 12-byte header is XORed with `HMAC-SHA256(masking key, first 32 bytes of the
ciphertext)`, so it changes with every packet and looks as random as the ciphertext after it. The nonce is also the sequence number for
reliability. Inside, padding rounds messages up and adds a little jitter, so exact message sizes are not visible.

## Streams (v6)

A v6 session has its own session layer. Stream ids are 32 bits (the client opens odd ones, the server even ones, at most 1024 open) and each
stream is ordered on its own, so a loss in one stream no longer holds up the others. A program's end of stream is a half-close (`Fin`) and the
reply still arrives; a stream the sender gave up on is reset alone (the program gets a TCP RST) instead of the receiver skipping the hole.
UDP flows are unsequenced datagrams that are not resent but count against the congestion window. The session `Close` carries a reason: the key
was removed, the traffic limit is used up, too many sessions for the key, the server is stopping, the key has expired. A client that gets
one stops and does not reconnect. An authenticated frame of a kind this version does not know is acknowledged and skipped, so newer peers can add
frames without breaking older ones. Peers also exchange a `Features` word, whose bits say what each side supports (server info, below).

## Server info

A server can describe itself to a client that holds a key: the operator's name, location, contact and a Markdown text, plus its version, carriers,
log privacy, IPv6 and DNS filtering, and the key's traffic, limit, expiry and device limit. It is sent only inside the tunnel, on request, at most
once per 10 s per session, and never before a session authenticates, so a prober sees nothing. The apps show it in the "i" window.

## Reliability and congestion

OSTP brings its own reliability, because UDP has none: cumulative + selective ACKs, rate-limited NACKs for fast retransmission, an RFC 6298
retransmission timer with capped backoff, and recovery that skips a frame lost for good instead of freezing the session. A stall detector treats
data in flight with no ACK progress for longer than `max(4 x SRTT, 1 s)` as lost and resends the oldest frame at once, instead of waiting out a
long backoff. A retransmit timeout is a congestion signal, as in TCP. Congestion control is slow start from 32 packets, then CUBIC (RFC 9438), with
pacing so a full window is not sent in one burst.

On UDP with `mtu` set to `auto`, a v6 session finds the datagram size itself (RFC 8899 style: it starts at 1200 bytes and probes up to 1452, per
direction) and lowers it when frames of one size keep getting lost. The RTT shown in the apps is the path's own round trip; the delay
a frame waits behind queued data is shown separately as the queue delay.

On a reliable carrier (UoT, TLS) this runs on top of TCP's own reliability, which costs some efficiency on lossy links, and OSTP treats a silent
connection differently: it does not read a short silence as a path change. The server limits how much it queues toward a TCP/TLS client to about
100 ms of that connection's measured rate, asks for BBR on those sockets (Linux, when the kernel has it) and sets `TCP_NOTSENT_LOWAT`, so a
ping does not wait behind a whole download. UDP is the most efficient carrier where it works.

## Roaming

A session is identified by its session id, not the client's address. When the client's network changes, it moves the session to a new
socket of the same carrier; the server switches the session's address only on a packet that passed authentication and carries a nonce
newer than any it has seen, so a replayed packet cannot steal the session. Open connections survive the move.

The client moves the session to a new socket after 10 seconds without an authenticated packet from the server, and on a network change
or after resume from sleep. If the moved session gets no answer, the client reconnects to the same server over the same carrier,
with pauses of 1, 2, 5, 10, 20 and then 30 seconds. A first connection that fails is not retried. The client never switches carrier or
server by itself; that is the user's choice.

## Carriers

The carrier is what lies under OSTP; OSTP itself is the transport protocol.

- UDP: one OSTP packet per datagram.
- UoT: a TCP stream of `[2-byte length][packet]`.
- TLS: the UoT stream inside real TLS with a real certificate on 443, optionally behind a web server on a secret HTTP-upgrade path. See
  [Domains & TLS](TLS-and-Domains).
- On UDP, an opt-in *TTL-desync* sends decoy packets with a TTL too low to reach the server before the handshake. (Junk packets and
  handshake fragmentation on UoT were removed in 0.4.7.)

## What it does not hide

Being honest about this is part of the design:

- "Random-looking" is itself a category. UDP and plain UoT carry no fixed bytes, but a filter can flag any traffic it cannot identify
  and that looks fully random from the first byte. OSTP does not imitate other protocols on UDP/UoT. Where filtering targets unknown
  traffic, use TLS.
- Traffic shape. Volume, direction and timing still reveal that a tunnel is in use; padding blurs sizes but does not make a tunnel
  look like a website. Keepalives go out at a regular interval.
- TLS fingerprint. The TLS carrier uses a real certificate and TLS stack, but the client's TLS handshake comes from `rustls`, not a
  browser, and can in principle be told apart from Chrome or Firefox.
- The server's address. Once a filtering system classifies traffic to an IP and port, it can block that address for everyone. Services
  used through the tunnel also see the server's IP. Protocol changes cannot unblock an address.
- Not a hidden service. An active prober cannot complete a handshake without a key, and non-OSTP TCP gets the fallback website or a
  decoy, but the server's ports are still open and answer.

---

[← Management API](Management-API) | [Desktop & Android apps →](GUI-Client)
