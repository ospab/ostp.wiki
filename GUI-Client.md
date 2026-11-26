# Desktop & Android apps

[Русская версия](GUI-Client_ru)

Both apps use the same Rust client as the `ostp` command, so connections behave the same everywhere. Downloads: [Installation](Installation#desktop-and-android-apps).

## Desktop (Windows, Linux, macOS)

Built with Tauri, interface in English and Russian.

- **Profiles** from `ostp://` links (paste, or scan a QR code shown by the server) and from **subscriptions**, which the app refreshes and
  groups under their subscription.
- **Two modes.** *Proxy*: a local SOCKS5/HTTP proxy, set as the system proxy on Windows. *TUN*: every app's traffic, through a virtual
  adapter; runs in `ostpd`, a privileged helper process (Windows and Linux). On Windows the installer registers the helper, so the
  app itself does not need to be started as Administrator.
- **Exclusions**: domains, IP ranges and, on Windows and Linux, processes that bypass the tunnel.
- **Network check**: the network prober tries every transport against your server and looks for filtering on the path.
- **Profile list**: profiles are grouped under their subscription (profiles added by hand have their own group); groups fold and remember it, and
  a search field appears for long lists. A subscription shows until when its key is valid ("N days left" in the last week, "expired"); profiles of an
  expired subscription are marked unavailable.
- **Server information**: an "i" on each subscription opens what its server tells about itself: the operator's own words (name, location,
  contact, a Markdown text, shown in a safe subset with links opened only after confirmation), what the server reports (version, carriers, log
  privacy, IPv6, DNS filtering) and the key's traffic, limit, expiry and device limit. It arrives while connected and the last copy is kept, so it
  opens offline. It needs a server of 0.5.0-beta.1 or newer; the window says so when there is nothing.
- **Trust warnings**: a profile whose link has no `pk` (protocol v5) is marked: the server is not verified, and anyone with the key can pose
  as it. Connecting is not blocked. When a subscription refresh brings a different `pk`, or none, the old profile is kept and the subscription
  card asks whether to accept the new key; a `pk` that appears where there was none is taken without asking. This is how SSH treats a changed host key.
- **Server management over SSH**: add a server by its SSH address and the app installs or updates OSTP there and runs `ostp manage`: tabs for
  Status, Users (add, change name, traffic limit, device limit and expiry, copy links, revoke, see devices), Connection, DNS and Management. Changes that restart the service ask first. The panel password goes over the SSH channel, not on a command
  line.
- **DNS notice**: on the first connection to a server that filters DNS (`owndns` or `dnsall` in the link) the app asks whether to use the
  operator's DNS, a public DNS, or keep its own settings.
- **Device ID** for subscriptions that limit devices: off by default (*Send a device ID to subscriptions*); the app asks "Send and retry" when a server needs it.
- **TLS profile options**, update check ("Update now" checks the download against GitHub's SHA-256), the connection log, the log privacy setting.
- The client reconnects on its own on the same carrier after a lost path; it never changes carrier by itself, that is your choice in the profile.
- Kill switch: Linux and macOS; on Windows it is not offered.

macOS: proxy mode only; there is no TUN helper for macOS yet.

**The log** is `ostp.log` next to the app. It keeps the current connection and the previous one; attach it (without keys) to bug reports.

### Common problems

| Symptom | Cause and fix |
|---|---|
| "certificate not valid for name <IP>" or "HTTP 200 OK (not an OSTP upgrade answer)" with TLS | Before 0.4.6-beta.5 the app sent the IP instead of the domain. Update, or set the TLS server name (`tls_sni`) to your domain. |
| Subscription refresh fails with HTTP 500 | The web server in front of OSTP ran out of connections, often because of clients before 0.4.6-beta.5 leaving TLS connections open. Restart the web server and update the clients. |
| "Handshake attempt lost" on UDP while TCP works | UDP is blocked or throttled on this network (use UoT or TLS), or the server is older than 0.4.6-beta.5 and has `127.0.0.1` first in `listen`. |
| No internet after the app crashed | Routes set up for the tunnel were left behind. Start the app again: it cleans them up on start. With the kill switch on, no traffic outside the tunnel while it reconnects is intended. |
| The adapter is called "ostp_tun 1" | A leftover adapter from a crash; the app removes it on the next start. |

## Android

Flutter app; the Rust client runs inside it through JNI.

- Profiles from links, QR codes and subscriptions, and sharing a subscription as a QR code or link. The same grouping, search, "i" server information, trust warnings, DNS notice and device ID as on the desktop.
- **Server management over SSH** with the same tabs (the tab bar scrolls sideways on a phone).
- **App routing**: choose which apps go through the tunnel or bypass it.
- Network prober screen, connection log, TTL-desync switch, update check on start.
- Asks to be exempt from battery optimization, so Android's Doze does not freeze the tunnel. Allow it.

Android 8 or newer, arm64 or armv7.

---

[← Protocol Design](Protocol-Design) | [Building from Source →](Building-from-Source)
