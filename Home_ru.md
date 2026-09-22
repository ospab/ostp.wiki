# OSTP — Ospab Stealth Transport Protocol

![GitHub Release](https://img.shields.io/github/v/release/ospab/ostp?style=flat-square&color=blue)
![License: AGPL v3](https://img.shields.io/badge/License-AGPL%20v3-blue.svg?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20%7C%20macOS%20%7C%20Android-green.svg?style=flat-square)
![Build](https://img.shields.io/github/actions/workflow/status/ospab/ostp/release.yml?style=flat-square&label=CI%2FCD)
![Crypto](https://img.shields.io/badge/Crypto-Noise__NNpsk0-blueviolet?style=flat-square)
![Transport](https://img.shields.io/badge/Transport-UDP%20ARQ-informational?style=flat-square)

Добро пожаловать в **OSTP Wiki** — официальную документацию протокола Ospab Stealth Transport Protocol.

[English version](Home)

---

## Документация

| Страница | Описание |
|---|---|
| [Установка](Installation_ru) | Настройка сервера и клиента — установка в одну строку |
| [Конфигурация](Configuration_ru) | Полный справочник конфигурации сервера и клиента |
| [DNS-резолвер](DNS-Tunneling_ru) | Встроенный AdBlock/DoH-резолвер для туннелированных клиентов (это не транспорт — см. [UoT](Protocol-Design_ru) для сетей, блокирующих UDP) |
| [API управления](Management-API_ru) | REST API для панелей, дашбордов и автоматизации |
| [Протокол](Protocol-Design_ru) | Wire format, криптография, обфускация, DPI-устойчивость |
| [Ссылки-приглашения](Share-Links_ru) | Формат URI `ostp://` для подключения в один клик |
| [GUI-клиент](GUI-Client_ru) | Десктопное приложение для Windows/macOS |
| [Сборка](Building-from-Source_ru) | Компиляция для 14+ целевых платформ |
| [FAQ](FAQ_ru) | Часто задаваемые вопросы |

---

## Что такое OSTP?

**Ospab Stealth Transport Protocol** — протокол туннелирования на основе UDP, спроектированный для максимальной устойчивости к DPI, ТСПУ и активному зондированию. Каждый байт на проводе криптографически неотличим от случайного шума.

### Ключевые возможности

| Возможность | Детали |
|---|---|
| **Полная обфускация** | Заголовки, данные и метаданные — всё зашифровано. Принцип Керкгоффса. |
| **Noise NNpsk0** | X25519 + ChaChaPoly + BLAKE2s — forward secrecy, без PKI |
| **Надёжный UDP** | Selective ACK, NACK, восстановление пропусков, настраиваемый буфер реордеринга |
| **Congestion Control** | BBR-подобное адаптивное окно с оценкой bandwidth и RTT |
| **Мультиплексирование** | Несколько TCP-потоков в одной зашифрованной UDP-сессии |
| **Бесшовный роуминг** | WiFi в LTE без разрыва сессии — отслеживание по session ID, а не IP |
| **API управления** | REST API с per-user статистикой, лимитами и управлением ключами |
| **Fallback-сервер** | TCP-прокси на nginx/caddy — выглядит как обычный сайт для DPI |
| **Multi-Listener** | Привязка к нескольким адресам/портам одновременно |
| **Структурное логирование** | `tracing` с `RUST_LOG` фильтрацией — debug/info/warn/error |
| **Кроссплатформенность** | Windows, Linux, macOS, Android, FreeBSD, MIPS, RISC-V |

---

## Быстрая установка

### Linux
```bash
bash <(curl -Ls https://raw.githubusercontent.com/ospab/ostp/master/scripts/install.sh)
```

### Windows (PowerShell, от имени Администратора)
```powershell
irm https://raw.githubusercontent.com/ospab/ostp/master/scripts/install.ps1 | iex
```

### Вручную
Скачайте с **[GitHub Releases](https://github.com/ospab/ostp/releases)**.

---

## Быстрый старт

```bash
# Генерация конфига сервера
./ostp init server

# Генерация конфига клиента
./ostp init client

# Проверка конфига
./ostp check

# Запуск (использует config.json из текущей директории)
./ostp

# Подключение по ссылке напрямую, без файла конфига
./ostp connect "ostp://ACCESS_KEY@server.com:50000"

# Генерация 5 ключей доступа
./ostp gk -n 5
```

---

## Сравнение

| Возможность | sing-box | xray-core | Hysteria2 | **OSTP** |
|---|---|---|---|---|
| API управления | Да | Да (gRPC) | Да | Да (REST) |
| Per-user статистика | Да | Да | Да | Да |
| Лимиты трафика | Да | Да | Да | Да |
| Congestion control | BBR | N/A | Brutal/BBR | BBR-inspired |
| Fallback веб-сервер | Да | Да | Да | Да |
| Структурное логирование | Да | Да | Да | Да |
| CLI валидация конфига | Да | Да | — | Да |
| Полная обфускация трафика | Частично | Частично | — | Да |
| Нативная DPI-устойчивость | — | — | — | Да |

---

## Лицензия

GNU Affero General Public License v3.0 (AGPL-3.0). Полный текст — [LICENSE](https://github.com/ospab/ostp/blob/master/LICENSE).
