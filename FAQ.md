# FAQ

[Русская версия](FAQ_ru)

## General

### How is OSTP different from VLESS, Shadowsocks, Hysteria and others?

It is its own protocol and its own stack, written from scratch: the handshake, reliability, obfuscation, server, CLI and apps. On UDP and
plain UoT it does not imitate another protocol; the bytes look random from the first one. Its TLS transport runs over a real certificate
on your domain. It has seamless roaming that keeps connections open across network changes. It is **not** a mature ecosystem: one
maintainer, fewer clients, less real-world testing than Xray or sing-box.

### Is it compatible with Xray, sing-box or WireGuard clients?

No. An OSTP server serves OSTP clients only, and OSTP clients connect only to OSTP servers.

### Does one server support many users?

Yes. Each access key is a user, with an optional name and traffic cap; the panel and API manage them.

## Connecting

### The handshake fails. What should I check?

1. The key: it must be one of the server's `access_keys`.
2. Versions: client and server must speak the same protocol version, otherwise they derive different keys and the handshake simply
   fails, with no error message on the wire. Update both.
3. The transport: if UDP fails and TCP works, the network blocks UDP; use `uot` or TLS.
4. The server: `journalctl -u ostp -f` while the client connects. If the server logs your handshake but the client gets no answer, the answer
   is lost on the way back (or, on servers before 0.4.6-beta.5, `127.0.0.1` was first in `listen`). If the server logs nothing, the
   packets do not reach it.
5. The address: if nothing at all reaches the server from your network but it works from elsewhere, the address may be blocked. See below.

### Which ports does it use?

Whatever `listen` says; the templates use 50000, UDP and TCP on the same port. The TLS transport uses 443. You can use any port, but a
port does not make traffic look like something else.

### My server's IP was blocked. Can a setting fix that?

No. Filtering systems that classify traffic then block by IP (and port) for everyone; a blocked address rarely comes back. Move to a new
address. To make it last longer: prefer the TLS transport where filtering is heavy, and exclude your own country's services (banks,
government sites, local messengers) from the tunnel, so they do not see and log your server's address.

## Detection

### Can my provider see that I use OSTP?

It cannot read your traffic, and on UDP/UoT there are no fixed bytes to match. But:

- traffic that looks fully random from the first byte can be flagged precisely because it matches nothing known;
- volume and timing show that some tunnel is in use;
- the TLS handshake of the client comes from `rustls`, not a browser.

So "hard to identify" is honest; "undetectable" is not. See [Protocol Design](Protocol-Design#what-it-does-not-hide).

### What is Kerckhoffs's principle here?

The code is public; only the access key is secret. Without a key an observer cannot unmask headers, complete a handshake or tell junk from data.
It does not mean traffic analysis is impossible, only that knowing the code is not enough to decrypt or impersonate.

## Performance

### What is the overhead?

Every packet carries about 40 bytes of headers and authentication tag. Padding matters more: the client pads small packets up to at least
about 220 bytes, and the server rounds sizes up to 64-byte steps and adds up to 256 random bytes. Full-size packets (downloads) stay within
the MTU, so bulk traffic costs little; traffic made of many small packets (chats, games, ACKs) can cost several times its size. UoT adds
TCP's overhead, TLS adds its records. The padding is the price of hiding message sizes.

### Do I need `mux`?

Usually not. One session already carries all your connections. `mux` runs several sessions in parallel to spread loss on bad networks; it
also makes more connections for a filter to look at.

## Security

### What cryptography is used?

Noise `NNpsk0` with X25519, ChaCha20-Poly1305 and BLAKE2s for the handshake, ChaCha20-Poly1305 per packet, HKDF-SHA256 to derive secrets from the
access key, HMAC-SHA256 for header masks. Sessions have forward secrecy.

### How do I report a vulnerability?

Privately, see [SECURITY.md](https://github.com/ospab/ostp/blob/alpha/SECURITY.md).

---

[← Building from Source](Building-from-Source) | [Home](Home)
