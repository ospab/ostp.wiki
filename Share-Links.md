# Share Links

[Russian / Русский](Share-Links_ru)

## Format

```
ostp://ACCESS_KEY@HOST:PORT#LABEL
```

### Components

| Component | Required | Description |
|---|---|---|
| `ACCESS_KEY` | Yes | URL-encoded access key |
| `HOST` | Yes | Server hostname or IP |
| `PORT` | Yes | Server port |
| `LABEL` | No | URL-encoded server label |

### Examples

```
ostp://my-secret-key@example.com:50000#My%20Server
ostp://abc123@192.168.1.100:50000
ostp://complex%2Fkey%3Dwith%20special@server.com:443#Production
```

### Parsing Rules

1. Scheme must be `ostp://`
2. Access key is extracted from the `username` component of the URL
3. Host and port from the `host` component
4. Label (server name) from the `fragment` (`#`)

### Client Import

The OSTP GUI and CLI support importing share links:

- **GUI**: Paste into the import field on the Settings screen
- **CLI**: `ostp --import "ostp://key@host:port"`

---

[← Protocol Design](Protocol-Design) | [GUI Client →](GUI-Client)
