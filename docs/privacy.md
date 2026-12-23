---
title: Privacy policy
---

# Tunnix privacy policy

Last updated: December 23, 2026

Tunnix is a proxy client: it routes your device's traffic through servers that **you** add. The developer runs no servers, has no user accounts, and receives no data from the app.

## What the developer collects

Nothing. Tunnix has no analytics, no advertising, no crash-reporting service and no account system. Nothing you do in the app is sent to the developer.

## Data that stays on your device

Your servers, subscriptions, rules, settings and connection logs are stored only on your device, in the app's private storage. Android cloud backup is turned off for Tunnix, so they are not copied to Google Drive. You can export a backup file yourself from Settings; where you keep it is up to you.

While connected, Data › Recent requests lists the last sites your device reached. That list is kept in memory only and is erased when you disconnect.

## Network connections the app makes

- **Your traffic** goes to the servers you configured, according to your routing rules. Those servers are run by you or by whoever gave you the subscription, and their operators' own privacy policies apply. Tunnix does not inspect or store the content of your traffic.
- **Subscription and rule-set updates** are downloaded from the URLs you added. Unless you turn off Settings › Subscriptions › Identify this device to providers, subscription requests include a device ID, the device model and the Android and app versions, which some providers need to count devices.
- **Latency tests** request `https://www.gstatic.com/generate_204` (Google) through each server, unless you set a different test URL in Settings.
- **Update check** (APKs from GitHub only): once a day, when you open the app, it asks `api.github.com` for the latest version. The request carries no identifier; GitHub sees your IP address, as with any visit to its site. Turn it off in Settings › About › Check for updates daily.
- **DNS**: by default, encrypted DNS queries go to Cloudflare (`1.1.1.1`) through your server, and direct DNS queries to Google (`8.8.8.8`). Subscription addresses are looked up through encrypted DNS at Cloudflare. You can change all of them.

## Permissions

- **VPN**: needed to route your device's traffic through your servers.
- **Camera**: only to scan QR codes with server or subscription links. Images are processed on the device and never saved or sent.
- **Location**: Android only reveals the name of the Wi-Fi network you are on to apps with location permission. Tunnix reads the Wi-Fi name to apply your Scenes and never reads your location.
- **Installed apps**: to let you choose which apps use the proxy, and to apply per-app rules. The list never leaves your device.
- **Notifications**: to show connection status and speed.

## Bug reports

If you choose to send a report from Settings › About › Report a bug, the app opens a GitHub issue form or the share sheet with your description, the app and Android versions, the device model and, if you tick Attach log, a log in which server addresses and credentials are masked. You see and can edit everything before sending, and nothing is sent unless you send it.

## Children

Tunnix is not directed at children under 13.

## Changes

Changes to this policy are published on this page, with a new date above.

## Contact

Open an issue at [github.com/Ogstra/tunnix/issues](https://github.com/Ogstra/tunnix/issues).
