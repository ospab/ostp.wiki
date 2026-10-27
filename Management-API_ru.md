# API управления

[English version](Management-API)

Веб-панель сервера — одна страница, которая работает через REST API. Тот же API доступен вашим скриптам, ботам и дашбордам.

## Как включить

```bash
ostp panel enable          # спросит логин и пароль, если их нет
ostp panel status          # адрес, путь, как открыть, настроен ли вход
ostp panel token --new     # постоянный токен для скриптов
ostp panel set --bind 127.0.0.1:9090
```

Это записывает раздел `api`:

```jsonc
"api": {
  "enabled": true,
  "bind": "127.0.0.1:9090",
  "webpath": "k3v9x",          // панель на /<webpath>/, API на /<webpath>/api/; если пусто — "/panel"
  "username": "admin",
  "password_hash": "…",        // PBKDF2-SHA256 с солью, см. `ostp panel passwd`
  "token": "…"                 // необязательный постоянный токен
}
```

Прочитайте, прежде чем открывать наружу:

- Если вход не задан (имя с хешем пароля или токен), API не запускается вовсе, каким бы ни был `bind`. Loopback не защищает: каждый
  клиент достаёт до `127.0.0.1` сервера через туннель как `10.1.0.1`. `ostp panel enable` спрашивает вход.
- Держите `bind` на `127.0.0.1` и открывайте панель через туннель (`ostp dns rewrite add panel.ostp 10.1.0.1`, затем
  `http://panel.ostp:<порт>/<webpath>/` с подключённого клиента), через SSH-туннель или за своим веб-сервером с TLS. Сам API говорит по
  обычному HTTP.
- Пароль хранится с солью (PBKDF2-HMAC-SHA256, 300 000 раундов); не короче 8 символов. Голый SHA-256 из старой версии по-прежнему принимается, а `ostp panel status` просит задать пароль заново. Неудачные входы ограничены 10 в минуту на весь сервер; дальше любой вход получает `429`, даже с верным паролем.
- Одновременно существует только один сеанс входа: новый вход завершает предыдущий. Скриптам лучше использовать постоянный токен.

## Авторизация

Передавайте `Authorization: Bearer <токен>`, где токен — либо постоянный `api.token`, либо токен сеанса из `POST /login`
(`{"username": "...", "password": "..."}` → `{"token": "..."}`). Без токена или с неверным — `401`.

Ответы в JSON: `{"ok": true, "data": ...}` или `{"ok": false, "error": "..."}`.

## Эндпоинты

Пути ниже — относительно `/<webpath>/api` (по умолчанию `/panel/api`).

| Метод | Путь | Что делает |
|---|---|---|
| `GET` | `/server/status` | Версия, время работы, пользователи (всего, активные, в сети), соединения |
| `GET` `PUT` | `/server/config` | Прочитать или изменить конфиг сервера |
| `GET` `POST` | `/users` | Список пользователей с трафиком; создать (`access_key`, `name`, `limit_bytes`, всё необязательно) |
| `POST` | `/users/bulk` | Создать до 1000 пользователей (`count`, `limit_bytes`) |
| `GET` `PUT` `DELETE` | `/users/{key}` | Один пользователь: прочитать, изменить, удалить |
| `PUT` | `/users/{key}/limit` | Ограничение трафика (`limit_bytes`, `null` снимает) |
| `POST` | `/users/{key}/reset` | Сбросить счётчики пользователя |
| `GET` | `/users/{key}/share` | Ссылки `ostp://` пользователя (UDP и, при наличии домена, TLS) |
| `POST` | `/qr` | QR-код для текста до 2048 байт |
| `GET` `PUT` | `/router/rules` | Правила исходящей маршрутизации |
| `GET` `POST` `DELETE` | `/audit` | Журнал событий в памяти (очищается при перезапуске) |
| `GET` | `/dns/stats`, `/dns/meta`, `/dns/settings` | Статистика DNS, доступные списки и сервисы, настройки |
| `GET` `DELETE` | `/dns/log` | Журнал DNS-запросов |
| `PUT` | `/dns/settings` | Изменить настройки DNS, применяются сразу |
| `POST` | `/dns/update`, `/dns/test` | Скачать списки сейчас; проверить имя |
| `POST` | `/login` | Вход по логину и паролю |
| `GET` | `/subscribe/{key}` | Готовый конфиг клиента для одного ключа; без токена: авторизует сам ключ |

`/subscribe/{key}` возвращает готовый конфиг клиента в JSON — через TLS, если у сервера есть домен (`?transport=udp` для UDP-варианта).
С `Accept: text/plain` возвращает `{"ok": true, "data": "ostp://...", "links": {"udp": ..., "tls": ...}}`. Это не то же самое, что
[ссылки подписки](TLS-and-Domains_ru) (`ostp sub`): их отдаёт домен со своими токенами.

## Примеры

```bash
API=http://127.0.0.1:9090/panel/api
T="Authorization: Bearer $TOKEN"

curl -s -H "$T" $API/server/status
curl -s -H "$T" $API/users
curl -s -H "$T" -H "Content-Type: application/json" -d '{"name":"alice","limit_bytes":10737418240}' $API/users
curl -s -H "$T" -X PUT -H "Content-Type: application/json" -d '{"limit_bytes":null}' $API/users/$KEY/limit
curl -s -H "$T" -X DELETE $API/users/$KEY
curl -s -H "$T" $API/users/$KEY/share
```

---

[← Фильтрующий DNS](Filtering-DNS_ru) | [Устройство протокола →](Protocol-Design_ru)
