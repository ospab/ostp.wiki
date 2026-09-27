# Фильтрующий DNS

[English version](DNS-Tunneling)

> В адресе этой страницы осталось «DNS tunneling» ради старых ссылок. **DNS-туннеля в OSTP нет**: транспорт на базе `dnstt` был в старых
> версиях и удалён. Ссылки `ostp://...?type=dns` не работают. Для сетей, где блокируют UDP, используйте транспорт UoT или TLS.

У сервера есть фильтрующий DNS-резолвер для **подключённых клиентов** (крейт `ostp-dns`), похожий на AdGuard Home: списки блокировки, свои
правила, локальные имена, безопасный поиск. Трафик OSTP он не переносит, и снаружи туннеля он недоступен.

```bash
ostp dns enable                          # включить со списком AdGuard DNS filter
ostp dns status                          # что включено, списки, правила, вышестоящие резолверы
ostp dns list presets                    # adguard, adaway, stevenblack, oisd-small, hagezi-light
ostp dns list add oisd-small
ostp dns block tracker.example.com
ostp dns allow cdn.example.com
ostp dns rewrite add panel.ostp 10.1.0.1 # имя для панели внутри туннеля
ostp dns service block tiktok
ostp dns safesearch on
ostp dns upstream add tls://dns.quad9.net
ostp dns test ads.example.com            # какое правило решает судьбу имени
ostp dns disable [--intercept-only]
```

Когда фильтрация включена, через неё идёт любой способ, которым клиент ищет имена: обычный DNS на любой адрес сервер отвечает сам, DNS
через TCP перенаправляется, а DoT/DoQ и зашифрованный DNS к известным публичным резолверам запрещаются (`doh-bypass`), и приложения
переходят на отфильтрованный DNS. В панели есть страница DNS со статистикой, журналом запросов и всеми настройками.

Полный справочник: [раздел о встроенном DNS в docs/ru/server.md](https://github.com/ospab/ostp/blob/alpha/docs/ru/server.md#встроенный-dns-ostp-dns).

**Ограничения:** фильтрация идёт только по именам, поэтому приложение, которое подключается по IP-адресу или использует свой зашифрованный
DNS к резолверу, которого нет в списке, не фильтруется. Правила с регулярными выражениями и неизвестными модификаторами adblock
пропускаются (их число видно в `ostp dns status`).

---

[← Ссылки для подключения](Share-Links_ru) | [API управления →](Management-API_ru)
