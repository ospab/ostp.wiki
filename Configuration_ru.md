# Конфигурация

![GitHub Release](https://img.shields.io/github/v/release/ospab/ostp?style=flat-square&color=blue)

[English / Английский](Configuration) | [← Главная](Home_ru)

## Серверная конфигурация

| Поле | Тип | По умолчанию | Описание |
|---|---|---|---|
| `mode` | string | обязательно | Должно быть `"server"` |
| `listen` | string | `"0.0.0.0:50000"` | Адрес и порт прослушивания |
| `access_keys` | string[] | обязательно | Список ключей доступа для клиентов |
| `log_level` | string | `"info"` | Уровень логирования: `debug`, `info`, `warn`, `error` |

### Пример

```json
{
  "mode": "server",
  "listen": "0.0.0.0:50000",
  "access_keys": [
    "ключ-пользователя-1",
    "ключ-пользователя-2"
  ],
  "log_level": "info"
}
```

## Клиентская конфигурация

| Поле | Тип | По умолчанию | Описание |
|---|---|---|---|
| `mode` | string | обязательно | Должно быть `"client"` |
| `server` | string | обязательно | Адрес сервера (`host:port`) |
| `access_key` | string | обязательно | Ключ доступа, совпадающий с серверным |
| `socks5_bind` | string | `"127.0.0.1:1088"` | Адрес локального HTTP/SOCKS5 прокси |
| `debug` | bool | `false` | Включить подробное логирование |
| `tun` | object | `null` | Настройки TUN-туннеля |
| `exclude` | object | `null` | Правила исключения трафика |
| `mux` | object | `null` | Настройки мультиплексирования |

### TUN-туннель

| Поле | Тип | Описание |
|---|---|---|
| `enable` | bool | Включить TUN-режим (маршрутизирует весь трафик) |
| `dns` | string | DNS-сервер для туннельного интерфейса |

### Исключения

| Поле | Тип | Описание |
|---|---|---|
| `domains` | string[] | Суффиксы доменов для обхода (`"google.com"`) |
| `ips` | string[] | IP-адреса или CIDR-диапазоны для обхода (`"192.168.0.0/16"`) |
| `processes` | string[] | Имена процессов для обхода в прокси-режиме (`"chrome.exe"`) |

### Мультиплексирование

| Поле | Тип | Описание |
|---|---|---|
| `enabled` | bool | Включить мультиплексирование сессий |
| `sessions` | int | Количество параллельных OSTP-сессий |

### Полный пример клиентского конфига

```json
{
  "mode": "client",
  "server": "example.com:50000",
  "access_key": "мой-ключ",
  "socks5_bind": "127.0.0.1:1088",
  "debug": false,
  "tun": {
    "enable": true,
    "dns": "1.1.1.1"
  },
  "exclude": {
    "domains": ["bank.ru", "local.network"],
    "ips": ["192.168.0.0/16", "10.0.0.0/8"],
    "processes": ["steam.exe"]
  },
  "mux": {
    "enabled": false,
    "sessions": 1
  }
}
```

### TURN-реле (опционально)

Для сетей, блокирующих прямой UDP:

| Поле | Тип | Описание |
|---|---|---|
| `turn.enabled` | bool | Включить TURN-реле |
| `turn.server_addr` | string | Адрес TURN-сервера |
| `turn.username` | string | Имя пользователя TURN |
| `turn.access_key` | string | Пароль TURN |

---

[← Установка](Installation_ru) | [Протокол →](Protocol-Design_ru)
