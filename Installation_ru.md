# Установка

[English version](Installation)

## Linux: сервер или клиент командной строки

От root:

```bash
bash <(curl -Ls https://raw.githubusercontent.com/ospab/ostp/master/scripts/install.sh)
```

Скрипт:

- скачивает бинарник под вашу архитектуру (x64, x86, arm64, armv7) из последнего стабильного выпуска в `/opt/ostp/ostp` и делает ссылку
  `/usr/local/bin/ostp`;
- при первой установке запускает мастер настройки (`ostp setup`): он пишет `/etc/ostp/config.json` и может зарегистрировать службу `ostp`
  в systemd;
- при обновлении оставляет конфиг, при необходимости поправляет пути службы и перезапускает её, если она работала. Конфиг он не меняет:
  если в заметках к выпуску сказано, запустите `ostp migrate` сами.

Новая установка создаёт ключ сервера для протокола v6, поэтому `ostp links` сразу печатает ссылки с `pk` (см. [Ссылки для подключения](Share-Links_ru#v5-или-v6)). `ostp -V` печатает версию вместе с каналом (`0.5.0-beta.1`).

Другой канал: `bash <(curl -Ls .../install.sh) -b beta` (или `-b alpha`). Дальнейшие обновления: `ostp update`, `ostp update -b beta`,
`ostp update -v 0.5.0-beta.1`.

Каталог `/etc/ostp` имеет права 700, а `config.json` — 600: в файле все ключи доступа и вход в панель. Параметр `-y` (вместе с
`--port N`, `--host H`, `--user NAME`) ставит без вопросов; так им пользуется десктопное приложение по SSH.

Служба — systemd-юнит `ostp`, его регистрирует `ostp setup`:

```bash
ostp start
ostp stop
ostp restart
ostp status          # работает ли, с какого времени, последние строки лога
ostp log -n 100 -f   # последние 100 строк (по умолчанию 50), затем следить за новыми
```

`ostp log` читает журнал службы на Linux и `ostp.log` в остальных системах. На Windows и macOS службы нет: запускайте `ostp` в
терминале или пользуйтесь приложением.

## Windows: CLI

В PowerShell от имени администратора:

```powershell
irm https://raw.githubusercontent.com/ospab/ostp/master/scripts/install.ps1 | iex
```

Ставится в `C:\opt\ostp` (или обновляет существующую установку там, где найдёт `ostp.exe`) и добавляет папку в `PATH`. Конфиг —
`config.json` в папке, из которой вы запускаете `ostp`, или тот, что указан через `--config`.

## Десктопное и Android-приложения

Со страницы [Releases](https://github.com/ospab/ostp/releases):

| Файл | Что это |
|---|---|
| `ostp-windows-gui-<arch>-setup.exe` | Установщик для Windows; регистрирует помощник для режима TUN, так что само приложение не нужно запускать от администратора |
| `ostp-windows-gui-<arch>.zip` | Переносная версия для Windows с помощником и `wintun.dll` |
| `ostp-linux-gui-<arch>.tar.gz` | Приложение для Linux с помощником |
| `ostp-macos-gui-<arch>.tar.gz` | Приложение для macOS (только режим прокси) |
| `ostp-android-arm64-v8a.apk`, `ostp-android-armeabi-v7a.apk` | Android-приложение для 64-битных и старых 32-битных телефонов |

См. [Приложения для ПК и Android](GUI-Client_ru).

## Другие платформы

Готовые архивы `ostp`: `ostp-linux-{amd64,386,arm64,armv7,mipsle,riscv64}.tar.gz`, `ostp-darwin-{amd64,arm64}.tar.gz`,
`ostp-freebsd-amd64.tar.gz`, `ostp-windows-{amd64,386,arm64}.zip`. Распакуйте, затем:

```bash
./ostp init server    # или client / relay: шаблон с комментариями
./ostp check          # проверить
./ostp                # запустить
```

Если конфиг лежит не на своём месте (`/etc/ostp/config.json` на Linux и других Unix), укажите `--config путь/к/config.json`.

## Удаление

`ostp uninstall` останавливает службу, удаляет бинарник и убирает сайт, который он добавил в nginx, Apache или Caddy. Он просит подтверждение (`--yes` снимает вопрос и обязателен без терминала). Конфигурация, сертификаты и ключи пользователей остаются, если не добавить `--purge`. `--config` выбирает другой конфиг.

---

[← Главная](Home_ru) | [Конфигурация →](Configuration_ru)
