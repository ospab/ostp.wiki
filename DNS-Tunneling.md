# DNS Resolver (formerly "DNS Tunneling")

[Russian / Русский](DNS-Tunneling_ru)

> **This page used to document a `dnstt`-based DNS-tunneling transport.** That transport (and its vendored `dnstt` implementation) was removed from the codebase — there is no `dns` transport type, no `pubkey`/`privkey`/NS-delegation setup, and no way to carry OSTP traffic inside DNS queries in current OSTP versions. If you arrived here from an old link or an `ostp://...?type=dns...` share link, that configuration will no longer work. See [Share Links](Share-Links) for the current, supported query parameters.

For networks that block or heavily throttle unrecognized UDP, use the **UoT (UDP-over-TCP)** transport instead — it carries the same fully-encrypted, unmodified OSTP datagrams over a plain TCP connection with a 2-byte length prefix, with no protocol mimicry. See [Protocol Design](Protocol-Design) and [Configuration](Configuration) (`transport.mode: "uot"`).

---

## What the server's `dns` block actually does today

The server still has a built-in DNS component (`dns.rs`), but it solves a different problem: it is a **resolver for already-tunneled clients**, not a transport that carries OSTP traffic itself.

```jsonc
{
  "mode": "server",
  "dns": {
    "enabled": true,
    "intercept_all_port53": false,
    "local_port": 50053,
    "doh_upstream": "https://cloudflare-dns.com/dns-query",
    "adblock_urls": ["https://raw.githubusercontent.com/StevenBlack/hosts/master/hosts"],
    "custom_domains": { "router.lan": "192.168.1.1" }
  }
}
```

- Listens on `local_port` (default `50053`) for plain DNS queries arriving **through the already-established tunnel** (a client points its `tun.dns` or system resolver at `<server_ip>:50053`).
- Answers `custom_domains` overrides directly, blocks anything matching `adblock_urls` hosts lists, and forwards everything else via DNS-over-HTTPS to `doh_upstream`.
- `intercept_all_port53: true` additionally catches and resolves *any* UDP traffic to port 53 that reaches the tunnel, even with the full resolver disabled — this exists purely to prevent DNS leaks, not to move OSTP payload.

This has no relationship to bypassing a firewall that blocks OSTP itself — for that, see UoT above.

---

[← Configuration](Configuration) | [Management API →](Management-API)
