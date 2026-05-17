# Configuration

![GitHub Release](https://img.shields.io/github/v/release/ospab/ostp?style=flat-square&color=blue)

[Russian / Русский](Configuration_ru)

OSTP (Ospab Stealth Transport Protocol) is configured via a single JSON configuration file, typically named `config.json`. The application detects its execution role (client or server) via the top-level `"mode"` key.

---

## Server Configuration

| Field | Type | Default | Description |
|---|---|---|---|
| `mode` | string | required | Must be `"server"` |
| `listen` | string | `"0.0.0.0:50000"` | Local address and UDP port to bind the server to |
| `access_keys` | string[] | required | List of valid secure access keys. The config is monitored for live hot-reloading |
| `turn_server` | string | `null` | Optional STUN/TURN server address to support UDP hole punching / NAT traversal |
| `debug` | bool | `false` | Enable verbose packet-level diagnostic logs |
| `log_level` | string | `"info"` | Logging level: `debug`, `info`, `warn`, `error` |
| `outbound` | object | `null` | Forwarding/routing rules to redirect server traffic to upstream proxies |

### Outbound Routing (Server Outbound)

By configuring the `outbound` block, the OSTP server can route all or specific parts of the traffic passing through it via an upstream proxy (e.g. SOCKS5, Tor).

| Field | Type | Description |
|---|---|---|
| `enabled` | bool | Enable/disable server-side upstream proxy routing |
| `protocol` | string | Upstream proxy protocol (e.g., `"socks5"`) |
| `address` | string | IP address or hostname of the upstream proxy |
| `port` | u16 | Port of the upstream proxy |
| `default_action` | string | Default routing action for unmatched requests: `"proxy"` (route everything through the proxy) or `"direct"` (bypass the proxy) |
| `rules` | array | List of routing rule objects |

### Outbound Rules

Each rule object in the `rules` array contains:

| Field | Type | Description |
|---|---|---|
| `domain_suffix` | string[] | Domains that trigger this rule (e.g., `[".onion"]`) |
| `ip_cidr` | string[] | IP subnets that trigger this rule (e.g., `["10.0.0.0/8"]`) |
| `action` | string | Override action when a match occurs: `"proxy"` or `"direct"` |

### Full Server Configuration Example

```json
{
  "mode": "server",
  "listen": "0.0.0.0:50000",
  "access_keys": [
    "c8a6fde902b4e23910cde882b7cf1612"
  ],
  "turn_server": "stun.l.google.com:19302",
  "log_level": "info",
  "debug": false,
  "outbound": {
    "enabled": true,
    "protocol": "socks5",
    "address": "127.0.0.1",
    "port": 9050,
    "default_action": "direct",
    "rules": [
      {
        "domain_suffix": [".onion"],
        "action": "proxy"
      }
    ]
  }
}
```

---

## Client Configuration

| Field | Type | Default | Description |
|---|---|---|---|
| `mode` | string | required | Must be `"client"` |
| `server` | string | required | Address of the remote OSTP server (`host:port`) |
| `access_key` | string | required | Access key matching one of the keys on the server |
| `socks5_bind` | string | `"127.0.0.1:1088"` | Local HTTP/SOCKS5 inbound proxy address |
| `debug` | bool | `false` | Enable verbose client debugging logs |
| `tun` | object | `null` | Virtual TUN tunnel configurations |
| `exclude` | object | `null` | Bypassing/exclusion lists for local routing |
| `mux` | object | `null` | Session multiplexing settings |

### TUN Configuration

| Field | Type | Description |
|---|---|---|
| `enable` | bool | Enable full-system virtual TUN mode |
| `wintun_path` | string | Path to custom `wintun.dll` on Windows |
| `ipv4_address` | string | IP address assigned to the virtual network adapter (e.g., `"10.1.0.2/24"`) |
| `dns` | string | Custom DNS server for virtual adapter |

### Exclusions

| Field | Type | Description |
|---|---|---|
| `domains` | string[] | Domain suffixes to bypass (e.g., `"google.com"`) |
| `ips` | string[] | IP addresses or CIDR subnets to bypass (e.g., `"192.168.0.0/16"`) |
| `processes` | string[] | OS process names to bypass in proxy mode (e.g., `"chrome.exe"`) |

### Multiplexing

| Field | Type | Description |
|---|---|---|
| `enabled` | bool | Distribute streams across multiple parallel OSTP sessions |
| `sessions` | int | Number of concurrent active OSTP sessions |

### Full Client Example

```json
{
  "mode": "client",
  "server": "example.com:50000",
  "access_key": "c8a6fde902b4e23910cde882b7cf1612",
  "socks5_bind": "127.0.0.1:1088",
  "debug": false,
  "tun": {
    "enable": true,
    "wintun_path": "./wintun.dll",
    "ipv4_address": "10.1.0.2/24",
    "dns": "1.1.1.1"
  },
  "exclude": {
    "domains": ["bank.com", "local.network"],
    "ips": ["192.168.0.0/16", "10.0.0.0/8"],
    "processes": ["steam.exe"]
  },
  "mux": {
    "enabled": false,
    "sessions": 1
  }
}
```

### TURN Relay (Optional Client-Side)

For clients operating behind highly restrictive firewalls blocking direct UDP:

| Field | Type | Description |
|---|---|---|
| `turn.enabled` | bool | Enable client-side TURN relay wrapper |
| `turn.server_addr` | string | TURN relay server IP/Host and port |
| `turn.username` | string | Authentication username for TURN |
| `turn.access_key` | string | Authentication key/password for TURN |

---

[← Installation](Installation) | [Protocol Design →](Protocol-Design)
