# Сборка из исходников

[English version](Building-from-Source)

Нужны [Rust](https://rustup.rs/) (актуальный стабильный) и Git. Готовые бинарники для всех платформ ниже есть на странице
[Releases](https://github.com/ospab/ostp/releases), так что собирать самому нужно только чтобы менять код или для необычной платформы.

## Бинарник `ostp`

```bash
git clone https://github.com/ospab/ostp.git
cd ostp
cargo build --release          # target/release/ostp (ostp.exe на Windows)
cargo test --workspace
```

В ветке `alpha` — самый новый код, в `master` — последний стабильный выпуск.

## Другие платформы

Выпуски собираются под эти цели (см. `.github/workflows/release.yml`):

| ОС | Цели |
|---|---|
| Windows | `x86_64-pc-windows-msvc`, `i686-pc-windows-msvc`, `aarch64-pc-windows-msvc` |
| Linux | `x86_64-unknown-linux-musl`, `i686-unknown-linux-musl`, `aarch64-unknown-linux-musl`, `armv7-unknown-linux-musleabihf`, `mipsel-unknown-linux-musl`, `riscv64gc-unknown-linux-gnu` |
| macOS | `x86_64-apple-darwin`, `aarch64-apple-darwin` |
| FreeBSD | `x86_64-unknown-freebsd` |
| Android (библиотека для приложения) | `aarch64-linux-android`, `armv7-linux-androideabi` |

Для Linux и FreeBSD с другой ОС проще всего [cross](https://github.com/cross-rs/cross):
`cross build --release --target aarch64-unknown-linux-musl -p ostp`.

## Приложение для ПК

Нужны Node.js 18+ и [зависимости Tauri](https://tauri.app/start/prerequisites/).

```bash
cd ostp-gui
npm install
npm run dev               # отладка с горячей перезагрузкой
npm run build             # релизные бинарники
npm run build:installer   # установщик для Windows
```

`ostp-gui/src-tauri` — отдельный Cargo-проект со своим `Cargo.lock`. См. [ostp-gui/README.md](https://github.com/ospab/ostp/blob/alpha/ostp-gui/README.md).

## Android-приложение

Нужны Android NDK, [cargo-ndk](https://github.com/bbqsrc/cargo-ndk) и Flutter.

```bash
rustup target add aarch64-linux-android armv7-linux-androideabi
cd ostp-jni
cargo ndk -t arm64-v8a -o ../ostp-flutter/android/app/src/main/jniLibs build --release
cd ../ostp-flutter
flutter build apk --release --target-platform android-arm64
```

Релизный APK нужно подписать своим ключом. См. [ostp-flutter/README.md](https://github.com/ospab/ostp/blob/alpha/ostp-flutter/README.md).

## Участие в разработке

Ветки, стиль коммитов и проверки: [CONTRIBUTING.ru.md](https://github.com/ospab/ostp/blob/alpha/CONTRIBUTING.ru.md).

---

[← Приложения для ПК и Android](GUI-Client_ru) | [FAQ →](FAQ_ru)
