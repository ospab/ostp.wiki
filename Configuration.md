  # Configuration

![GitHub Release](https://img.shields.io/github/v/release/ospab/ostp?style=flat-square&color=blue)

[Russian / Русский](Configuration_ru)

## Server Configuration

| Field | Type | Default | Description |
|---|---|---|---|
| `mode` | string | required | Must be `"server"` |
| `listen` | string | `"0.0.0.0:50000"` | Listen address and port |
| `access_keys` | string[] | required | List of access keys for client authentication |
| `log_level` | string | `"info"` | Logging level: `debug`, `info`, `warn`, `error` |

### Example

```json
{
  "mode": "server",
  "listen": "0.0.0.0:50000",
  "access_keys": [
    "key-for-user-1",
    "key-for-user-2"
  ],
  "log_level": "info"
}
```

## Client Configuration

| Field | Type | Default | Description |
|---|---|---|---|
| `mode` | string | required | Must be `"client"` |
| `server` | string | required | Server address (`host:port`) |
| `access_key` | string | required | Access key matching server config |
| `socks5_bind` | string | `"127.0.0.1:1088"` | Local HTTP/SOCKS5 proxy address |
| `debug` | bool | `false` | Enable verbose logging |
| `tun` | object | `null` | TUN tunnel configuration |
| `exclude` | object | `null` | Traffic exclusion rules |
| `mux` | object | `null` | Multiplexing configuration |

### TUN Configuration

| Field | Type | Description |
|---|---|---|
| `enable` | bool | Enable TUN tunnel mode (routes all traffic) |
| `dns` | string | Custom DNS server for the tunnel interface |

### Exclusions

| Field | Type | Description |
|---|---|---|
| `domains` | string[] | Domain suffixes to bypass (e.g., `"google.com"`) |
| `ips` | string[] | IP addresses or CIDR ranges to bypass (e.g., `"192.168.0.0/16"`) |
| `processes` | string[] | Process names to bypass in proxy mode (e.g., `"chrome.exe"`) |

### Multiplexing

| Field | Type | Description |
|---|---|---|
| `enabled` | bool | Enable session multiplexing |
| `sessions` | int | Number of concurrent OSTP sessions |

### Full Client Example

```json
{
  "mode": "client",
  "server": "example.com:50000",
  "access_key": "my-secret-key",
  "socks5_bind": "127.0.0.1:1088",
  "debug": false,
  "tun": {
    "enable": true,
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

### TURN Relay (Optional)

For networks that block direct UDP:

| Field | Type | Description |
|---|---|---|
| `turn.enabled` | bool | Enable TURN relay |
| `turn.server_addr` | string | TURN server address |
| `turn.username` | string | TURN username |
| `turn.access_key` | string | TURN password |

---

[← Installation](Installation) | [Protocol Design →](Protocol-Design)
