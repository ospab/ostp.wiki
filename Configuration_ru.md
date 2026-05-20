# Конфигурация

![GitHub Release](https://img.shields.io/github/v/release/ospab/ostp?style=flat-square&color=blue)

[English version](Configuration)

OSTP настраивается через единый JSON-файл (поддерживает `//` комментарии). Поле `"mode"` определяет режим работы — сервер или клиент.

```bash
# Генерация конфига с случайным ключом доступа:
./ostp --init server   # VPS
./ostp --init client   # Локальная машина

# Проверка конфига без запуска:
./ostp --check
```

---

## Конфигурация сервера

### Основные настройки

| Поле | Тип | По умолчанию | Описание |
|---|---|---|---|
| `mode` | string | обязательно | Должно быть `"server"` |
| `listen` | string \| string[] | `"0.0.0.0:50000"` | UDP-адрес(а) для привязки. Поддерживает строку или массив для multi-listener |
| `access_keys` | string[] | обязательно | Валидные ключи доступа. Автоматически перезагружаются каждые 5 секунд |
| `turn_server` | string | `null` | STUN/TURN-сервер для NAT traversal |
| `debug` | bool | `false` | Подробное логирование на уровне пакетов |

### API управления

| Поле | Тип | По умолчанию | Описание |
|---|---|---|---|
| `api.enabled` | bool | `false` | Включить REST API управления |
| `api.bind` | string | `"127.0.0.1:9090"` | Адрес для API |
| `api.token` | string | `""` | Bearer-токен для аутентификации |

Полный справочник: **[API управления](Management-API_ru)**.

### Маршрутизация исходящего трафика

Направление серверного трафика через вышестоящий прокси (SOCKS5, HTTP CONNECT).

| Поле | Тип | Описание |
|---|---|---|
| `outbound.enabled` | bool | Включить вышестоящий прокси |
| `outbound.protocol` | string | `"socks5"` или `"http"` |
| `outbound.address` | string | Адрес прокси |
| `outbound.port` | u16 | Порт прокси |
| `outbound.default_action` | string | `"proxy"` или `"direct"` |
| `outbound.rules` | array | Правила маршрутизации (см. ниже) |

#### Правила маршрутизации

| Поле | Тип | Описание |
|---|---|---|
| `domain_suffix` | string[] | Домены, срабатывающие на правило (напр. `[".onion"]`) |
| `ip_cidr` | string[] | IP-подсети (напр. `["10.0.0.0/8"]`) |
| `action` | string | `"proxy"` или `"direct"` |

### Fallback-сервер (анти-DPI)

Проксирование нераспознанных TCP-соединений на веб-сервер, что делает OSTP неотличимым от обычного сайта при активном зондировании.

| Поле | Тип | По умолчанию | Описание |
|---|---|---|---|
| `fallback.enabled` | bool | `false` | Включить TCP fallback proxy |
| `fallback.listen` | string | `"0.0.0.0:443"` | TCP-адрес для прослушивания |
| `fallback.target` | string | `"127.0.0.1:8080"` | Целевой веб-сервер (nginx, caddy) |

### Полный пример сервера

```jsonc
{
  "mode": "server",
  // Один адрес или массив: ["0.0.0.0:50000", "[::]:50000"]
  "listen": "0.0.0.0:50000",
  "access_keys": [
    "c8a6fde902b4e23910cde882b7cf1612"
  ],

  // REST API управления
  "api": {
    "enabled": true,
    "bind": "127.0.0.1:9090",
    "token": "ваш-секретный-токен"
  },

  // Маршрутизация через вышестоящий прокси
  "outbound": {
    "enabled": false,
    "protocol": "socks5",
    "address": "127.0.0.1",
    "port": 9050,
    "default_action": "direct",
    "rules": [
      { "domain_suffix": [".onion"], "action": "proxy" }
    ]
  },

  // TCP fallback для камуфляжа от DPI
  "fallback": {
    "enabled": false,
    "listen": "0.0.0.0:443",
    "target": "127.0.0.1:8080"
  },

  "debug": false
}
```

---

## Конфигурация клиента

### Основные настройки

| Поле | Тип | По умолчанию | Описание |
|---|---|---|---|
| `mode` | string | обязательно | Должно быть `"client"` |
| `server` | string | обязательно | Адрес удалённого OSTP-сервера (`host:port`) |
| `access_key` | string | обязательно | Ключ доступа, совпадающий с ключом на сервере |
| `socks5_bind` | string | `"127.0.0.1:1088"` | Локальный адрес SOCKS5/HTTP прокси |
| `debug` | bool | `false` | Подробное логирование клиента |

### TUN-режим (полносистемный VPN)

| Поле | Тип | Описание |
|---|---|---|
| `tun.enable` | bool | Включить виртуальный TUN-адаптер |
| `tun.wintun_path` | string | Путь к `wintun.dll` (только Windows) |
| `tun.ipv4_address` | string | IP виртуального адаптера (напр. `"10.1.0.2/24"`) |
| `tun.dns` | string | DNS-сервер для туннеля |

### Исключения

| Поле | Тип | Описание |
|---|---|---|
| `exclude.domains` | string[] | Суффиксы доменов для обхода |
| `exclude.ips` | string[] | IP/CIDR-подсети для обхода |
| `exclude.processes` | string[] | Имена процессов для обхода (Windows) |

### Мультиплексирование

| Поле | Тип | Описание |
|---|---|---|
| `mux.enabled` | bool | Распределение потоков по нескольким сессиям |
| `mux.sessions` | int | Количество параллельных OSTP-сессий |

### xHTTP Стелс (UoT)

Обход белых списков ТСПУ/DPI за счёт заворачивания UDP-трафика в обфусцированный TCP/TLS стрим, который выглядит как обычный HTTP/1.1 трафик к разрешённому SNI.

| Поле | Тип | Описание |
|---|---|---|
| `transport.mode` | string | `"udp"` (по умолчанию) или `"uot"` (UDP-over-TCP стелс) |
| `transport.stealth_sni` | string | Домен из белого списка (например, `vk.com`) |
| `transport.stealth_port` | u16 | Целевой порт (обычно `443` или `80`) |

### TURN-релей

| Поле | Тип | Описание |
|---|---|---|
| `turn.enabled` | bool | Включить TURN-релей |
| `turn.server_addr` | string | Адрес TURN-сервера |
| `turn.username` | string | Имя пользователя TURN |
| `turn.access_key` | string | Пароль TURN |

### Полный пример клиента

```jsonc
{
  "mode": "client",
  "server": "example.com:50000",
  "access_key": "c8a6fde902b4e23910cde882b7cf1612",
  "socks5_bind": "127.0.0.1:1088",

  "tun": {
    "enable": true,
    "dns": "1.1.1.1"
  },

  "exclude": {
    "domains": ["bank.com"],
    "ips": ["192.168.0.0/16"],
    "processes": ["steam.exe"]
  },

  "mux": {
    "enabled": false,
    "sessions": 2
  },

  "transport": {
    "mode": "uot",
    "stealth_sni": "vk.com",
    "stealth_port": 443
  },

  "turn": {
    "enabled": false,
    "server_addr": "turn.example.com:3478",
    "username": "user",
    "access_key": "pass"
  },

  "debug": false
}
```

---

## Переменные окружения

| Переменная | Описание |
|---|---|
| `RUST_LOG` | Фильтр логирования (напр. `RUST_LOG=ostp_server=debug`) |

---

[← Установка](Installation_ru) | [API управления →](Management-API_ru)
