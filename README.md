# Tunnix

Proxy client for Android, built on [Xray](https://github.com/XTLS/Xray-core). Bring your own servers: Tunnix connects to the servers and subscriptions you add, and runs no servers of its own.

- Protocols: VLESS (REALITY, TLS, XTLS Vision), VMess, Trojan, Shadowsocks, Hysteria2, WireGuard, SOCKS, HTTP.
- Subscriptions with automatic updates; import from a link, QR code or the clipboard.
- Rule-based routing: domain, IP, country and per-app rules, rule sets, Proxy / Direct / Global modes.
- Proxy chains, automatic fallback, latency tests.
- Scenes: switch on, off or change mode by network (Wi-Fi name, mobile data).
- Home-screen widgets and a Quick Settings tile.
- English, Español, Русский, فارسی, 中文.

This repository holds releases, documentation and the issue tracker. The app's source code is not published here.

## Download

- [Google Play](https://play.google.com/store/apps/details?id=app.tunnix) (coming soon)
- [Releases](https://github.com/Ogstra/tunnix/releases): signed APKs. Pick `arm64-v8a` for almost every phone made after 2017; `universal` if unsure.

APKs from Releases and the Google Play build are signed with different keys, so one can't update the other: uninstall first to switch (export a backup in Settings before).

## Help

- [Report a bug or ask for a feature](https://github.com/Ogstra/tunnix/issues). In the app, Settings › About › Report a bug fills in versions and device info for you.
- [Privacy policy](https://ogstra.github.io/tunnix/privacy)

## Licenses

Tunnix uses Xray-core (MPL 2.0) and other open-source components; the full list is in the app under Settings › About › Third-party licenses.
