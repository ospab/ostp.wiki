# Сборка из исходников

![Build](https://img.shields.io/github/actions/workflow/status/ospab/ostp/release.yml?style=flat-square&label=CI%2FCD)

[English / Английский](Building-from-Source) | [← Главная](Home_ru)

## Предварительные требования

- [Rust](https://rustup.rs/) (stable toolchain)
- Git

### Для GUI (дополнительно)

- Node.js 20+
- Tauri CLI: `cargo install tauri-cli --version "^2"`

### Для кросс-компиляции

- [cross](https://github.com/cross-rs/cross): `cargo install cross`

## Сборка CLI

```bash
git clone https://github.com/ospab/ostp.git
cd ostp
cargo build --release --bin ostp
```

Результат: `target/release/ostp` (или `ostp.exe` на Windows)

## Сборка GUI

```bash
cd ostp-gui
cargo tauri build
```

Результат: `ostp-gui/src-tauri/target/release/ostp-gui.exe`

## Сборка под конкретные платформы

```bash
# Linux ARM64
cargo build --release --target aarch64-unknown-linux-musl --bin ostp

# Windows ARM64
cargo build --release --target aarch64-pc-windows-msvc --bin ostp

# Android (через cross)
cross build --release --target aarch64-linux-android --bin ostp

# Роутер (MIPS)
cross build --release --target mipsel-unknown-linux-musl --bin ostp
```

## Сборка JNI (Android)

```bash
cross build --release --target aarch64-linux-android -p ostp-jni
```

Результат: `target/aarch64-linux-android/release/libostp_jni.so`

## Поддерживаемые платформы

| Цель | Архитектура | ОС |
|---|---|---|
| `x86_64-pc-windows-msvc` | x64 | Windows |
| `aarch64-pc-windows-msvc` | ARM64 | Windows |
| `x86_64-unknown-linux-musl` | x64 | Linux |
| `aarch64-unknown-linux-musl` | ARM64 | Linux |
| `armv7-unknown-linux-musleabihf` | ARMv7 | Linux |
| `x86_64-apple-darwin` | x64 | macOS |
| `aarch64-apple-darwin` | ARM64 | macOS (M1+) |
| `mipsel-unknown-linux-musl` | MIPS LE | Linux (Роутеры) |
| `riscv64gc-unknown-linux-gnu` | RISC-V 64 | Linux |
| `aarch64-linux-android` | ARM64 | Android |
| `x86_64-unknown-freebsd` | x64 | FreeBSD |

## Запуск тестов

```bash
cargo test -p ostp-core
```

---

[← GUI-клиент](GUI-Client_ru) | [FAQ →](FAQ_ru)
