# Management API

[Русская версия](Management-API_ru)

The server's web panel is a single page that talks to a REST API. The same API is there for your scripts, bots and dashboards.

## Turning it on

```bash
ostp panel enable          # asks for a login and a password if none is set
ostp panel status          # address, path, how to open it, whether sign-in is set up
ostp panel token --new     # a static token for scripts
ostp panel set --bind 127.0.0.1:9090
```

This writes the `api` section:

```jsonc
"api": {
  "enabled": true,
  "bind": "127.0.0.1:9090",
  "webpath": "k3v9x",          // the panel is at /<webpath>/, the API at /<webpath>/api/; "/panel" when empty
  "username": "admin",
  "password_hash": "…",        // salted PBKDF2-SHA256, see `ostp panel passwd`
  "token": "…"                 // optional static token
}
```

Read this before exposing it:

- With no sign-in set (a username with a password hash, or a token), the API does not start at all, whatever `bind` is. Loopback is no
  protection: every client reaches the server's `127.0.0.1` through the tunnel as `10.1.0.1`. `ostp panel enable` asks for a sign-in.
- Keep `bind` on `127.0.0.1` and open the panel through the tunnel (`ostp dns rewrite add panel.ostp 10.1.0.1`, then
  `http://panel.ostp:<port>/<webpath>/` from a connected client), through an SSH tunnel, or behind your web server with TLS. The API itself
  speaks plain HTTP.
- The password is stored salted (PBKDF2-HMAC-SHA256, 300,000 rounds); at least 8 characters. A bare SHA-256 hash from an older version still signs in, and `ostp panel status` asks to set the password again. Failed sign-ins are limited per source address (10 a minute, an IPv6 client counts by its /64) and 200 a minute in total; past that, sign-in gets `429`.
- Up to 8 signed-in sessions exist at once; the oldest is dropped when a ninth signs in, and a session also ends after being idle or after a maximum age. `POST /logout` ends the session it is called with. Scripts should use the static token.

## Authentication

Send `Authorization: Bearer <token>`, where the token is either the static `api.token` or the session token from `POST /login`
(`{"username": "...", "password": "..."}` → `{"token": "..."}`). A wrong or missing token gets `401`.

Responses are JSON: `{"ok": true, "data": ...}` or `{"ok": false, "error": "..."}`.

## Endpoints

All paths below are relative to `/<webpath>/api` (default `/panel/api`).

| Method | Path | What it does |
|---|---|---|
| `GET` | `/server/status` | Version, uptime, users (total, active, online), connections |
| `GET` `PUT` | `/server/config` | Read or change the server config |
| `GET` `PUT` | `/server/info` | What the server tells its clients about itself (`server_info`: name, location, contact, about) |
| `GET` `POST` | `/users` | List users with traffic; create one (`access_key`, `name`, `limit_bytes`, all optional) |
| `POST` | `/users/bulk` | Create up to 1000 users (`count`, `limit_bytes`) |
| `GET` `PUT` `DELETE` | `/users/{key}` | One user: read, change, remove. A `PUT` leaves out what it does not mention (an explicit `null` clears it); users can have `expires_at` and `max_devices` |
| `PUT` | `/users/{key}/limit` | Set a traffic cap (`limit_bytes`, `null` removes it) |
| `POST` | `/users/{key}/sub-id` | Give the user a new subscription link; the old one stops working at once |
| `GET` `DELETE` | `/users/{key}/devices` | Devices that fetched the user's subscription; clear them |
| `DELETE` | `/users/{key}/devices/{hwid}` | Remove one device, freeing its slot |
| `POST` | `/users/{key}/reset` | Reset the user's counters |
| `GET` | `/users/{key}/share` | The user's `ostp://` links (UDP and, with a domain, TLS) |
| `POST` | `/qr` | A QR code for a text up to 2048 bytes |
| `GET` `PUT` | `/router/rules` | The outbound routing rules |
| `GET` `PUT` | `/overnet` | The `overnet` section and its state (see `ostp overnet`) |
| `GET` `POST` `DELETE` | `/audit` | An in-memory event log (cleared on restart) |
| `GET` | `/dns/stats`, `/dns/meta`, `/dns/settings` | DNS statistics, available lists and services, settings |
| `GET` `DELETE` | `/dns/log` | The DNS query log |
| `PUT` | `/dns/settings` | Change DNS settings, applied at once |
| `POST` | `/dns/update`, `/dns/test` | Download the lists now; test a name |
| `POST` | `/login`, `/logout` | Sign in with username and password; end the session |
| `GET` | `/subscribe/{key}` | A client config for one key; no token: the key itself authenticates |

`/subscribe/{key}` returns a ready client config as JSON (with `server_pk` when the server has a key, so the profile is v6), over TLS when the server has a domain (`?transport=udp` for the UDP one). With
`Accept: text/plain` it returns `{"ok": true, "data": "ostp://...", "links": {"udp": ..., "tls": ...}}`. It is not the same as the
[subscription links](TLS-and-Domains#subscriptions) (`ostp sub`), which are served on the domain with their own tokens.

## Examples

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

[← Filtering DNS](Filtering-DNS) | [Protocol Design →](Protocol-Design)
