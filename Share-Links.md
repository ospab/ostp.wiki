# Share Links

[Russian / Русский](Share-Links_ru)

OSTP supports sharing a client configuration via a single `ostp://` URI. These can be imported into the CLI directly, or fetched per-user from a server's [Management API](Management-API) subscription endpoint.

## Format

```
ostp://ACCESS_KEY@HOST:PORT/?query_parameters
```

### Base Components

| Component | Required | Description |
|---|---|---|
| `ACCESS_KEY` | Yes | The access key, as the URL's userinfo segment. |
| `HOST` | Yes | Server hostname or IP. |
| `PORT` | Yes | Server port. |

### Query Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| `type` | string | `udp` | Transport mode: `udp` or `uot` (UDP-over-TCP — see [Protocol Design](Protocol-Design)). |
| `tun` | bool | `false` | Enable TUN (full-system VPN) mode instead of the local SOCKS5/HTTP proxy. |
| `dns` | string | `null` | DNS server the TUN adapter should use (e.g. `1.1.1.1`). Only meaningful with `tun=true`. |

## Examples

**1. Basic UDP connection**
```
ostp://abc123456789@example.com:50000
```

**2. UDP-over-TCP with TUN mode and a custom DNS server**
```
ostp://abc123456789@example.com:50000/?type=uot&tun=true&dns=1.1.1.1
```

> [!WARNING]
> Always wrap the `ostp://...` link in quotes (`"`) on the command line so your shell doesn't misinterpret `&` or `?`.

## Using a Share Link

```bash
# Run directly from a link, without writing a config file first:
ostp connect "ostp://ACCESS_KEY@server.com:50000?type=uot&tun=true"

# Or save it into config.json for repeated use:
ostp import "ostp://ACCESS_KEY@server.com:50000"
```

## Client Import

The OSTP GUI and CLI support importing share links:

- **GUI**: Paste into the import field on the Settings screen.
- **CLI**: `ostp import "ostp://key@host:port/..."`
- **Instant Launch**: `ostp connect "ostp://key@host:port/..."` (Creates a temporary config and runs it).

A server operator can hand out per-user links without generating them by hand — `GET /panel/api/subscribe/{access_key}` on the [Management API](Management-API) returns one directly (`Accept: text/plain`), or a full client `config.json` body (`Accept: application/json`).

---

[← Protocol Design](Protocol-Design) | [GUI Client →](GUI-Client)
