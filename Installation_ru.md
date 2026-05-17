# Установка

![GitHub Release](https://img.shields.io/github/v/release/ospab/ostp?style=flat-square&color=blue)
![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20%7C%20macOS%20%7C%20Android-green.svg?style=flat-square)

[English / Английский](Installation) | [← Главная](Home_ru)

OSTP (Ospab Stealth Transport Protocol) разворачивается с помощью автоматических сценариев установки.

---

## Автоматическая установка скриптом

### Linux (Сервер / Клиент CLI)

Сценарий автоматически определяет архитектуру, скачивает актуальный бинарный файл в `/opt/ostp`, запускает интерактивную конфигурацию и регистрирует службу systemd.

Запустите от имени root:
```bash
bash <(curl -Ls https://raw.githubusercontent.com/ospab/ostp/master/scripts/install.sh)
```

Управление системной службой:
```bash
sudo systemctl enable --now ostp  # Запустить службу и включить автозапуск
sudo systemctl restart ostp       # Перезапустить службу
sudo systemctl status ostp        # Проверить статус службы и логи
```

### Windows (Клиент CLI)

PowerShell-скрипт устанавливает клиент в каталог `C:\opt\ostp`, проводит интерактивную настройку и регистрирует исполняемый файл в системном PATH.

Запустите PowerShell от имени Администратора:
```powershell
irm https://raw.githubusercontent.com/ospab/ostp/master/scripts/install.ps1 | iex
```

---

## Установка GUI-клиента

### Windows

1. Скачайте архив `ostp-windows-gui-{arch}.zip` со страницы [GitHub Releases](https://github.com/ospab/ostp/releases).
2. Распакуйте содержимое архива в любую папку.
3. Запустите `ostp-gui.exe` **от имени Администратора** (необходимо для автоматического создания виртуального TUN-адаптера).
4. Заполните адрес сервера и ключ доступа в Настройках, затем нажмите кнопку подключения на главном экране.

---

## Ручная установка (только CLI-бинарник)

1. Скачайте исполняемый файл для вашей платформы из [GitHub Releases](https://github.com/ospab/ostp/releases).
2. Разместите файл `config.json` рядом с бинарником (см. [Конфигурация](Configuration_ru)).
3. Запустите исполнение:
   - Linux / macOS: `./ostp --config config.json`
   - Windows: `ostp.exe --config config.json`

---

[← Главная](Home_ru) | [Конфигурация →](Configuration_ru)
