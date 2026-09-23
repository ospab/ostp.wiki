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
| `tls` | bool | `false` | Carry UoT inside TLS to the server's domain (implies `type=uot`). See [Domains & TLS](TLS-and-Domains). |
| `sni` | string | host | TLS server name, when it differs from the host in the link. |
| `insecure` | bool | `false` | Accept any server certificate. Testing only: anyone on the path could impersonate the server. |
| `path` | string | — | Secret HTTP-upgrade path, needed when nginx/apache/caddy fronts OSTP on 443 (implies `type=uot`). |
| `owndns` | bool | `false` | The server runs its own DNS resolver for tunneled clients. |
| `name` | string | — | Profile name shown by the apps. |

Booleans accept `1` or `true`; generators write `1` (`tun`/`owndns` keep `true`). Values are percent-encoded. Unknown parameters are ignored. Generators always write `type` first, then the others in the order above.

**Reference vectors**: the CLI/server (Rust) and Android (Dart) codecs parse these and write them back byte for byte; the desktop GUI parses them too but only keeps the fields its profiles have (not `tun`/`dns`/`owndns`, which are global settings there).

```
ostp://abc123@1.2.3.4:50000?type=udp
ostp://k1@vpn.example.com:443?type=uot&tls=1&sni=cdn.example.com&insecure=1&path=%2Fs3cr3t&tun=true&dns=1.1.1.1&owndns=true&name=My%20VPN
ostp://k@[2001:db8::1]:50000?type=udp
```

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
