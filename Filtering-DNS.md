# Filtering DNS

[Русская версия](Filtering-DNS_ru)

The server has a filtering DNS resolver for connected clients (the `ostp-dns` crate), similar to AdGuard Home: block lists, your own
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

By default the filter answers only queries sent to the server's own address, `10.1.0.1`: a client uses it by setting that address as its DNS
server (the apps offer this on the first connection to a server whose link has `owndns=true`). Every other resolver the client asks is left
alone. To take over all DNS, the operator turns on `ostp dns takeover on`; links and subscriptions then carry `dnsall=true`, so the apps say so
before the first connection. Only with takeover on are plain DNS to any address answered by the server, DNS over TCP redirected, and DoT/DoQ and
encrypted DNS to well-known public resolvers refused (`ostp dns doh-bypass on|off`), so apps fall back to the filtered DNS.
`ostp dns mode` sets what a blocked name gets (`nxdomain`, `null_ip` or `refused`).

The server also answers empty to AAAA queries when it has no IPv6 route, so apps do not try addresses it cannot reach. With `log.privacy`
`strict` the DNS query log is not kept (only totals), and in `normal` it keeps a client's network, not its address; see [Configuration](Configuration#log-privacy).
The panel has a DNS page with statistics, the query log and every setting.

Full reference: [Built-in DNS in docs/en/server.md](https://github.com/ospab/ostp/blob/alpha/docs/en/server.md#built-in-dns-ostp-dns).

Limits: it filters by name only, so an app that connects by IP address or brings its own encrypted DNS to a resolver the list does not
know is not filtered. Regex rules and unknown adblock modifiers are skipped (counted in `ostp dns status`).

---

[← Share Links](Share-Links) | [Management API →](Management-API)
