# Конфигурация

[English version](Configuration)

OSTP читает один JSON-файл, комментарии `//` допускаются. Поле `"mode"` определяет, какой он формы: `"server"`, `"client"` или `"relay"`.
Путь по умолчанию — `/etc/ostp/config.json` на Linux и `config.json` в текущей папке на Windows; другой файл задаётся через `--config`.

```bash
ostp init server       # шаблон с комментариями (также client, relay)
ostp check             # проверить файл и вывести сводку
ostp migrate --dry-run # показать, как обновится старый файл
```

Руками файл правят редко. `ostp setup`, `ostp cert`, `ostp sub`, `ostp panel` и `ostp dns` сами пишут свои разделы, проверяют их,
сохраняют `config.json.bak` и перезапускают службу. Отсутствующие разделы и поля означают «по умолчанию».

Общие поля верхнего уровня: `mode`, `config_version` (2 у файлов от 0.4.6 и новее), `log_level` (`error`, `warn`, `info`, `debug`, `trace`).

---

## Сервер

```jsonc
{
  "mode": "server",
  "config_version": 2,
  "listen": ["0.0.0.0:50000", "[::]:50000"],   // один адрес или список; на каждом и UDP, и TCP
  "access_keys": [
    "0123456789abcdef0123456789abcdef",          // просто ключ
    { "access_key": "fedcba...", "name": "alice", "limit_bytes": 10737418240 }
  ],
  "bind_ip": "203.0.113.10",                     // необязательно: исходный адрес для исходящих соединений
  "debug": false,

  "outbound": { ... },       // необязательно: вышестоящий прокси и правила
  "api": { ... },            // веб-панель и REST API: через `ostp panel`
  "fallback": { ... },       // необязательно: приманка для TCP не от OSTP
  "domain": "vpn.example.com",
  "tls": { ... },            // TLS на 443 и сертификаты: через `ostp cert`
  "subscription": { ... },   // ссылки подписки: через `ostp sub`
  "dns": { ... }             // фильтрующий DNS для клиентов: через `ostp dns`
}
```

| Поле | Значение |
|---|---|
| `listen` | Где слушает OSTP. Каждый адрес принимает и UDP, и TCP (UoT, а при настройке — TLS и HTTP upgrade). Если перед OSTP стоит веб-сервер, добавьте для него `127.0.0.1:50000`; с 0.4.6-beta.5 порядок адресов не важен. |
| `access_keys` | Пользователи. Строка или объект с `name` и необязательным ограничением трафика `limit_bytes`. Ключи создаёт `ostp gk`. |
| `bind_ip` | Исходный адрес, с которого сервер отправляет трафик в интернет (серверы с несколькими адресами). |
| `outbound` | См. ниже. |
| `api` | `enabled`, `bind` (например `127.0.0.1:9090`), `webpath`, `username`, `password_hash`, `token`. См. [API управления](Management-API_ru) и `ostp panel`. |
| `fallback` | `enabled`, `listen`, `target`: дополнительный TCP-порт, который всё, что не OSTP, отдаёт на `target` (настоящий сайт). |
| `domain`, `tls` | Домен сервера для ссылок и TLS на 443. См. [Домены и TLS](TLS-and-Domains_ru). |
| `subscription` | `enabled`, `path`, `name`, `update_interval_hours`, `include`. Нужен домен с TLS. Управляется через `ostp sub`. |
| `dns` | Фильтрующий резолвер. Управляется через `ostp dns`; см. [Фильтрующий DNS](Filtering-DNS_ru). |

### Outbound: вышестоящий прокси и правила

```jsonc
"outbound": {
  "enabled": true,
  "protocol": "socks5",             // "socks5" или "http"
  "address": "127.0.0.1",
  "port": 9050,
  "username": "", "password": "",   // только SOCKS5, необязательно
  "default_action": "direct",       // "proxy", "direct" или "block"
  "rules": [
    { "domain_suffix": [".onion"], "action": "proxy" },
    { "ip_cidr": ["10.0.0.0/8"], "action": "block" },
    { "domain_suffix": [".example"], "action": "direct", "send_from": "203.0.113.11" }
  ]
}
```

Правила проверяются по порядку, решает первое совпавшее. `send_from` отправляет этот трафик с заданного локального адреса. Правила можно
читать и заменять через API (`/router/rules`).

---

## Клиент

```jsonc
{
  "mode": "client",
  "config_version": 2,
  "server": "vpn.example.com:443",
  "access_key": "0123456789abcdef0123456789abcdef",
  "socks5_bind": "127.0.0.1:1088",   // SOCKS5 и HTTP-прокси на одном порту
  "mtu": 1140,
  "debug": false,

  "transport": {
    "mode": "uot",                   // "udp" (по умолчанию) или "uot"
    "tls": true,                     // UoT внутри TLS; нужен домен на сервере
    "tls_sni": "",                   // пусто: хост из "server"
    "tls_insecure": false,           // не для реального использования
    "ws_path": "/secret-path"        // если перед OSTP стоит nginx/Apache/Caddy
  },

  "tun": { "enable": false, "dns": "1.1.1.1", "kill_switch": false },
  "exclude": { "domains": ["example.ru"], "ips": ["192.168.0.0/16"], "processes": ["steam.exe"] },
  "mux": { "enabled": false, "sessions": 1 }
}
```

| Поле | Значение |
|---|---|
| `server` | `хост:порт`. С TLS хостом должен быть домен: он идёт в SNI и заголовок `Host`. |
| `access_key` | Один из ключей сервера. |
| `socks5_bind` | Адрес локального прокси; SOCKS5 и HTTP CONNECT различаются по первому байту. На Windows в режиме прокси сюда направляется системный прокси. |
| `mtu` | Верхняя граница размера пакета OSTP вместе с паддингом, по умолчанию 1140. Уменьшите, если в вашей сети теряются большие пакеты. |
| `transport.mode` | `udp` или `uot`. `uot` — где незнакомый UDP блокируют или режут. |
| `transport.tls`, `tls_sni`, `tls_insecure`, `ws_path` | Транспорт TLS, см. [Домены и TLS](TLS-and-Domains_ru). |
| `transport.tcp_fragmentation`, `frag_chunk`, `frag_sleep` | UoT без TLS: начало первого кадра режется на записи по `frag_chunk` байт с паузой `frag_sleep` мс (по умолчанию 2 и 2). |
| `transport.junk_pc`, `junk_ps` | UoT без TLS: диапазоны числа и размера мусорных кадров перед хэндшейком (по умолчанию `[2, 5]` и `[100, 1000]`). |
| `transport.ttl_desync`, `ttl_desync_ttl`, `ttl_desync_count`, `ttl_desync_auto` | UDP: пакеты-приманки с малым TTL перед хэндшейком; они умирают до сервера, но могут сбить фильтр по пути. По умолчанию выключено. |
| `tun.enable` | VPN для всей системы через TUN-адаптер вместо прокси. Нужны права администратора/root (приложения используют помощник). |
| `tun.dns`, `tun.kill_switch` | DNS для TUN-адаптера; kill switch блокирует трафик мимо туннеля, пока тот не поднят. |
| `exclude` | Трафик мимо туннеля: суффиксы доменов, диапазоны IP и на Windows и Linux имена процессов. Изменения применяются без переподключения. |
| `mux` | Несколько сессий OSTP параллельно. Для множества соединений не нужен (одна сессия и так несёт все); лишь распределяет нагрузку и потери. |

Шаблоны `ostp init client` всё ещё содержат `tun.wintun_path` и `tun.ipv4_address`; оба игнорируются, `ostp migrate` их удаляет.

---

## Ретранслятор

Ретранслятор пересылает зашифрованный трафик клиентов на один целевой сервер, не расшифровывая его. Ключей у него нет, сессии проверяет
целевой сервер. Полезен, когда до целевого сервера нельзя достучаться напрямую.

```jsonc
{
  "mode": "relay",
  "config_version": 2,
  "listen": "0.0.0.0:50000",
  "upstream_tcp": "TARGET_SERVER:50000",
  "upstream_udp": "TARGET_SERVER:50000"
}
```

Клиенты указывают адрес ретранслятора и ключ целевого сервера. `upstream_api_url`, `upstream_api_token` и `sync_interval_secs` из старых
конфигов игнорируются; `ostp migrate` их удаляет.

---

## Версии конфига и `ostp migrate`

Файлы от 0.4.6 и новее содержат `"config_version": 2`. Старые (плоские конфиги до 0.4.5 и модульный формат клиента 0.3.x с
`inbounds`/`outbounds`/`routing`) по-прежнему работают и пишут предупреждение при запуске. `ostp migrate` обновляет их: перечисляет каждую
добавленную, удалённую и изменённую настройку, предупреждает о незнакомых ключах (опечатки, с подсказкой), не удаляя их, и отказывается
работать с файлами от более новой версии. Сама программа миграцию никогда не делает. В переписанном файле нет комментариев; они
остаются в резервной копии.

---

[← Установка](Installation_ru) | [Домены и TLS →](TLS-and-Domains_ru)
