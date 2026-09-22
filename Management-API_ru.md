# API управления

[English version](Management-API)

OSTP включает встроенный REST API для удалённого управления сервером. Он позволяет сторонним панелям (например, 3x-ui), Telegram-ботам и пользовательским дашбордам управлять пользователями, отслеживать трафик и контролировать сервер.

---

## Включение API

Добавьте блок `api` в серверный `config.json` (полную форму серверного конфига см. в [Конфигурации](Configuration_ru)):

```jsonc
{
  "mode": "server",
  "listen": "0.0.0.0:50000",
  "access_keys": ["ВАШ_СЕКРЕТНЫЙ_КЛЮЧ"],
  "api": {
    "enabled": true,
    "bind": "127.0.0.1:9090",
    "token": "ваш-секретный-токен",
    "webpath": "",
    "username": "",
    "password_hash": ""
  }
}
```

| Поле | Тип | По умолчанию | Описание |
|---|---|---|---|
| `enabled` | bool | `false` | Включает слушатель API. |
| `bind` | строка | обязательное | Адрес, на котором слушает API (например `"127.0.0.1:9090"`). |
| `token` | строка | `null` | Статический Bearer-токен. Также используется как общий секрет для федерации relay-узлов (см. [Конфигурацию](Configuration_ru)). |
| `webpath` | строка | `""` | Опциональный префикс URL, под которым монтируются все маршруты (например, случайный секретный путь вместо `/panel` по умолчанию). |
| `username` / `password_hash` | строка | `""` | Опциональные учётные данные для входа по сессионному токену через `POST /login`, как альтернатива статическому токену или дополнение к нему. |

> **Безопасность**: в production установите надёжный `token` (или логин/пароль). Если не настроено ни то, ни другое, API принимает любой запрос, достигший адреса привязки — привяжите к `127.0.0.1` и поставьте перед ним reverse-прокси с TLS для удалённого доступа.

---

## Аутентификация

Два механизма, любой из которых удовлетворяет заголовку `Authorization: Bearer <значение>` на всех маршрутах, кроме `/subscribe/{key}`:

1. **Статический токен** — задаётся в `api.token`; отправляется напрямую как значение Bearer.
2. **Вход по логину/паролю** — `POST /login` с `{"username": "...", "password": "..."}` возвращает `{"token": "..."}` (сервер хеширует присланный пароль через SHA-256 и сравнивает с `password_hash` за постоянное время); полученный токен используется как значение Bearer в последующих запросах.

```
Authorization: Bearer ваш-секретный-токен
```

Запросы без валидного токена получают `401 Unauthorized`.

---

## Эндпоинты

Все маршруты ниже монтируются под `/panel` по умолчанию, либо под `/{webpath}`, если он задан.

| Метод | Путь | Описание |
|---|---|---|
| `GET` | `/server/status` | Версия сервера, аптайм, количество пользователей. |
| `GET` / `PUT` | `/server/config` | Чтение или обновление работающей конфигурации сервера. |
| `GET` | `/users` | Список всех пользователей со статистикой трафика. |
| `POST` | `/users` | Создать пользователя (опционально с выбранным ключом и/или `limit_bytes`). |
| `POST` | `/users/bulk` | Сгенерировать до 1000 новых ключей доступа за один вызов. |
| `GET` | `/users/{key}` | Статистика одного пользователя. |
| `PUT` | `/users/{key}` | Обновить поля пользователя. |
| `DELETE` | `/users/{key}` | Удалить пользователя и отозвать его ключ доступа. |
| `PUT` | `/users/{key}/limit` | Установить (или снять, передав `null`) лимит трафика пользователя. |
| `POST` | `/users/{key}/reset` | Обнулить `bytes_up`/`bytes_down`/`connections`. |
| `POST` | `/login` | Обменять логин/пароль на сессионный Bearer-токен. |
| `GET` | `/audit` | Список записей аудит-лога. |
| `POST` | `/audit` | Добавить запись в аудит-лог. |
| `DELETE` | `/audit` | Очистить аудит-лог. |
| `GET` / `PUT` | `/router/rules` | Чтение или замена правил исходящей маршрутизации сервера (см. [Конфигурацию](Configuration_ru) → `outbound.rules`). |
| `GET` | `/subscribe/{key}` | Готовая конфигурация клиента или share-ссылка для одного ключа доступа. **Без Bearer-токена** — сам ключ доступа аутентифицирует запрос. |

---

## Примеры

### cURL

```bash
# Статус сервера
curl -s -H "Authorization: Bearer mytoken" \
  http://127.0.0.1:9090/panel/api/server/status | jq

# Список пользователей
curl -s -H "Authorization: Bearer mytoken" \
  http://127.0.0.1:9090/panel/api/users | jq

# Создать пользователя с лимитом 10 ГБ
curl -s -X POST \
  -H "Authorization: Bearer mytoken" \
  -H "Content-Type: application/json" \
  -d '{"limit_bytes": 10737418240}' \
  http://127.0.0.1:9090/panel/api/users | jq

# Удалить пользователя
curl -s -X DELETE \
  -H "Authorization: Bearer mytoken" \
  http://127.0.0.1:9090/panel/api/users/c8a6fde902b4e23910cde882b7cf1612

# Установить лимит 5 ГБ
curl -s -X PUT \
  -H "Authorization: Bearer mytoken" \
  -H "Content-Type: application/json" \
  -d '{"limit_bytes": 5368709120}' \
  http://127.0.0.1:9090/panel/api/users/c8a6fde902b4e23910cde882b7cf1612/limit

# Сброс счётчиков
curl -s -X POST \
  -H "Authorization: Bearer mytoken" \
  http://127.0.0.1:9090/panel/api/users/c8a6fde902b4e23910cde882b7cf1612/reset

# Массовая генерация 20 новых ключей
curl -s -X POST \
  -H "Authorization: Bearer mytoken" \
  -H "Content-Type: application/json" \
  -d '{"count": 20}' \
  http://127.0.0.1:9090/panel/api/users/bulk
```

> Замените `/panel` в URL на ваш `api.webpath`, если он задан.

### Python

```python
import requests

API = "http://127.0.0.1:9090/panel/api"
TOKEN = "ваш-секретный-токен"
HEADERS = {"Authorization": f"Bearer {TOKEN}"}

# Список пользователей
users = requests.get(f"{API}/users", headers=HEADERS).json()
for user in users["data"]["users"]:
    print(f"Ключ: {user['key'][:8]}... | Вх.{user['bytes_up']} Исх.{user['bytes_down']}")

# Создать пользователя
resp = requests.post(f"{API}/users", headers=HEADERS,
                     json={"limit_bytes": 10 * 1024**3})
print(f"Новый ключ: {resp.json()['data']['key']}")
```

---

## Интеграция с панелями

API спроектирован для совместимости с архитектурой панелей вроде **3x-ui** и **RemnaWave**. Типичная интеграция:

1. Вызывает `POST /users` для создания ключей доступа новым подписчикам.
2. Периодически опрашивает `GET /users` для отслеживания потребления трафика.
3. Использует `PUT /users/{key}/limit` для установки квот.
4. Вызывает `DELETE /users/{key}` при истечении подписки.
5. Опционально пишет в `POST /audit`, чтобы вести человекочитаемый журнал событий рядом со своими логами.

---

## API подписки

### Получение конфигурации клиента

```
GET /subscribe/{access_key}
```

Возвращает готовую конфигурацию клиента для данного ключа доступа. **Bearer-токен не требуется** — сам ключ доступа аутентифицирует запрос.

**Ответ по умолчанию** (`Accept: application/json`):
```json
{
  "ok": true,
  "data": {
    "mode": "client",
    "server": "example.com:50000",
    "access_key": "c8a6fde902b4e23910cde882b7cf1612",
    "socks5_bind": "127.0.0.1:1088",
    "tun": {"enable": false, "dns": "1.1.1.1"},
    "mux": {"enabled": false, "sessions": 1},
    "debug": false
  }
}
```

**Ответ в виде ссылки** (`Accept: text/plain`):
```
ostp://c8a6fde902b4e23910cde882b7cf1612@example.com:50000
```

### Примеры

```bash
# Получить конфиг клиента
curl -s http://127.0.0.1:9090/panel/api/subscribe/c8a6fde902b4e23910cde882b7cf1612 | jq

# Получить share-ссылку
curl -s -H "Accept: text/plain" \
  http://127.0.0.1:9090/panel/api/subscribe/c8a6fde902b4e23910cde882b7cf1612
```

---

[← Конфигурация](Configuration_ru) | [Протокол →](Protocol-Design_ru)
