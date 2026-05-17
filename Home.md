# OSTP — Obfuscated Secure Transport Protocol

Welcome to the OSTP Wiki.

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

OSTP is a UDP-based encrypted tunneling protocol designed for maximum DPI/TSPU resistance. Every byte on the wire is cryptographically indistinguishable from random noise.

### Key Features

- **Full DPI resistance** — Kerckhoffs's principle compliant, no protocol fingerprints in binary
- **Per-session key derivation** — HKDF-SHA256 based, unique masks per packet
- **Noise_NNpsk0 handshake** — X25519 + ChaChaPoly + BLAKE2s
- **ARQ reliability** — Selective acknowledgments over UDP
- **Adaptive padding** — Key-derived, per-user packet size distributions
- **Cross-platform** — Windows, Linux, macOS, Android, FreeBSD, MIPS, RISC-V

### Releases

Download the latest release: [GitHub Releases](https://github.com/ospab/ostp/releases)
