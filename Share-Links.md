# Share Links

[Русская версия](Share-Links_ru)

An `ostp://` link carries everything a client needs to connect: the key, the server and the transport settings.

```
ostp://ACCESS_KEY@HOST:PORT?type=uot&tls=1&path=%2Fsecret&name=My%20VPN
```

Where links come from: `ostp links` (and `ostp links qr`) on the server, the panel, `GET /users/{key}/share` in the
[Management API](Management-API), and subscriptions (`ostp sub`), which hand the apps a list of such links and keep it up to date.

## Parameters

| Parameter | Default | Meaning |
|---|---|---|
| `type` | `udp` | `udp` or `uot` (`tcp` and `http` are read as `uot`) |
| `tls` | off | UoT inside TLS; forces `type=uot` |
| `sni` | the host | TLS server name, when it differs from the host in the link |
| `insecure` | off | Accept any certificate. For testing only: anyone on the path can pose as the server |
| `path` | — | Secret HTTP-upgrade path when a web server fronts OSTP; forces `type=uot` |
| `tun` | off | Start in TUN (full-system) mode instead of the proxy |
| `dns` | — | DNS for the TUN adapter |
| `owndns` | off | The server runs the filtering DNS; the apps use it |
| `name` | — | Profile name shown in the apps |

Booleans accept `1`, `true` or `yes`. Values are percent-encoded; unknown parameters are ignored. The host can be a name, an IPv4 address or an
IPv6 address in brackets. The Rust (CLI, server) and Dart (Android) codecs read and write the same links byte for byte; the desktop app reads
them but keeps `tun`, `dns` and `owndns` as its own global settings.

```
ostp://abc123@1.2.3.4:50000?type=udp
ostp://k1@vpn.example.com:443?type=uot&tls=1&path=%2Fs3cr3t&owndns=true&name=Home
ostp://k@[2001:db8::1]:50000?type=udp
```

## Using a link

Paste it into the desktop or Android app, or:

```bash
ostp connect "ostp://..."   # run with this link, without touching the config
ostp import  "ostp://..."   # write it into the client config
ostp import  "https://vpn.example.com/sub/<token>"   # import a subscription
```

Keep the link in quotes: the shell would otherwise cut it at `&` or `?`.

**A link is a credential.** Anyone who has it can use your server under that key. Share it privately, and remove a user's key (panel,
API) when they should lose access.

---

[← Domains & TLS](TLS-and-Domains) | [Filtering DNS →](DNS-Tunneling)
