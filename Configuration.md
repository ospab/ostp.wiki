# Configuration

[Русская версия](Configuration_ru)

OSTP reads one JSON file; `//` comments are allowed. `"mode"` says which of three shapes it is: `"server"`, `"client"` or `"relay"`.
The default path is `/etc/ostp/config.json` on Linux and `config.json` in the current folder on Windows; `--config` picks another file.

```bash
ostp init server       # write a commented template (also: client, relay)
ostp check             # validate the file and print a summary
ostp migrate --dry-run # show how an older file would be upgraded
```

You rarely need to edit the file by hand. `ostp setup`, `ostp cert`, `ostp sub`, `ostp panel` and `ostp dns` write their sections for you,
validate them, keep `config.json.bak` and restart the service. Absent sections and fields mean "default".

Common top-level fields: `mode`, `config_version` (6 in files written by 0.5.0; older files still run, see the end of this page), `log_level` (`error`, `warn`, `info`, `debug`, `trace`).

---

## Server

```jsonc
{
  "mode": "server",
  "config_version": 6,
  "listen": ["0.0.0.0:50000", "[::]:50000"],   // one address or a list; UDP and TCP on each
  "access_keys": [
    "0123456789abcdef0123456789abcdef",          // a bare key
    { "access_key": "fedcba...", "name": "alice", "limit_bytes": 10737418240,
      "max_devices": 3, "expires_at": 1798761599, "sub_id": "…" }
  ],
  "bind_ip": "203.0.113.10",                     // optional: source address for outgoing connections
  "debug": false,

  "outbound": { ... },       // optional upstream proxy and routing rules
  "api": { ... },            // web panel and REST API: use `ostp panel`
  "fallback": { ... },       // optional decoy for non-OSTP TCP
  "domain": "vpn.example.com",
  "tls": { ... },            // TLS on 443 and certificates: use `ostp cert`
  "subscription": { ... },   // subscription links: use `ostp sub`
  "dns": { ... },            // filtering DNS for clients: use `ostp dns`
  "protocol": { ... },       // server key for protocol v6 and legacy clients: use `ostp key`
  "server_info": { ... },    // what clients are told about the server: use `ostp manage server-info`
  "log": { "privacy": "normal" },  // see Log privacy below
  "warp": { ... },           // Cloudflare WARP as the exit: use `ostp warp`
  "overnet": { ... },        // the .ov zone through the server: use `ostp overnet`
  "local_access": false      // clients may reach the server's own services and private networks
}
```

| Field | Meaning |
|---|---|
| `listen` | Where OSTP listens. Every address takes both UDP and TCP (UoT, and TLS/HTTP upgrade when set up). With a web server in front, add `127.0.0.1:50000` for it; the order does not matter since 0.4.6-beta.5. |
| `access_keys` | Users. A bare string, or an object with `name` and optional `limit_bytes` (traffic cap), `max_devices` (device limit for the subscription), `expires_at` (Unix seconds, UTC; after it the key stops working and the client is told so inside the tunnel) and `sub_id` (random id of the subscription link). `ostp key gen` prints new keys (`--add` also writes them in); `ostp manage` adds and changes users (`--expires YYYY-MM-DD\|<N>d\|never`). |
| `bind_ip` | The source address the server uses for traffic it sends to the internet (multi-address servers). |
| `outbound` | See below. |
| `api` | `enabled`, `bind` (e.g. `127.0.0.1:9090`), `webpath`, `username`, `password_hash`, `token`. See [Management API](Management-API) and `ostp panel`. |
| `fallback` | `enabled`, `listen`, `target`: an extra TCP listener that hands anything that is not OSTP to `target` (a real website). |
| `domain`, `tls` | The server's domain for links, and TLS on 443. See [Domains & TLS](TLS-and-Domains). |
| `subscription` | `enabled`, `path`, `name`, `update_interval_hours`, `include`. Needs a domain with TLS. Managed with `ostp sub`. |
| `protocol` | `server_key` (the server's private X25519 key, never printed) and `accept_v5` (default `true`: a server with a key also accepts clients before 0.5.0; the transitional mode ends in 0.6). No key means v5 only. Managed with `ostp key`; see [Share Links](Share-Links#v5-or-v6). |
| `server_info` | `name`, `location`, `contact`, `about` (Markdown, up to 8 KiB). Sent to clients only inside the tunnel, on request; the apps show it in the "i" window. `ostp manage server-info`, the panel. |
| `log` | `privacy`, see below. |
| `warp`, `overnet` | Optional exits and zones, off by default: `ostp warp`, `ostp overnet`. |
| `local_access` | Off by default: clients reach only the internet, not the server's own services and private networks. Cloud metadata stays closed either way. |
| `dns` | The filtering resolver. Managed with `ostp dns`; see [Filtering DNS](Filtering-DNS). |

### Outbound: upstream proxy and rules

```jsonc
"outbound": {
  "enabled": true,
  "protocol": "socks5",             // "socks5" or "http"
  "address": "127.0.0.1",
  "port": 9050,
  "username": "", "password": "",   // SOCKS5 only, optional
  "default_action": "direct",       // "proxy", "direct" or "block"
  "rules": [
    { "domain_suffix": [".onion"], "action": "proxy" },
    { "ip_cidr": ["10.0.0.0/8"], "action": "block" },
    { "domain_suffix": [".example"], "action": "direct", "send_from": "203.0.113.11" }
  ]
}
```

Rules are checked in order; the first match decides. `send_from` sends that traffic from a specific local address. Rules can also be read
and replaced through the API (`/router/rules`).

---

## Client

```jsonc
{
  "mode": "client",
  "config_version": 6,
  "server": "vpn.example.com:443",
  "access_key": "0123456789abcdef0123456789abcdef",
  "socks5_bind": "127.0.0.1:1088",   // SOCKS5 and HTTP proxy on one port
  "server_pk": "<43 characters>",    // the server's public key (the link's pk): v6; without it v5
  "mtu": "auto",                     // or a number of bytes
  "debug": false,
  "log": { "privacy": "normal" },
  "send_hwid": false,                // send a device ID when fetching a subscription

  "carrier": {
    "mode": "uot",                   // "udp" (default) or "uot"
    "tls": true,                     // UoT inside TLS; needs a domain on the server
    "tls_sni": "",                   // empty: the host from "server"
    "tls_insecure": false,           // never in real use
    "ws_path": "/secret-path"        // when nginx/Apache/Caddy fronts OSTP
  },

  "tun": { "enable": false, "dns": "1.1.1.1", "kill_switch": false },
  "exclude": { "domains": ["example.ru"], "ips": ["192.168.0.0/16"], "processes": ["steam.exe"] },
  "mux": { "enabled": false, "sessions": 1 }
}
```

| Field | Meaning |
|---|---|
| `server` | `host:port`. With TLS, the host should be the domain: it is used for SNI and the `Host` header. |
| `access_key` | One of the server's keys. |
| `socks5_bind` | Local proxy address; SOCKS5 and HTTP CONNECT are told apart by the first byte. On Windows the system proxy points here in proxy mode. |
| `server_pk` | The server's public key. With it the profile speaks protocol v6 and checks the server; without it, v5. The client never switches between them. |
| `mtu` | `"auto"` (the default, also when absent) or a number of bytes. With `auto`, a v6 session over UDP finds the datagram size itself (1200 to 1452, RFC 8899 style probing); on UoT and TLS it uses a fixed size. A number is a fixed size, as before. |
| `log.privacy` | `strict`, `normal` or `debug`; see Log privacy below. |
| `send_hwid` | Off by default. When on, fetching a subscription sends a per-server hash of the device identifier, which a server needs to enforce `max_devices`. |
| `carrier.mode` | `udp` or `uot`. Use `uot` where unknown UDP is blocked or throttled. |
| `carrier.tls`, `tls_sni`, `tls_insecure`, `ws_path` | The TLS transport, see [Domains & TLS](TLS-and-Domains). |
| `carrier.ttl_desync`, `ttl_desync_ttl`, `ttl_desync_count`, `ttl_desync_auto` | UDP: decoy packets with a low TTL before the handshake, which die before the server but can confuse filtering on the way. Off by default. |
| `tun.enable` | Full-system VPN through a TUN adapter instead of the proxy. Needs administrator/root rights (the desktop apps use a helper). |
| `tun.dns`, `tun.kill_switch` | DNS for the TUN adapter; kill switch blocks traffic outside the tunnel while it is down. |
| `exclude` | Traffic that skips the tunnel: domain suffixes, IP ranges, and, on Windows and Linux, process names. Changes apply without reconnecting. |
| `mux` | Run several OSTP sessions in parallel. Not needed for many connections (one session already carries all of them); it only spreads load and loss. |

`carrier` is what new configs write; the old name `transport` is still read (if both exist, `carrier` wins field by field), but a client before 0.5.0 ignores `carrier` and falls back to UDP. Junk packets and TCP fragmentation of the handshake were removed in 0.4.7; `ostp migrate` drops their settings. `tun.stack` picks the TUN packet stack (`system` by default). On Windows `tun.kill_switch` has no effect; Linux and macOS have it.

Templates from `ostp init client` still contain `tun.wintun_path` and `tun.ipv4_address`; both are ignored, and `ostp migrate` removes them.

---

## Relay

A relay forwards clients' encrypted traffic to one target server without decrypting it. It holds no keys; the target server authenticates
the sessions. Useful when the target is not reachable directly.

```jsonc
{
  "mode": "relay",
  "config_version": 6,
  "listen": "0.0.0.0:50000",
  "upstream_tcp": "TARGET_SERVER:50000",
  "upstream_udp": "TARGET_SERVER:50000"
}
```

Clients use the relay's address and the target server's key. `upstream_api_url`, `upstream_api_token` and `sync_interval_secs` from old relay
configs are ignored; `ostp migrate` removes them.

---

## Log privacy

`log.privacy` (server, client and relay) decides what the log may say. `normal` (the default): no destinations (hosts, ports, SNI, DNS names, relay
targets) in any log, and on the server a client's address is cut to its /24 network (IPv6: /48). `strict`: the same, and a client's address becomes
a tag that changes every day and lives in memory only; the DNS query log is not kept. `debug`: everything, only on request; it never turns itself off.
`ostp log privacy [strict|normal|debug]` shows or sets it on the server. Without `log.privacy`, the old `"debug": true` still means `debug`.

## Config versions and `ostp migrate`

Files written by 0.5.0 carry `"config_version": 6` (0.4.6 wrote 2). Older ones (flat configs up to 0.4.5, and the 0.3.x modular client format with
`inbounds`/`outbounds`/`routing`) still run and print a note at start. `ostp migrate` upgrades them: it lists every added, removed and changed
setting, warns about unknown keys (typos, with a suggestion) without deleting them, and refuses files from a newer ostp. Steps since 0.4.6 add the `overnet` and `warp` sections (off), remove the junk and fragmentation settings, and keep the DNS takeover on servers whose
filter was on. Migration never
happens on its own. The rewritten file loses comments; the backup keeps them.

---

[← Installation](Installation) | [Domains & TLS →](TLS-and-Domains)
