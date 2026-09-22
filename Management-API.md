# Management API

[Russian / Русский](Management-API_ru)

OSTP includes a built-in REST API for remote server management. This lets third-party panels (like 3x-ui), Telegram bots, and custom dashboards manage users, monitor traffic, and control the server.

---

## Enabling the API

Add an `api` block to your server `config.json` (see [Configuration](Configuration) for the full server config shape):

```jsonc
{
  "mode": "server",
  "listen": "0.0.0.0:50000",
  "access_keys": ["YOUR_SECRET_KEY"],
  "api": {
    "enabled": true,
    "bind": "127.0.0.1:9090",
    "token": "your-secret-api-token",
    "webpath": "",
    "username": "",
    "password_hash": ""
  }
}
```

| Field | Type | Default | Description |
|---|---|---|---|
| `enabled` | bool | `false` | Turns the API listener on. |
| `bind` | string | required | Address the API listens on (e.g. `"127.0.0.1:9090"`). |
| `token` | string | `null` | Static Bearer token. Also used as the shared secret for relay-node federation (see [Configuration](Configuration)). |
| `webpath` | string | `""` | Optional URL prefix all routes are mounted under (e.g. a random secret path instead of the default `/panel`). |
| `username` / `password_hash` | string | `""` | Optional login credentials for session-token auth via `POST /login`, as an alternative or addition to a static token. |

> ⚠️ **Security**: set a strong `token` (or username/password) in production. If neither is configured, the API accepts any request that can reach the bind address — bind to `127.0.0.1` and put a reverse proxy with TLS in front of it for remote access.

---

## Authentication

Two mechanisms, either of which satisfies `Authorization: Bearer <value>` on every route except `/subscribe/{key}`:

1. **Static token** — set in `api.token`; send it directly as the Bearer value.
2. **Username/password login** — `POST /login` with `{"username": "...", "password": "..."}` returns `{"token": "..."}` (the server hashes the submitted password with SHA-256 and compares it to `password_hash` in constant time); use that token as the Bearer value for subsequent requests.

```
Authorization: Bearer your-secret-api-token
```

Requests without a valid token receive `401 Unauthorized`.

---

## Endpoints

All routes below are mounted under `/panel` by default, or under `/{webpath}` if you set one.

| Method | Path | Description |
|---|---|---|
| `GET` | `/server/status` | Server version, uptime, user count. |
| `GET` / `PUT` | `/server/config` | Read or update the running server configuration. |
| `GET` | `/users` | List all users with traffic statistics. |
| `POST` | `/users` | Create a user (optionally with a chosen key and/or `limit_bytes`). |
| `POST` | `/users/bulk` | Generate up to 1000 new access keys in one call. |
| `GET` | `/users/{key}` | Get one user's stats. |
| `PUT` | `/users/{key}` | Update a user's fields. |
| `DELETE` | `/users/{key}` | Remove a user and revoke their access key. |
| `PUT` | `/users/{key}/limit` | Set (or clear, with `null`) a user's traffic cap. |
| `POST` | `/users/{key}/reset` | Reset `bytes_up`/`bytes_down`/`connections` to zero. |
| `POST` | `/login` | Exchange username/password for a session Bearer token. |
| `GET` | `/audit` | List audit log entries. |
| `POST` | `/audit` | Append an audit log entry. |
| `DELETE` | `/audit` | Clear the audit log. |
| `GET` / `PUT` | `/router/rules` | Read or replace the server's outbound routing rules (see [Configuration](Configuration) → `outbound.rules`). |
| `GET` | `/subscribe/{key}` | Ready-to-use client config or share link for one access key. **No Bearer token** — the access key itself authenticates the request. |

---

## Examples

### cURL

```bash
# Server status
curl -s -H "Authorization: Bearer mytoken" \
  http://127.0.0.1:9090/panel/api/server/status | jq

# List all users
curl -s -H "Authorization: Bearer mytoken" \
  http://127.0.0.1:9090/panel/api/users | jq

# Create user with 10 GB limit
curl -s -X POST \
  -H "Authorization: Bearer mytoken" \
  -H "Content-Type: application/json" \
  -d '{"limit_bytes": 10737418240}' \
  http://127.0.0.1:9090/panel/api/users | jq

# Delete user
curl -s -X DELETE \
  -H "Authorization: Bearer mytoken" \
  http://127.0.0.1:9090/panel/api/users/c8a6fde902b4e23910cde882b7cf1612

# Set 5 GB limit
curl -s -X PUT \
  -H "Authorization: Bearer mytoken" \
  -H "Content-Type: application/json" \
  -d '{"limit_bytes": 5368709120}' \
  http://127.0.0.1:9090/panel/api/users/c8a6fde902b4e23910cde882b7cf1612/limit

# Reset counters
curl -s -X POST \
  -H "Authorization: Bearer mytoken" \
  http://127.0.0.1:9090/panel/api/users/c8a6fde902b4e23910cde882b7cf1612/reset

# Bulk-generate 20 new keys
curl -s -X POST \
  -H "Authorization: Bearer mytoken" \
  -H "Content-Type: application/json" \
  -d '{"count": 20}' \
  http://127.0.0.1:9090/panel/api/users/bulk
```

> Adjust `/panel` in the URL to match your `api.webpath` if you set one.

### Python

```python
import requests

API = "http://127.0.0.1:9090/panel/api"
TOKEN = "your-secret-api-token"
HEADERS = {"Authorization": f"Bearer {TOKEN}"}

# List users
users = requests.get(f"{API}/users", headers=HEADERS).json()
for user in users["data"]["users"]:
    print(f"Key: {user['key'][:8]}... | ↑{user['bytes_up']} ↓{user['bytes_down']}")

# Create user
resp = requests.post(f"{API}/users", headers=HEADERS,
                     json={"limit_bytes": 10 * 1024**3})
print(f"New key: {resp.json()['data']['key']}")
```

---

## Integration with Panels

The API is designed to be compatible with panel architectures like **3x-ui** and **RemnaWave**. A panel integration typically:

1. Calls `POST /users` to create access keys for new subscribers.
2. Periodically polls `GET /users` for traffic consumption.
3. Uses `PUT /users/{key}/limit` to enforce data caps.
4. Calls `DELETE /users/{key}` when a subscription expires.
5. Optionally writes to `POST /audit` to keep a human-readable event trail alongside its own logs.

---

## Subscription API

### Get Client Configuration

```
GET /subscribe/{access_key}
```

Returns a ready-to-use client configuration for the given access key. **No Bearer token required** — the access key itself authenticates the request.

**Default response** (`Accept: application/json`):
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

**Share link response** (`Accept: text/plain`):
```
ostp://c8a6fde902b4e23910cde882b7cf1612@example.com:50000
```

### Examples

```bash
# Get client config JSON
curl -s http://127.0.0.1:9090/panel/api/subscribe/c8a6fde902b4e23910cde882b7cf1612 | jq

# Get share link
curl -s -H "Accept: text/plain" \
  http://127.0.0.1:9090/panel/api/subscribe/c8a6fde902b4e23910cde882b7cf1612
```

---

[← Configuration](Configuration) | [Protocol Design →](Protocol-Design)
