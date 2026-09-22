# OSTP — Ospab Stealth Transport Protocol

![GitHub Release](https://img.shields.io/github/v/release/ospab/ostp?style=flat-square&color=blue)
![License: AGPL v3](https://img.shields.io/badge/License-AGPL%20v3-blue.svg?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20%7C%20macOS%20%7C%20Android-green.svg?style=flat-square)
![Build](https://img.shields.io/github/actions/workflow/status/ospab/ostp/release.yml?style=flat-square&label=CI%2FCD)
![Crypto](https://img.shields.io/badge/Crypto-Noise__NNpsk0-blueviolet?style=flat-square)
![Transport](https://img.shields.io/badge/Transport-UDP%20ARQ-informational?style=flat-square)

Welcome to the **OSTP Wiki** — the official documentation for the Ospab Stealth Transport Protocol.

[Русская версия / Russian version](Home_ru)

---

## Documentation

| Page | Description |
|---|---|
| [Installation](Installation) | Server & client setup — one-line install scripts |
| [Configuration](Configuration) | Full configuration reference for server & client |
| [DNS Resolver](DNS-Tunneling) | Built-in AdBlock/DoH resolver for tunneled clients (not a transport — see [UoT](Protocol-Design) for UDP-blocking networks) |
| [Management API](Management-API) | REST API for panels, dashboards, and automation |
| [Protocol Design](Protocol-Design) | Wire format, cryptography, obfuscation, DPI resistance |
| [Share Links](Share-Links) | `ostp://` URI format for one-click connection |
| [GUI Client](GUI-Client) | Windows/macOS desktop application |
| [Building from Source](Building-from-Source) | Compilation guide for 14+ targets |
| [FAQ](FAQ) | Frequently asked questions |

---

## What is OSTP?

**Ospab Stealth Transport Protocol** is a UDP-based encrypted tunneling protocol designed for maximum resistance to DPI, TSPU, and active probing. Every byte on the wire is cryptographically indistinguishable from random noise.

### Core Features

| Feature | Details |
|---|---|
| **Full Obfuscation** | Headers, payloads, and metadata — all encrypted. Kerckhoffs's principle. |
| **Noise NNpsk0** | X25519 + ChaChaPoly + BLAKE2s — forward secrecy, no PKI required |
| **Reliable UDP** | Selective ACK, NACK, gap recovery, configurable reorder buffer |
| **Congestion Control** | BBR-inspired adaptive window with bandwidth/RTT estimation |
| **Multiplexing** | Multiple TCP streams over a single encrypted UDP session |
| **Seamless Roaming** | WiFi to LTE without session drop — tracked by session ID, not IP |
| **Management API** | REST API with per-user traffic stats, limits, and key management |
| **Fallback Server** | TCP proxy to nginx/caddy — looks like a regular website to DPI |
| **Multi-Listener** | Bind to multiple addresses/ports simultaneously |
| **Structured Logging** | `tracing` with `RUST_LOG` filtering — debug/info/warn/error |
| **Cross-Platform** | Windows, Linux, macOS, Android, FreeBSD, MIPS, RISC-V |

---

## Quick Install

### Linux
```bash
bash <(curl -Ls https://raw.githubusercontent.com/ospab/ostp/master/scripts/install.sh)
```

### Windows (PowerShell, Administrator)
```powershell
irm https://raw.githubusercontent.com/ospab/ostp/master/scripts/install.ps1 | iex
```

### Manual
Download from **[GitHub Releases](https://github.com/ospab/ostp/releases)**.

---

## Comparison

| Capability | sing-box | xray-core | Hysteria2 | **OSTP** |
|---|---|---|---|---|
| Management API | Yes | Yes (gRPC) | Yes | Yes (REST) |
| Per-user traffic stats | Yes | Yes | Yes | Yes |
| Traffic limits | Yes | Yes | Yes | Yes |
| Congestion control | BBR | N/A | Brutal/BBR | BBR-inspired |
| Fallback web server | Yes | Yes | Yes | Yes |
| Structured logging | Yes | Yes | Yes | Yes |
| Config validation CLI | Yes | Yes | — | Yes |
| Full traffic obfuscation | Partial | Partial | — | Yes |
| Native DPI resistance | — | — | — | Yes |

---

## License

GNU Affero General Public License v3.0 (AGPL-3.0). See [LICENSE](https://github.com/ospab/ostp/blob/master/LICENSE) for the full text.
