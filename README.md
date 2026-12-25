<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 600px)" srcset="./assets/hero-mobile-dark.svg" />
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
  <source media="(prefers-color-scheme: light) and (max-width: 600px)" srcset="./assets/hero-mobile-light.svg" />
  <img src="./assets/hero-light.svg" width="840" alt="Забиван, Vibecode Aura. Desktop, Android, and browser software: SingLite VPN for Windows, PureTok for Android, and scrollback, a local-only TikTok Wrapped. Stack: Rust, Go, TypeScript, Node.js, and Python." />
</picture>

Three main projects. Each one keeps the connection or the data under the user's control.

## Main projects

<a href="https://github.com/z7x8c9/SingLite"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/projects/singlite-dark.svg" /><img src="./assets/projects/singlite-light.svg" width="840" alt="SingLite cover. App screenshot connected to Germany, Frankfurt over VLESS + Reality, with TUN and system proxy modes, split tunneling by domain or .exe, a tray daemon that keeps the tunnel up while the window unloads from RAM, and release v0.1.4 in the top bar." /></picture></a>

### SingLite

Windows VPN client built on `sing-box` with a Slint interface. Runs VLESS and WireGuard through TUN or the system proxy, splits traffic by domain or `.exe`, and keeps the tunnel alive in a tray daemon while the window is unloaded from memory.

`Rust + Slint` · Windows x64 · [Repository](https://github.com/z7x8c9/SingLite) · [Releases](https://github.com/z7x8c9/SingLite/releases)

<a href="https://github.com/z7x8c9/PureTok"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/projects/puretok-dark.svg" /><img src="./assets/projects/puretok-light.svg" width="840" alt="PureTok cover. App icon on a teal glow, the PureTok wordmark, chips for no telemetry, SIM region and DEX plugins, an animated guard line stopping telemetry domains, and release v1.0.4 in the top bar." /></picture></a>

### PureTok

Android mod for TikTok 48.1.3. Patches the APK at the DEX and manifest level to block telemetry, spoof the SIM region, and limit background wake locks. Loads `.ptp` plugins through `DexClassLoader` without root or a rebuild.

`Java + Python` · GPL-3.0 · [Repository](https://github.com/z7x8c9/PureTok) · [Releases](https://github.com/z7x8c9/PureTok/releases)

<a href="https://tiktokwrapped-beige.vercel.app"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/projects/scrollback-dark.svg" /><img src="./assets/projects/scrollback-light.svg" width="840" alt="scrollback cover. A dark title card reading Твой год без фильтров with four story tiles, story progress bars at the top, and a live demo marker in the top bar. The tiles light up one by one." /></picture></a>

### scrollback

Browser app that turns a TikTok data export into a Wrapped in the format of Instagram Stories. Reads `TikTok_Data.zip` or `user_data_tiktok.json` with the File API and `fflate`; the archive never leaves the browser.

`TypeScript` · Vite · [Live demo](https://tiktokwrapped-beige.vercel.app) · [Repository](https://github.com/z7x8c9/scrollback)

## Earlier repositories

[RemoteMouseServer](https://github.com/z7x8c9/RemoteMouseServer) and [RemoteMouseClient](https://github.com/z7x8c9/RemoteMouseClient) turn an Android phone into a gyro-controlled mouse for a PC over WebSocket, with a Python server and a Kotlin client. Other earlier repositories include [Web-Mouse](https://github.com/z7x8c9/Web-Mouse), [RBX-Check](https://github.com/z7x8c9/RBX-Check), and [PrankNet](https://github.com/z7x8c9/PrankNet).

## Languages

<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 600px)" srcset="./assets/languages-mobile-dark.svg" />
  <source media="(prefers-color-scheme: dark)" srcset="./assets/languages-dark.svg" />
  <source media="(prefers-color-scheme: light) and (max-width: 600px)" srcset="./assets/languages-mobile-light.svg" />
  <img src="./assets/languages-light.svg" width="840" alt="Language share by repository byte count across 15 public non-fork repositories, snapshot 25 Dec 2026: Rust 34.3%, Java 18.4%, TypeScript 15.9%, Slint 15.6%, Python 11.3%, Other 4.5%." />
</picture>

<br />

<div align="center">
  <sub><strong>Vibecode Aura.</strong> Built by z7x8c9 with OpenCode and Antigravity · <a href="https://github.com/z7x8c9?tab=repositories">All repositories</a></sub>
</div>
