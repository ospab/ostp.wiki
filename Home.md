# OSTP — Ospab Stealth Transport Protocol

[Русская версия](Home_ru)

OSTP is an encrypted tunnel for networks with active traffic filtering (DPI). A client on a computer or phone sends its traffic through your own
server. Everything is in one repository: the protocol, the server, the `ostp` command-line tool, the desktop app and the Android app.

This wiki is the short, practical guide. The detailed reference lives in the repository's [`docs/`](https://github.com/ospab/ostp/tree/alpha/docs)
and is the source of truth when the two disagree.

## Pages

| Page | What is in it |
|---|---|
| [Installation](Installation) | Install scripts, apps, where files go |
| [Configuration](Configuration) | Every section of the server, client and relay config |
| [Domains & TLS](TLS-and-Domains) | TLS on 443 with a real certificate, with or without nginx/Apache/Caddy |
| [Share Links](Share-Links) | The `ostp://` link format |
| [Filtering DNS](Filtering-DNS) | The server's DNS resolver for connected clients |
| [Management API](Management-API) | The web panel's REST API, for scripts and your own tools |
| [Protocol Design](Protocol-Design) | How the protocol works and what it does and does not hide |
| [Desktop & Android apps](GUI-Client) | The apps, their modes and common problems |
| [Building from Source](Building-from-Source) | Building the binary, the apps, other platforms |
| [FAQ](FAQ) | Common questions, including honest ones |

## Carriers

OSTP is the transport protocol; a carrier is what lies under it. The client's carrier is your choice, and it never switches by itself.

| Carrier | On the wire | When to use it |
|---|---|---|
| UDP | Datagrams of random-looking bytes, OSTP's own reliability | Networks that do not touch unknown UDP; fastest |
| UoT | The same packets in a plain TCP connection, length-prefixed | Networks that block or throttle unknown UDP |
| TLS | UoT inside real TLS with a real certificate on your domain, port 443 | Networks with heavy filtering; looks like HTTPS to a website |

## Version

This wiki describes 0.5.0 (so far only as alpha and beta builds). 0.5.0 adds protocol v6: the server has a key (`pk` in links) that the client checks, streams are independent, and the datagram size is found automatically. 0.4.x clients and servers keep working: a server with a key accepts v5 clients while `protocol.accept_v5` is on, and a link without `pk` is a v5 profile. See [Share Links](Share-Links#v5-or-v6) and [Protocol Design](Protocol-Design).

## Status and limitations

Read this before relying on OSTP:

- It is a young project run by one person. Releases come often; betas can break things. Pin a version with `ostp update -v X` if you
  need stability, and read the [changelog](https://github.com/ospab/ostp/blob/alpha/CHANGELOG.md) (`ostp changelog`) before updating.
- "Looks like random data" is not the same as "invisible". UDP and UoT traffic has no fixed bytes, but a filter can treat any unidentified
  high-entropy traffic as suspicious, and traffic volume and timing still show that a tunnel is in use. Where filtering is heavy, use the TLS
  transport. See [Protocol Design](Protocol-Design#what-it-does-not-hide).
- A blocked server IP stays blocked. Filtering systems block by IP and port once they classify traffic; the fix is a new address, not a
  setting. Keep services from your own country out of the tunnel (exclusions), so they do not see and report your server's address.
- Not compatible with Xray, sing-box, WireGuard or anything else: an OSTP server serves OSTP clients only.
- Platform gaps: process exclusions work on Windows and Linux (not on Android, which has per-app routing); the macOS desktop app has proxy mode only (the CLI can run TUN on macOS as root).

## Install in one line

```bash
# Linux, as root: server or CLI client
bash <(curl -Ls https://raw.githubusercontent.com/ospab/ostp/master/scripts/install.sh)
```

```powershell
# Windows, PowerShell as Administrator: CLI
irm https://raw.githubusercontent.com/ospab/ostp/master/scripts/install.ps1 | iex
```

Apps and prebuilt binaries: [Releases](https://github.com/ospab/ostp/releases). Details: [Installation](Installation).

## License

GNU Affero General Public License v3.0 (AGPL-3.0), see [LICENSE](https://github.com/ospab/ostp/blob/master/LICENSE).
