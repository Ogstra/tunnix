# Tunnix

Proxy client for Android, built on [Xray](https://github.com/XTLS/Xray-core). Bring your own servers: Tunnix connects to the servers and subscriptions you add, and runs no servers of its own.

- Protocols: VLESS (REALITY, TLS, XTLS Vision, XHTTP), VMess, Trojan, Shadowsocks, Hysteria2, WireGuard, SOCKS, HTTP.
- Subscriptions with automatic updates; import from a link, QR code or the clipboard.
- Rule-based routing: domain, IP, country and per-app rules, rule sets, Config / Proxy / Direct modes.
- Proxy chains, automatic fallback, latency tests.
- Recent requests: the rule and server each connection used.
- Scenes: switch on, off or change mode by network (Wi-Fi name, mobile data).
- Home-screen widgets and a Quick Settings tile.
- English, Español, Русский, فارسی, 中文.

This repository holds releases, documentation and the issue tracker. The app's source code is not published here.

## Download

Get the signed APK from [Releases](https://github.com/Ogstra/tunnix/releases/latest). Pick `arm64-v8a` for almost every phone made after 2017; `universal` if unsure. Android 7.0 or later.

- **Updates:** the app checks for a new version once a day and shows a link to it (Settings › About). You can also follow this repository with [Obtainium](https://github.com/ImranR98/Obtainium).
- **Verify a download:** compare it with `SHA256SUMS` in the release. Every APK is signed with the certificate with SHA-256 `56f15fd4dd5ee7d57dfcdb05332e6290717c62c62e2c6fd25b5cba3271384f9c` (`apksigner verify --print-certs <file>.apk`).
- **Coming from the Google Play test:** that copy is signed with a different key. Export a backup (Data › Backup), uninstall it, then install the APK and restore the backup.

## Help

- [Report a bug or ask for a feature](https://github.com/Ogstra/tunnix/issues). In the app, Settings › About › Report a bug fills in versions and device info for you.
- [Privacy policy](https://ogstra.github.io/tunnix/privacy)

## Licenses

Tunnix uses Xray-core (MPL 2.0) and other open-source components; the full list is in the app under Settings › About › Third-party licenses.
