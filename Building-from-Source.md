# Building from Source

[Русская версия](Building-from-Source_ru)

You need [Rust](https://rustup.rs/) (current stable) and Git. Prebuilt binaries for every platform below are on the
[Releases](https://github.com/ospab/ostp/releases) page, so building is only needed to change the code or for an unusual platform.

## The `ostp` binary

```bash
git clone https://github.com/ospab/ostp.git
cd ostp
cargo build --release          # target/release/ostp (ostp.exe on Windows)
cargo test --workspace
```

The `alpha` branch has the newest code, `master` the last stable release.

## Other platforms

Release builds use these targets (see `.github/workflows/release.yml`):

| OS | Targets |
|---|---|
| Windows | `x86_64-pc-windows-msvc`, `i686-pc-windows-msvc`, `aarch64-pc-windows-msvc` |
| Linux | `x86_64-unknown-linux-musl`, `i686-unknown-linux-musl`, `aarch64-unknown-linux-musl`, `armv7-unknown-linux-musleabihf`, `mipsel-unknown-linux-musl`, `riscv64gc-unknown-linux-gnu` |
| macOS | `x86_64-apple-darwin`, `aarch64-apple-darwin` |
| FreeBSD | `x86_64-unknown-freebsd` |
| Android (library for the app) | `aarch64-linux-android`, `armv7-linux-androideabi` |

For Linux and FreeBSD targets from another OS, [cross](https://github.com/cross-rs/cross) is the easiest way:
`cross build --release --target aarch64-unknown-linux-musl -p ostp`.

## Desktop app

Needs Node.js 18+ and the [Tauri prerequisites](https://tauri.app/start/prerequisites/).

```bash
cd ostp-gui
npm install
npm run dev               # debug, with hot reload
npm run build             # release binaries
npm run build:installer   # Windows installer
```

`ostp-gui/src-tauri` is a separate Cargo project with its own `Cargo.lock`. See [ostp-gui/README.md](https://github.com/ospab/ostp/blob/alpha/ostp-gui/README.md).

## Android app

Needs the Android NDK, [cargo-ndk](https://github.com/bbqsrc/cargo-ndk) and Flutter.

```bash
rustup target add aarch64-linux-android armv7-linux-androideabi
cd ostp-jni
cargo ndk -t arm64-v8a -o ../ostp-flutter/android/app/src/main/jniLibs build --release
cd ../ostp-flutter
flutter build apk --release --target-platform android-arm64
```

A release APK has to be signed with your own key. See [ostp-flutter/README.md](https://github.com/ospab/ostp/blob/alpha/ostp-flutter/README.md).

## Contributing

Branches, commit style and the checks to run: [CONTRIBUTING.md](https://github.com/ospab/ostp/blob/alpha/CONTRIBUTING.md).

---

[← Desktop & Android apps](GUI-Client) | [FAQ →](FAQ)
