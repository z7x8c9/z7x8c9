<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 600px)" srcset="./assets/hero-mobile-dark.svg" />
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
  <source media="(prefers-color-scheme: light) and (max-width: 600px)" srcset="./assets/hero-mobile-light.svg" />
  <img src="./assets/hero-light.svg" width="840" alt="Забиван, Vibecode Aura, in a sky-blue palette sampled from the avatar. Desktop, Android, and browser software: SingLite VPN for Windows, PureTok for Android, and scrollback, a local-only TikTok Wrapped, with shield, eye-off, and browser icons and a blinking cursor. Stack: Rust, Go, TypeScript, Node.js, and Python." />
</picture>

## Main projects

<a href="https://github.com/z7x8c9/SingLite"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/projects/singlite-dark.svg" /><img src="./assets/projects/singlite-light.svg" width="840" alt="SingLite cover in gold tones: real app screenshot connected to Germany, Frankfurt over VLESS + Reality, with gold icons for connection, TUN and system proxy modes, split tunneling by domain or .exe, the tray daemon keeping the tunnel up while the window unloads from RAM, and animated gold traffic bars. Latest release v0.1.4 in the top bar." /></picture></a>

### SingLite

Windows VPN client built on `sing-box` with a Slint UI. Runs VLESS and WireGuard over TUN or system proxy, splits traffic by domain or `.exe`, and keeps the tunnel alive in a tray daemon after the window unloads from RAM.

`Rust + Slint` · Windows x64 · [Repository](https://github.com/z7x8c9/SingLite) · [Releases](https://github.com/z7x8c9/SingLite/releases)

<a href="https://github.com/z7x8c9/PureTok"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/projects/puretok-dark.svg" /><img src="./assets/projects/puretok-light.svg" width="840" alt="PureTok cover in teal tones: app icon inside a slowly rotating dashed teal orbit, the PureTok wordmark with a blinking teal cursor, icon chips for no telemetry, SIM region and DEX plugins, and a network guard strip where teal packets stop at an animated barrier beside BLOCKED. Latest release v1.0.4 in the top bar." /></picture></a>

### PureTok

Android mod for TikTok 48.1.3. Patches the APK at the DEX and manifest level to block telemetry and limit background wake locks, spoofs the SIM region, and loads `.ptp` plugins via `DexClassLoader` with no root or rebuild.

`Java + Python` · GPL-3.0 · [Repository](https://github.com/z7x8c9/PureTok) · [Releases](https://github.com/z7x8c9/PureTok/releases)

<a href="https://tiktokwrapped-beige.vercel.app"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/projects/scrollback-dark.svg" /><img src="./assets/projects/scrollback-light.svg" width="840" alt="scrollback cover in blue tones: official art with the title card Твой год без фильтров, four story tiles, blue story progress bars filling across the top, and a rounded blue highlight stepping across the tiles. Live demo marker in the top bar." /></picture></a>

### scrollback

Browser app that turns a TikTok data export into an Instagram Stories-style Wrapped. Reads `TikTok_Data.zip` or `user_data_tiktok.json` with the File API and `fflate`; nothing leaves the browser.

`TypeScript` · Vite · [Live demo](https://tiktokwrapped-beige.vercel.app) · [Repository](https://github.com/z7x8c9/scrollback)

## Earlier repositories

Earlier: [RemoteMouseServer](https://github.com/z7x8c9/RemoteMouseServer) and [RemoteMouseClient](https://github.com/z7x8c9/RemoteMouseClient), an Android phone as a gyro mouse for a PC over WebSocket (Python server, Kotlin client); [Web-Mouse](https://github.com/z7x8c9/Web-Mouse), [RBX-Check](https://github.com/z7x8c9/RBX-Check), [PrankNet](https://github.com/z7x8c9/PrankNet).

## Languages

<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 600px)" srcset="./assets/languages-mobile-dark.svg" />
  <source media="(prefers-color-scheme: dark)" srcset="./assets/languages-dark.svg" />
  <source media="(prefers-color-scheme: light) and (max-width: 600px)" srcset="./assets/languages-mobile-light.svg" />
  <img src="./assets/languages-light.svg" width="840" alt="Language share by repository byte count across 15 public non-fork repositories, snapshot 25 Dec 2026, with coloured bars and icon chips: Rust 34.3%, Java 18.4%, TypeScript 15.9%, Slint 15.6%, Python 11.3%, Other 4.5%." />
</picture>

<br />

<div align="center">
  <sub><strong>Vibecode Aura.</strong> Built by z7x8c9 with OpenCode and Antigravity · <a href="https://github.com/z7x8c9?tab=repositories">All repositories</a></sub>
</div>
