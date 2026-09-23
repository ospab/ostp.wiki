# Configuration

![GitHub Release](https://img.shields.io/github/v/release/ospab/ostp?style=flat-square&color=blue)

[Russian / Русский](Configuration_ru)

OSTP is configured with a single flat `config.json` (comments with `//` are supported). The top-level `mode` field selects which of three shapes the rest of the file is: `"server"`, `"client"`, or `"relay"`. There is no `inbounds`/`outbounds`/`routing` structure — that belongs to an older, pre-0.4 configuration format and is no longer what the binary parses.

```bash
# Generate a template configuration file
./ostp init server
./ostp init client
./ostp init relay

# Validate a configuration without running
./ostp check --config config.json
```

---

## Server Configuration (`"mode": "server"`)

```jsonc
{
  "mode": "server",
  "config_version": 2,
  "listen": "0.0.0.0:50000",          // or ["0.0.0.0:50000", "[::]:50000"] for multiple listeners
  "access_keys": [
    "YOUR_SECRET_KEY",                 // bare string form
    { "access_key": "ANOTHER_KEY", "name": "alice", "limit_bytes": 10737418240 }
  ],
  "debug": false,

  "transport": { "mode": "udp", "tcp_fragmentation": false },

  "api": {
    "enabled": true,
    "bind": "127.0.0.1:9090",
    "token": "admin-token",            // static Bearer token
    "webpath": "",                     // optional URL prefix, e.g. a random secret path
    "username": "",                    // optional, enables password-login instead of/alongside the token
    "password_hash": ""
  },

  "fallback": {
    "enabled": false,
    "listen": "0.0.0.0:443",
    "target": "127.0.0.1:8080"         // where unauthenticated TCP probes get piped, e.g. a local nginx
  },

  "outbound": {
    "enabled": false,
    "protocol": "socks5",              // "socks5" or "http"
    "address": "127.0.0.1",
    "port": 9050,
    "default_action": "direct",        // "direct", "proxy", or "block"
    "rules": [
      { "domain_suffix": [".onion"], "action": "proxy" },
      { "ip_cidr": ["10.0.0.0/8"], "action": "block" }
    ]
  },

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

| Field | Type | Description |
|---|---|---|
| `listen` | string or array | UDP/UoT listen address(es). Bind multiple simultaneously by passing an array (e.g. dual-stack IPv4/IPv6). |
| `access_keys` | array | Each entry is either a bare key string, or `{access_key, name?, limit_bytes?}` for a named user with an optional traffic cap. At least one is required. |
| `transport` | object | `mode`: `"udp"` (default) or `"uot"` (UDP-over-TCP, see [Protocol Design](Protocol-Design)). `tcp_fragmentation`: split the first UoT handshake segment to break first-packet DPI inspection. |
| `api` | object | Optional Management API — see [Management API](Management-API). Omit or leave `enabled: false` to disable it entirely. |
| `fallback` | object | Optional decoy listener that pipes non-OSTP TCP probes through to a real backend so active scanning finds an ordinary website. |
| `outbound` | object | Optional egress chaining through an upstream SOCKS5/HTTP proxy, with per-rule (`domain_suffix`/`ip_cidr`/`protocol`) routing to `proxy`, `direct`, or `block`. |
| `domain`, `tls` | string, object | Optional domain for share links, and HTTPS on 443 with a Let's Encrypt certificate — set up with `ostp cert issue`, see [Domains & TLS](TLS-and-Domains). |
| `dns` | object | Optional built-in DNS resolver for already-tunneled clients (AdBlock filtering + DoH forwarding + custom overrides). This is **not** a DNS-tunneling transport — see [DNS Resolver / DNS Tunneling](DNS-Tunneling) for why. |

---

## Client Configuration (`"mode": "client"`)

```jsonc
{
  "mode": "client",
  "config_version": 2,
  "server": "YOUR_SERVER_IP:50000",
  "access_key": "YOUR_SECRET_KEY",
  "mtu": 1140,
  "socks5_bind": "127.0.0.1:1088",     // dual-protocol: SOCKS5 and HTTP CONNECT on the same port
  "debug": false,

  "transport": { "mode": "udp", "tcp_fragmentation": false },

  "tun": {
    "enable": false,
    "wintun_path": "./wintun.dll",     // Windows only
    "ipv4_address": "10.1.0.2/24",
    "dns": "1.1.1.1",
    "kill_switch": false
  },

  "exclude": {
    "domains": ["local.lan"],
    "ips": ["192.168.0.0/16"],
    "processes": ["steam.exe"]         // Windows only, matched by owning process of the TCP connection
  },

  "mux": { "enabled": false, "sessions": 1 }
}
```

| Field | Type | Description |
|---|---|---|
| `server` | string | Server's `host:port`. |
| `access_key` | string | Must match one of the server's `access_keys`. |
| `socks5_bind` | string | Local inbound proxy address. Speaks both SOCKS5 and HTTP CONNECT on the same port, auto-detected from the first byte. |
| `transport.mode` | string | `"udp"` (default) or `"uot"`. Networks that block or throttle unrecognized UDP should use `"uot"`. |
| `transport.tcp_fragmentation` | bool | UoT only — splits the handshake TCP segment into small delayed writes. Fine-tuning: `frag_chunk` (bytes, default 2), `frag_sleep` (ms, default 2), `junk_pc` (junk packet count range, default `[2, 5]`), `junk_ps` (junk packet size range, default `[100, 1000]`, capped at 1400). |
| `transport.tls`, `tls_sni`, `tls_insecure`, `ws_path` | bool, string, bool, string | UoT inside TLS to the server's domain; see [Domains & TLS](TLS-and-Domains). |
| `tun.enable` | bool | Full-system VPN mode via a virtual TUN adapter instead of the local proxy. Requires elevated privileges. |
| `exclude` | object | Direct-routing bypass: domain suffixes, CIDR ranges, and (Windows only) process names that skip the tunnel. Hot-reloadable without a reconnect. |
| `mux` | object | Session-level multiplexing — running more than one OSTP session in parallel. Distinct from the always-on per-flow multiplexing that already lets one session carry many proxied connections; see [Protocol Design](Protocol-Design). |

---

## Relay Configuration (`"mode": "relay"`)

A relay node forwards clients' already-encrypted traffic to one fixed target server, byte for byte, without ever decrypting it. It holds no keys and authenticates nothing: sessions are authenticated end to end by the target server, which drops anything that fails. It bounds how many sessions it keeps and how fast new ones are admitted, so it cannot be used as a resource sink.

```jsonc
{
  "mode": "relay",
  "config_version": 2,
  "listen": "0.0.0.0:50000",
  "upstream_tcp": "TARGET_SERVER_IP:50000",
  "upstream_udp": "TARGET_SERVER_IP:50000",
  "debug": false
}
```

Older relay configs may still carry `upstream_api_url`, `upstream_api_token` and `sync_interval_secs`; they are ignored, and `ostp migrate` removes them.

---

## CLI Helpers

```bash
./ostp                         # Uses config.json in the current directory
./ostp --config /path/to.json  # Custom config path
./ostp check                   # Validate config without running
./ostp gk                      # Generate a new access key
./ostp links                   # Print client share links from a server config
./ostp migrate --dry-run       # Show how an old config would be upgraded
./ostp migrate                 # Upgrade it (the original is kept as config.json.bak)
./ostp cert issue              # Domain, HTTPS and a Let's Encrypt certificate
```

### Config schema version

Configs written by ostp 0.4.6+ carry `"config_version": 2`. Older files (flat configs up to 0.4.5, and the 0.3.x modular client format) run fine but print a note at start; `ostp migrate` upgrades them step by step:

- 0.3.x modular client (`inbounds`/`outbounds`/`routing`) becomes the flat format, keeping the default server and turning `direct` rules into exclusions; every dropped server or rule is listed.
- settings of removed features are dropped with the reason (`transport.wss`, `transport.stealth_sni`, `tun.wintun_path`, `tun.ipv4_address`; the relay's old `upstream_api_*` / `sync_interval_secs`).
- nothing is invented: sections you did not write stay absent (absent means default).

It prints every added, removed and changed setting, and warns about keys the schema does not know (typos such as `tranport`, with a suggestion) without deleting them. A config from a newer ostp is refused. Running it again on a migrated config changes nothing. Comments are not kept in the rewritten file; the backup has them.

See the [full CLI reference in the README](https://github.com/ospab/ostp#cli-reference) for every subcommand.

---

[← Installation](Installation) | [Management API →](Management-API)
