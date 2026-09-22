# Конфигурация

![GitHub Release](https://img.shields.io/github/v/release/ospab/ostp?style=flat-square&color=blue)

[English](Configuration)

OSTP настраивается одним плоским файлом `config.json` (поддерживаются комментарии `//`). Поле верхнего уровня `mode` выбирает, какую из трёх форм принимает остальная часть файла: `"server"`, `"client"` или `"relay"`. Структуры `inbounds`/`outbounds`/`routing` не существует — это формат более старой, до-0.4 версии конфигурации, и бинарник его больше не разбирает.

```bash
# Генерация шаблонного конфига
./ostp init server
./ostp init client
./ostp init relay

# Проверка конфигурации без запуска
./ostp check --config config.json
```

---

## Конфигурация сервера (`"mode": "server"`)

```jsonc
{
  "mode": "server",
  "listen": "0.0.0.0:50000",          // или ["0.0.0.0:50000", "[::]:50000"] для нескольких слушателей
  "access_keys": [
    "ВАШ_СЕКРЕТНЫЙ_КЛЮЧ",              // просто строка
    { "access_key": "ДРУГОЙ_КЛЮЧ", "name": "alice", "limit_bytes": 10737418240 }
  ],
  "debug": false,

  "transport": { "mode": "udp", "tcp_fragmentation": false },

  "api": {
    "enabled": true,
    "bind": "127.0.0.1:9090",
    "token": "admin-token",            // статический Bearer-токен
    "webpath": "",                     // опциональный префикс URL, например случайный секретный путь
    "username": "",                    // опционально, включает вход по логину/паролю вместо/вместе с токеном
    "password_hash": ""
  },

  "fallback": {
    "enabled": false,
    "listen": "0.0.0.0:443",
    "target": "127.0.0.1:8080"         // куда перенаправляются неаутентифицированные TCP-пробы, например локальный nginx
  },

  "outbound": {
    "enabled": false,
    "protocol": "socks5",              // "socks5" или "http"
    "address": "127.0.0.1",
    "port": 9050,
    "default_action": "direct",        // "direct", "proxy" или "block"
    "rules": [
      { "domain_suffix": [".onion"], "action": "proxy" },
      { "ip_cidr": ["10.0.0.0/8"], "action": "block" }
    ]
  },

  "dns": {
    "enabled": true,
    "intercept_all_port53": false,
    "local_port": 50053,
    "doh_upstream": "https://cloudflare-dns.com/dns-query",
    "adblock_urls": ["https://raw.githubusercontent.com/StevenBlack/hosts/master/hosts"],
    "custom_domains": { "router.lan": "192.168.1.1" }
  }
}
```

| Поле | Тип | Описание |
|---|---|---|
| `listen` | строка или массив | Адрес(а) прослушивания UDP/UoT. Для одновременной привязки к нескольким адресам передайте массив (например, dual-stack IPv4/IPv6). |
| `access_keys` | массив | Каждый элемент — либо просто строка-ключ, либо `{access_key, name?, limit_bytes?}` для именованного пользователя с опциональным лимитом трафика. Требуется хотя бы один. |
| `transport` | объект | `mode`: `"udp"` (по умолчанию) или `"uot"` (UDP-over-TCP, см. [Дизайн протокола](Protocol-Design_ru)). `tcp_fragmentation`: дробит первый TCP-сегмент рукопожатия UoT, чтобы обойти анализ первого пакета DPI. |
| `api` | объект | Опциональный Management API — см. [API управления](Management-API_ru). Оставьте `enabled: false` или опустите блок, чтобы полностью отключить. |
| `fallback` | объект | Опциональный decoy-слушатель, перенаправляющий не-OSTP TCP-пробы на реальный бэкенд, так что активное сканирование находит обычный сайт. |
| `outbound` | объект | Опциональная цепочка исходящего трафика через upstream SOCKS5/HTTP-прокси, с маршрутизацией по правилам (`domain_suffix`/`ip_cidr`/`protocol`) в `proxy`, `direct` или `block`. |
| `dns` | объект | Опциональный встроенный DNS-резолвер для уже туннелированных клиентов (фильтрация AdBlock + форвардинг DoH + пользовательские переопределения). Это **не** транспорт DNS-туннелирования — см. [DNS-резолвер / DNS-туннелирование](DNS-Tunneling_ru), почему. |

---

## Конфигурация клиента (`"mode": "client"`)

```jsonc
{
  "mode": "client",
  "server": "IP_ВАШЕГО_СЕРВЕРА:50000",
  "access_key": "ВАШ_СЕКРЕТНЫЙ_КЛЮЧ",
  "mtu": 1140,
  "socks5_bind": "127.0.0.1:1088",     // двухрежимный: SOCKS5 и HTTP CONNECT на одном порту
  "debug": false,

  "transport": { "mode": "udp", "tcp_fragmentation": false },

  "tun": {
    "enable": false,
    "wintun_path": "./wintun.dll",     // только Windows
    "ipv4_address": "10.1.0.2/24",
    "dns": "1.1.1.1",
    "kill_switch": false
  },

  "exclude": {
    "domains": ["local.lan"],
    "ips": ["192.168.0.0/16"],
    "processes": ["steam.exe"]         // только Windows, сопоставление по владеющему TCP-соединением процессу
  },

  "mux": { "enabled": false, "sessions": 1 }
}
```

| Поле | Тип | Описание |
|---|---|---|
| `server` | строка | `host:port` сервера. |
| `access_key` | строка | Должен совпадать с одним из `access_keys` сервера. |
| `socks5_bind` | строка | Адрес локального входящего прокси. Говорит и по SOCKS5, и по HTTP CONNECT на одном порту, определяя протокол по первому байту. |
| `transport.mode` | строка | `"udp"` (по умолчанию) или `"uot"`. Для сетей, блокирующих или ограничивающих нераспознанный UDP, используйте `"uot"`. |
| `transport.tcp_fragmentation` | bool | Только для UoT — дробит TCP-сегмент рукопожатия на мелкие куски с задержками. Более тонкие настройки junk/фрагментации (`junk_pc`, `junk_ps`, `frag_chunk`, `frag_sleep` — см. [Дизайн протокола](Protocol-Design_ru)) сейчас зафиксированы внутри и не читаются из `config.json` клиентским путём CLI (2–5 junk-пакетов размером 100–1000 байт, куски по 2 байта с задержкой 2мс). |
| `tun.enable` | bool | Полносистемный VPN-режим через виртуальный TUN-адаптер вместо локального прокси. Требует повышенных прав. |
| `exclude` | объект | Прямая маршрутизация в обход туннеля: доменные суффиксы, диапазоны CIDR и (только Windows) имена процессов. Поддерживает горячую перезагрузку без переподключения. |
| `mux` | объект | Мультиплексирование на уровне сессии — запуск нескольких сессий OSTP параллельно. Отличается от всегда включённого поточечного мультиплексирования, которое уже позволяет одной сессии нести много проксируемых соединений; см. [Дизайн протокола](Protocol-Design_ru). |

---

## Конфигурация relay (`"mode": "relay"`)

Relay-узел аутентифицирует клиентов по списку ключей доступа целевого сервера (синхронизируемому периодически через Management API этого сервера) и слепо пересылает их уже зашифрованный трафик дальше, никогда его не расшифровывая — см. модель федерации в [`server.md`](https://github.com/ospab/ostp/blob/master/docs/ru/server.md).

```jsonc
{
  "mode": "relay",
  "listen": "0.0.0.0:50000",
  "upstream_tcp": "IP_ЦЕЛЕВОГО_СЕРВЕРА:50000",
  "upstream_udp": "IP_ЦЕЛЕВОГО_СЕРВЕРА:50000",
  "upstream_api_url": "http://IP_ЦЕЛЕВОГО_СЕРВЕРА:9090",
  "upstream_api_token": "ВАШ_API_ТОКЕН",
  "sync_interval_secs": 30,
  "debug": false
}
```

`upstream_api_token` должен совпадать с `api.token` целевого сервера. `upstream_api_url` должен быть доступен с relay-узла (подойдёт SSH-туннель, если API целевого сервера привязан к `127.0.0.1`).

---

## Вспомогательные команды CLI

```bash
./ostp                         # Использует config.json в текущей директории
./ostp --config /path/to.json  # Свой путь к конфигу
./ostp check                   # Проверить конфиг без запуска
./ostp gk                      # Сгенерировать новый ключ доступа
./ostp links                   # Вывести share-ссылки клиентов из серверного конфига
./ostp migrate                 # Принудительно мигрировать конфиг к текущей схеме
```

Полный список подкоманд — в [README на GitHub](https://github.com/ospab/ostp#cli-reference).

---

[← Установка](Installation_ru) | [API управления →](Management-API_ru)
