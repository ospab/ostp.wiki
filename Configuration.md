# Configuration

![GitHub Release](https://img.shields.io/github/v/release/ospab/ostp?style=flat-square&color=blue)

[Russian / Русский](Configuration_ru)

OSTP is configured via a single JSON file (supports `//` comments). The `"mode"` field determines whether it runs as a server or client.

```bash
# Generate a default config with a random access key:
./ostp --init server   # VPS
./ostp --init client   # Local machine

# Validate without running:
./ostp --check
```

---

## Server Configuration

### Core Settings

| Field | Type | Default | Description |
|---|---|---|---|
| `mode` | string | required | Must be `"server"` |
| `listen` | string \| string[] | `"0.0.0.0:50000"` | UDP bind address(es). Supports single string or array for multi-listener |
| `access_keys` | string[] | required | Valid access keys. Hot-reloaded every 5 seconds |
| `turn_server` | string | `null` | STUN/TURN server for NAT traversal |
| `debug` | bool | `false` | Verbose packet-level logging |

### Management API

| Field | Type | Default | Description |
|---|---|---|---|
| `api.enabled` | bool | `false` | Enable the REST Management API |
| `api.bind` | string | `"127.0.0.1:9090"` | API listen address |
| `api.token` | string | `""` | Bearer token for authentication |

See **[Management API](Management-API)** for full endpoint reference.

### Outbound Routing

Route server traffic through an upstream proxy (SOCKS5, HTTP CONNECT).

| Field | Type | Description |
|---|---|---|
| `outbound.enabled` | bool | Enable upstream proxy |
| `outbound.protocol` | string | `"socks5"` or `"http"` |
| `outbound.address` | string | Proxy address |
| `outbound.port` | u16 | Proxy port |
| `outbound.default_action` | string | `"proxy"` or `"direct"` |
| `outbound.rules` | array | Routing rules (see below) |

#### Routing Rules

| Field | Type | Description |
|---|---|---|
| `domain_suffix` | string[] | Domains matching this suffix (e.g., `[".onion"]`) |
| `ip_cidr` | string[] | IP subnets (e.g., `["10.0.0.0/8"]`) |
| `action` | string | `"proxy"` or `"direct"` |

### Fallback Server (Anti-DPI)

Proxy unrecognized TCP connections to a web server, making OSTP look like a regular website during active probing.

| Field | Type | Default | Description |
|---|---|---|---|
| `fallback.enabled` | bool | `false` | Enable TCP fallback proxy |
| `fallback.listen` | string | `"0.0.0.0:443"` | TCP listen address |
| `fallback.target` | string | `"127.0.0.1:8080"` | Target web server (nginx, caddy) |

### Full Server Example

```jsonc
{
  "mode": "server",
  // Single address or array: ["0.0.0.0:50000", "[::]:50000"]
  "listen": "0.0.0.0:50000",
  "access_keys": [
    "c8a6fde902b4e23910cde882b7cf1612"
  ],

  // Management REST API
  "api": {
    "enabled": true,
    "bind": "127.0.0.1:9090",
    "token": "your-secret-token"
  },

  // Upstream proxy routing
  "outbound": {
    "enabled": false,
    "protocol": "socks5",
    "address": "127.0.0.1",
    "port": 9050,
    "default_action": "direct",
    "rules": [
      { "domain_suffix": [".onion"], "action": "proxy" }
    ]
  },

  // TCP fallback for anti-DPI camouflage
  "fallback": {
    "enabled": false,
    "listen": "0.0.0.0:443",
    "target": "127.0.0.1:8080"
  },

  "debug": false
}
```

---

## Client Configuration

### Core Settings

| Field | Type | Default | Description |
|---|---|---|---|
| `mode` | string | required | Must be `"client"` |
| `server` | string | required | Remote OSTP server (`host:port`) |
| `access_key` | string | required | Access key matching a server key |
| `socks5_bind` | string | `"127.0.0.1:1088"` | Local SOCKS5/HTTP proxy address |
| `debug` | bool | `false` | Verbose client logging |

### TUN Mode (Full-System VPN)

| Field | Type | Description |
|---|---|---|
| `tun.enable` | bool | Enable TUN virtual adapter |
| `tun.wintun_path` | string | Path to `wintun.dll` (Windows only) |
| `tun.ipv4_address` | string | IP for the virtual adapter (e.g., `"10.1.0.2/24"`) |
| `tun.dns` | string | DNS server for the tunnel |

### Exclusions

| Field | Type | Description |
|---|---|---|
| `exclude.domains` | string[] | Domain suffixes to bypass |
| `exclude.ips` | string[] | IP/CIDR subnets to bypass |
| `exclude.processes` | string[] | Process names to bypass (Windows) |

### Multiplexing

| Field | Type | Description |
|---|---|---|
| `mux.enabled` | bool | Distribute streams across multiple sessions |
| `mux.sessions` | int | Number of parallel OSTP sessions |

### xHTTP Stealth (UoT) & XTLS-Reality

Bypass DPI whitelists by wrapping UDP traffic in an obfuscated TCP/TLS stream that looks like standard HTTP/1.1 traffic to the specified SNI, or use XTLS-Reality to masquerade the server as a legitimate TLS endpoint.

| Field | Type | Description |
|---|---|---|
| `transport.mode` | string | `"udp"` (default) or `"uot"` (UDP-over-TCP stealth) |
| `transport.stealth_sni` | string | Whitelisted SNI domain (see recommendations below) |
| `transport.stealth_port` | u16 | Target port (usually `443` or `80`) |
| `reality.enabled` | bool | Enable XTLS-Reality |
| `reality.pbk` | string | Reality public key |
| `reality.sid` | string | Reality short ID |

#### Recommended SNIs for highly censored regions (e.g. RU/CN/IR)
Instead of common domains, try these robust endpoints that DPI systems are hesitant to block:
- **Government / Municipal:** `gosuslugi.ru`, `nalog.gov.ru`, `mos.ru`
- **Banking / Finance:** `sberbank.ru`, `api.sberbank.ru`, `tinkoff.ru`
- **System Updates / Telemetry:** `update.googleapis.com`, `telemetry.microsoft.com`
- **Static CDNs:** `yastatic.net`, `mc.yandex.ru`, `st.mycdn.me`, `sso.passport.yandex.ru`
- **Portals:** `vk.com`, `mail.ru`, `ya.ru`

### Full Client Example

```jsonc
{
  "mode": "client",
  "server": "example.com:50000",
  "access_key": "c8a6fde902b4e23910cde882b7cf1612",
  "socks5_bind": "127.0.0.1:1088",

  "tun": {
    "enable": true,
    "dns": "1.1.1.1"
  },

  "exclude": {
    "domains": ["bank.com"],
    "ips": ["192.168.0.0/16"],
    "processes": ["steam.exe"]
  },

  "mux": {
    "enabled": false,
    "sessions": 2
  },

  "transport": {
    "mode": "uot",
    "stealth_sni": "sberbank.ru",
    "stealth_port": 443
  },

  "reality": {
    "enabled": false,
    "pbk": "",
    "sid": ""
  },

  "debug": false
}
```

---

## Environment Variables

| Variable | Description |
|---|---|
| `RUST_LOG` | Logging filter (e.g., `RUST_LOG=ostp_server=debug`) |

---

[← Installation](Installation) | [Management API →](Management-API)
