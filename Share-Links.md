# Share Links

[Русская версия](Share-Links_ru)

An `ostp://` link carries everything a client needs to connect: the key, the server and the transport settings.

```
ostp://ACCESS_KEY@HOST:PORT?type=uot&tls=1&path=%2Fsecret&name=My%20VPN
```

Where links come from: `ostp links` (and `ostp links qr`) on the server, the panel, `GET /users/{key}/share` in the
[Management API](Management-API), and subscriptions (`ostp sub`), which hand the apps a list of such links and keep it up to date
(see [Domains & TLS](TLS-and-Domains#subscriptions)).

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
| `dnsall` | off | The server answers every DNS query of its clients and refuses encrypted DNS (`ostp dns takeover on`); the apps say so before the first connection |
| `pk` | — | The server's public key, 43 characters of base64url. Its presence makes the profile protocol v6 |
| `name` | — | Profile name shown in the apps |

Booleans accept `1`, `true` or `yes`. `type=` names the carrier (what lies under OSTP). Values are percent-encoded; unknown parameters are ignored. The host can be a name, an IPv4 address or an
IPv6 address in brackets. The Rust (CLI, server) and Dart (Android) codecs read and write the same links byte for byte; the desktop app reads
them but keeps `tun`, `dns` and `owndns` as its own global settings. Both apps keep `pk` and `dnsall`.

## v5 or v6

The link decides, not the client. A link with `pk` is a v6 profile: the client runs the Noise `NKpsk0` handshake and checks the server against
that key, so a different server cannot pose as yours. A link without `pk` is a v5 profile, the 0.4.x handshake, which does not verify the
server. The client never switches between them by itself. A damaged `pk` is an error, not a silent v5 profile.

A server has a key after `ostp key server new` (new installs create it); `ostp key server` prints the public half, and `ostp links` and
subscriptions include it as `pk`. While `protocol.accept_v5` is on (the default; `ostp key legacy on|off`), a server with a key accepts v5 clients
too. Replacing the server key (`ostp key server new --yes`) makes every link and subscription issued so far stop working. The apps warn about
a profile without `pk` and, when a subscription refresh brings a different `pk`, keep the old profile and ask. See
[Protocol Design](Protocol-Design).

```
ostp://abc123@1.2.3.4:50000?type=udp
ostp://k1@vpn.example.com:443?type=uot&tls=1&path=%2Fs3cr3t&owndns=true&name=Home
ostp://k@[2001:db8::1]:50000?type=udp
ostp://k@vpn.example.com:443?type=uot&tls=1&pk=<43 characters>   # v6
```

## Using a link

Paste it into the desktop or Android app, or:

```bash
ostp connect "ostp://..."   # run with this link, without touching the config
ostp import  "ostp://..."   # write it into the client config
ostp import  "https://vpn.example.com/sub/<token>"   # import a subscription
```

Keep the link in quotes: the shell would otherwise cut it at `&` or `?`.

A link is a credential. Anyone who has it can use your server under that key. Share it privately, and remove a user's key (panel,
API) when they should lose access.

---

[← Domains & TLS](TLS-and-Domains) | [Filtering DNS →](Filtering-DNS)
