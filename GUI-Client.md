# Desktop & Android apps

[Русская версия](GUI-Client_ru)

Both apps use the same Rust client as the `ostp` command, so connections behave the same everywhere. Downloads: [Installation](Installation#desktop-and-android-apps).

## Desktop (Windows, Linux, macOS)

Built with Tauri, interface in English and Russian.

- **Profiles** from `ostp://` links (paste, or scan a QR code shown by the server) and from **subscriptions**, which the app refreshes and
  groups under their subscription.
- **Two modes.** *Proxy*: a local SOCKS5/HTTP proxy, set as the system proxy on Windows. *TUN*: every app's traffic, through a virtual
  adapter; runs in `ostp-tun-helper`, a privileged helper process (Windows and Linux). On Windows the installer registers the helper, so the
  app itself does not need to be started as Administrator.
- **Exclusions**: domains, IP ranges and, on Windows and Linux, processes that bypass the tunnel.
- **Network check**: the network prober tries every transport against your server and looks for filtering on the path.
- **TLS profile options**, update check, kill switch, the connection log.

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

- Profiles from links, QR codes and subscriptions, and sharing a subscription as a QR code or link.
- **App routing**: choose which apps go through the tunnel or bypass it.
- Network prober screen, connection log, TTL-desync switch, update check on start.
- Asks to be exempt from battery optimization, so Android's Doze does not freeze the tunnel. Allow it.

Android 8 or newer, arm64 or armv7.

---

[← Protocol Design](Protocol-Design) | [Building from Source →](Building-from-Source)
