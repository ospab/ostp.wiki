# Installation

[Русская версия](Installation_ru)

## Linux: server or CLI client

As root:

```bash
bash <(curl -Ls https://raw.githubusercontent.com/ospab/ostp/master/scripts/install.sh)
```

The script:

- downloads the binary for your architecture (x64, x86, arm64, armv7) from the latest stable release to `/opt/ostp/ostp` and links it as
  `/usr/local/bin/ostp`;
- on a first install, starts the setup wizard (`ostp setup`), which writes `/etc/ostp/config.json` and can register the `ostp` systemd service;
- on an update, keeps the config, fixes the service paths if needed and restarts the service if it was running. It does not change the config:
  run `ostp migrate` yourself if the release notes say so.

A new install creates the server's key for protocol v6, so `ostp links` already prints `pk` links (see [Share Links](Share-Links#v5-or-v6)). `ostp -V` prints the version with its channel (`0.5.0-beta.1`).

Another channel: `bash <(curl -Ls .../install.sh) -b beta` (or `-b alpha`). Later updates: `ostp update`, `ostp update -b beta`,
`ostp update -v 0.5.0-beta.1`.

The config directory `/etc/ostp` is mode 700 and `config.json` mode 600, because the file holds every access key and the panel sign-in.
`-y` (with `--port N`, `--host H`, `--user NAME`) installs without questions; the desktop app uses it over SSH.

The service is the systemd unit `ostp`, registered by `ostp setup`:

```bash
ostp start
ostp stop
ostp restart
ostp status          # running or not, since when, last log lines
ostp log -n 100 -f   # last 100 lines (default 50), then follow
```

`ostp log` reads the service journal on Linux and `ostp.log` elsewhere. Windows and macOS have no service: run `ostp` in a terminal or
use the app.

## Windows: CLI

In PowerShell as Administrator:

```powershell
irm https://raw.githubusercontent.com/ospab/ostp/master/scripts/install.ps1 | iex
```

It installs to `C:\opt\ostp` (or updates an existing install where it finds `ostp.exe`) and adds the folder to `PATH`. The config is
`config.json` in the folder you run `ostp` from, or the one given with `--config`.

## Desktop and Android apps

From [Releases](https://github.com/ospab/ostp/releases):

| File | What it is |
|---|---|
| `ostp-windows-gui-<arch>-setup.exe` | Windows installer; registers the helper that runs TUN mode, so the app itself does not need to run as Administrator |
| `ostp-windows-gui-<arch>.zip` | Portable Windows app with the helper and `wintun.dll` |
| `ostp-linux-gui-<arch>.tar.gz` | Linux app with the helper |
| `ostp-macos-gui-<arch>.tar.gz` | macOS app (proxy mode only) |
| `ostp-android-arm64-v8a.apk`, `ostp-android-armeabi-v7a.apk` | Android app for 64-bit and older 32-bit phones |

See [Desktop & Android apps](GUI-Client).

## Other platforms

Prebuilt `ostp` archives: `ostp-linux-{amd64,386,arm64,armv7,mipsle,riscv64}.tar.gz`, `ostp-darwin-{amd64,arm64}.tar.gz`,
`ostp-freebsd-amd64.tar.gz`, `ostp-windows-{amd64,386,arm64}.zip`. Unpack, then:

```bash
./ostp init server    # or client / relay: writes a commented template
./ostp check          # validate it
./ostp                # run
```

Pass `--config path/to/config.json` when the config is not in the default place (`/etc/ostp/config.json` on Linux and other Unix systems).

## Removing

`ostp uninstall` stops the service, removes the binary and takes back the site it added to nginx, Apache or Caddy. It asks for confirmation (`--yes` skips the question and is required without a terminal). The configuration, certificates and user keys stay unless you add `--purge`. `--config` picks another config.

---

[← Home](Home) | [Configuration →](Configuration)
