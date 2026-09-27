# Filtering DNS

[Русская версия](DNS-Tunneling_ru)

> This page's address says "DNS tunneling" for old links. OSTP has **no DNS tunnel**: a `dnstt`-based transport existed in old versions and
> was removed. `ostp://...?type=dns` links do not work. For networks that block UDP, use the UoT or TLS transport.

The server has a filtering DNS resolver for **connected clients** (the `ostp-dns` crate), similar to AdGuard Home: block lists, your own
rules, local names, safe search. It does not carry OSTP traffic and is not reachable from outside the tunnel.

```bash
ostp dns enable                          # on, with the AdGuard DNS filter list
ostp dns status                          # what is on, lists, rules, upstreams
ostp dns list presets                    # adguard, adaway, stevenblack, oisd-small, hagezi-light
ostp dns list add oisd-small
ostp dns block tracker.example.com
ostp dns allow cdn.example.com
ostp dns rewrite add panel.ostp 10.1.0.1 # a name for the panel inside the tunnel
ostp dns service block tiktok
ostp dns safesearch on
ostp dns upstream add tls://dns.quad9.net
ostp dns test ads.example.com            # which rule decides a name
ostp dns disable [--intercept-only]
```

With filtering on, every way a client resolves names goes through it: plain DNS to any address is answered by the server, DNS over TCP is
redirected, and DoT/DoQ and encrypted DNS to well-known public resolvers are refused (`doh-bypass`), so apps fall back to the filtered DNS.
The panel has a DNS page with statistics, the query log and every setting.

Full reference: [Built-in DNS in docs/en/server.md](https://github.com/ospab/ostp/blob/alpha/docs/en/server.md#built-in-dns-ostp-dns).

**Limits:** it filters by name only, so an app that connects by IP address or brings its own encrypted DNS to a resolver the list does not
know is not filtered. Regex rules and unknown adblock modifiers are skipped (counted in `ostp dns status`).

---

[← Share Links](Share-Links) | [Management API →](Management-API)
