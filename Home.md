# OSTP — Ospab Stealth Transport Protocol

![GitHub Release](https://img.shields.io/github/v/release/ospab/ostp?style=flat-square&color=blue)
![License: BSL 1.1](https://img.shields.io/badge/License-BSL%201.1-orange.svg?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20%7C%20macOS%20%7C%20Android-green.svg?style=flat-square)
![Build](https://img.shields.io/github/actions/workflow/status/ospab/ostp/release.yml?style=flat-square&label=CI%2FCD)
![Crypto](https://img.shields.io/badge/Crypto-Noise__NNpsk0-blueviolet?style=flat-square)
![Transport](https://img.shields.io/badge/Transport-UDP-informational?style=flat-square)

Welcome to the OSTP Wiki. | [Russian version / Русская версия](Home_ru)

## Quick Navigation

| Page | Description |
|---|---|
| [Installation](Installation) | Server & client setup guide |
| [Configuration](Configuration) | Full configuration reference |
| [Protocol Design](Protocol-Design) | Wire format, cryptography, DPI resistance |
| [GUI Client](GUI-Client) | Windows desktop application guide |
| [Share Links](Share-Links) | `ostp://` URI format reference |
| [Building from Source](Building-from-Source) | Compilation guide for all platforms |
| [FAQ](FAQ) | Frequently asked questions |

## What is OSTP?

**Ospab Stealth Transport Protocol** is a UDP-based encrypted tunneling protocol designed for maximum DPI/TSPU resistance. Every byte on the wire is cryptographically indistinguishable from random noise.

### Key Features

| Feature | Description |
|---|---|
| **Full Obfuscation** | Kerckhoffs's principle — security depends solely on the key |
| **Noise_NNpsk0** | X25519 + ChaChaPoly + BLAKE2s — Forward Secrecy |
| **Reliable UDP (ARQ)** | Selective ACK, retransmission, reorder buffer |
| **Multiplexing** | Multiple TCP streams over a single UDP session |
| **Cross-Platform** | Windows, Linux, macOS, Android, FreeBSD, MIPS, RISC-V |
| **TUN Mode** | Full VPN via virtual network adapter |
| **Seamless Roaming** | Network switch without session interruption |

### Releases

Download the latest release: [GitHub Releases](https://github.com/ospab/ostp/releases)
