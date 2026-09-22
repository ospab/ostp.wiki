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
| `dns` | object | Optional built-in DNS resolver for already-tunneled clients (AdBlock filtering + DoH forwarding + custom overrides). This is **not** a DNS-tunneling transport — see [DNS Resolver / DNS Tunneling](DNS-Tunneling) for why. |

---

## Client Configuration (`"mode": "client"`)

```jsonc
{
  "mode": "client",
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
| `transport.tcp_fragmentation` | bool | UoT only — splits the handshake TCP segment into small delayed writes. The finer-grained junk/fragmentation knobs (`junk_pc`, `junk_ps`, `frag_chunk`, `frag_sleep` — see [Protocol Design](Protocol-Design)) are currently fixed internally (2–5 junk packets of 100–1000 bytes, 2-byte chunks with 2ms delays) rather than read from `config.json` by the CLI's own client path. |
| `tun.enable` | bool | Full-system VPN mode via a virtual TUN adapter instead of the local proxy. Requires elevated privileges. |
| `exclude` | object | Direct-routing bypass: domain suffixes, CIDR ranges, and (Windows only) process names that skip the tunnel. Hot-reloadable without a reconnect. |
| `mux` | object | Session-level multiplexing — running more than one OSTP session in parallel. Distinct from the always-on per-flow multiplexing that already lets one session carry many proxied connections; see [Protocol Design](Protocol-Design). |

---

## Relay Configuration (`"mode": "relay"`)

A relay node authenticates clients against a target server's access-key list (synced periodically over that server's Management API) and blindly forwards their already-encrypted traffic on, without ever decrypting it — see [`server.md`](https://github.com/ospab/ostp/blob/master/docs/en/server.md) for the federation model.

```jsonc
{
  "mode": "relay",
  "listen": "0.0.0.0:50000",
  "upstream_tcp": "TARGET_SERVER_IP:50000",
  "upstream_udp": "TARGET_SERVER_IP:50000",
  "upstream_api_url": "http://TARGET_SERVER_IP:9090",
  "upstream_api_token": "YOUR_API_TOKEN_HERE",
  "sync_interval_secs": 30,
  "debug": false
}
```

`upstream_api_token` must match the target server's `api.token`. `upstream_api_url` must be reachable from the relay (an SSH tunnel works if the target's API is bound to `127.0.0.1`).

---

## CLI Helpers

```bash
./ostp                         # Uses config.json in the current directory
./ostp --config /path/to.json  # Custom config path
./ostp check                   # Validate config without running
./ostp gk                      # Generate a new access key
./ostp links                   # Print client share links from a server config
./ostp migrate                 # Force-migrate a config file to the current schema
```

See the [full CLI reference in the README](https://github.com/ospab/ostp#cli-reference) for every subcommand.

---

[← Installation](Installation) | [Management API →](Management-API)
