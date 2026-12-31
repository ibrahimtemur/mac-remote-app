<div align="center">

# 🖥️ Desktop Remote

### Ultra-Low-Latency Encrypted Wireless Trackpad, Keyboard & Live Screen Mirror for Windows & macOS, from iOS (iPhone & iPad) and Android Devices

<p align="center">
  <a href="README.md"><img src="https://flagcdn.com/w20/gb.png" width="20" alt="EN"> <b>English</b></a> •
  <a href="README.tr.md"><img src="https://flagcdn.com/w20/tr.png" width="20" alt="TR"> <b>Türkçe</b></a>
</p>

[![Release](https://img.shields.io/badge/Release-v2.0.3-0a84ff?style=for-the-badge)](https://github.com/ibrahimtemur/mac-remote-app/releases/latest)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20%7C%20iOS%20%26%20iPadOS%20%7C%20Android-15151b?style=for-the-badge)](https://github.com/ibrahimtemur/mac-remote-app)
[![Documentation Wiki](https://img.shields.io/badge/Documentation-Wiki-orange?style=for-the-badge)](https://github.com/ibrahimtemur/mac-remote-app/wiki)

[![Get it on Google Play](https://img.shields.io/badge/Google_Play-414141?style=for-the-badge&logo=google-play&logoColor=white)](https://play.google.com/store/apps/details?id=com.ibrahimtemur.macremote)
[![Download on the App Store](https://img.shields.io/badge/App_Store-0D0D0D?style=for-the-badge&logo=apple&logoColor=white)](https://apps.apple.com/tr/app/desktop-remote/id6812348430?l=tr)
[![Get it from Microsoft](https://img.shields.io/badge/Microsoft_Store-0078D4?style=for-the-badge&logo=windows&logoColor=white)](https://apps.microsoft.com/detail/9MWQBN375TSJ)

<br/>

Turn your **iPhone, iPad, or Android** device into a high-precision, hardware-level wireless trackpad, media remote, quick keyboard, and crystal-clear live screen mirror for **Windows and macOS**, over encrypted local Wi-Fi (LAN) and optional Pro Internet Relay (WAN).

[Features](#-key-features) • [Screenshots](#-screenshots) • [How It Works](#-architecture--how-it-works) • [Installation](#-installation) • [Security](#-security) • [Wiki](https://github.com/ibrahimtemur/mac-remote-app/wiki) • [Privacy Policy](https://ibrahimtemur.github.io/mac-remote-app/privacy-policy.html)

</div>

---

## 📸 Screenshots

<div align="center">
  <h3>🖥️ Desktop Server Control Panel (Windows &amp; macOS)</h3>
  <table>
    <tr>
      <td align="center"><b><img src="https://flagcdn.com/w20/gb.png" width="16" alt="EN"> English</b></td>
      <td align="center"><b><img src="https://flagcdn.com/w20/tr.png" width="16" alt="TR"> Türkçe</b></td>
    </tr>
    <tr>
      <td align="center" valign="top"><img src="screenshots/desktop_server_en.png" alt="Desktop Server GUI (EN)" width="380"/></td>
      <td align="center" valign="top"><img src="screenshots/desktop_server_tr.png" alt="Desktop Server GUI (TR)" width="380"/></td>
    </tr>
  </table>

  <h3><img src="https://flagcdn.com/w40/gb.png" width="22" alt="EN"> Mobile App — English Interface</h3>
  <table>
    <tr>
      <td align="center"><b>1. Connect &amp; Pro WAN</b></td>
      <td align="center"><b>2. Trackpad &amp; Live Preview</b></td>
      <td align="center"><b>3. Media &amp; Quick Keyboard</b></td>
      <td align="center"><b>4. Setup Guide</b></td>
    </tr>
    <tr>
      <td align="center" valign="top"><img src="screenshots/en_connect.png" alt="Connection &amp; Pro WAN Screen (EN)" width="190"/></td>
      <td align="center" valign="top"><img src="screenshots/en_trackpad.png" alt="Trackpad &amp; 16:9 Live Preview (EN)" width="190"/></td>
      <td align="center" valign="top"><img src="screenshots/en_media_keyboard.png" alt="Media &amp; Quick Keyboard (EN)" width="190"/></td>
      <td align="center" valign="top"><img src="screenshots/en_guide.png" alt="Help &amp; Setup Guide (EN)" width="190"/></td>
    </tr>
  </table>

  <h3><img src="https://flagcdn.com/w40/tr.png" width="22" alt="TR"> Mobile App — Turkish Interface</h3>
  <table>
    <tr>
      <td align="center"><b>1. Connect &amp; Pro WAN</b></td>
      <td align="center"><b>2. Trackpad &amp; Live Preview</b></td>
      <td align="center"><b>3. Media &amp; Quick Keyboard</b></td>
      <td align="center"><b>4. Setup Guide</b></td>
    </tr>
    <tr>
      <td align="center" valign="top"><img src="screenshots/tr_connect.png" alt="Connection &amp; Pro WAN Screen (TR)" width="190"/></td>
      <td align="center" valign="top"><img src="screenshots/tr_trackpad.png" alt="Trackpad &amp; 16:9 Live Preview (TR)" width="190"/></td>
      <td align="center" valign="top"><img src="screenshots/tr_media_keyboard.png" alt="Media &amp; Quick Keyboard (TR)" width="190"/></td>
      <td align="center" valign="top"><img src="screenshots/tr_guide.png" alt="Help &amp; Setup Guide (TR)" width="190"/></td>
    </tr>
  </table>

  <h3>📱 iPadOS Adaptive Layout (13-inch)</h3>
  <table>
    <tr>
      <td align="center"><b><img src="https://flagcdn.com/w20/gb.png" width="16" alt="EN"> English (iPadOS)</b></td>
      <td align="center"><b><img src="https://flagcdn.com/w20/tr.png" width="16" alt="TR"> Türkçe (iPadOS)</b></td>
    </tr>
    <tr>
      <td align="center" valign="top"><img src="screenshots/ipad_en_trackpad.png" alt="iPadOS Trackpad &amp; Live Preview (EN)" width="300"/></td>
      <td align="center" valign="top"><img src="screenshots/ipad_tr_trackpad.png" alt="iPadOS Trackpad &amp; Live Preview (TR)" width="300"/></td>
    </tr>
  </table>
</div>

---

## ✨ Key Features

- 🖥️ **Cross-Platform Desktop Host (Windows & macOS):**
  - **Windows:** Pure Win32 `SendInput` backend with `SetProcessDpiAwareness(2)`, `MOUSEEVENTF_VIRTUALDESK` multi-monitor support, UTF-16LE `KEYEVENTF_UNICODE` typing (Turkish characters & emojis), UAC awareness, and Microsoft Store MSIX + portable ZIP distribution.
  - **macOS:** Native CoreGraphics (`Quartz`) hardware-level cursor, scroll, drag, and media event injection, distributed as a Developer ID signed & Apple Notarized `.dmg` (`DesktopRemote-macOS-v2.0.3.dmg`) with clean mDNS shutdown cleanup.
- 🖱️ **Hardware-Level Trackpad & Toggleable 16:9 Live Preview:**
  - 1-finger move (sub-pixel precision), 1-finger tap (left click), 1-finger long press / 2-finger tap (right click), smooth 2-finger vertical & horizontal scrolling, and **"Select Text"** drag mode.
  - Built-in toggleable 16:9 live screen preview directly above the trackpad using bandwidth-aware `set_stream` control.
- 📺 **Dynamic Live Screen Mirroring (800p – 2200p):**
  - Thread-safe native screen capture (`mss`) with 4 instant quality tiers: **800p** (Fast), **1200p** (Balanced), **1600p** (Sharp Text), and **2200p** (Ultra HD).
  - Fullscreen landscape view with a movable touchpad drawer and toggleable remote cursor indicator.
- 🎵 **Media Controls & Bottom-Bar Keyboard Toggle:**
  - Play/Pause, Next/Previous Track, 10s forward/backward seek, native system Volume Up/Down/Mute, and Sleep Display shortcut.
  - Expandable Quick Keyboard (`Esc`, `Space`, `Delete`, `Enter`, text send) with a synchronized bottom-bar toggle that opens and dismisses the software keyboard smoothly.
- 🔒 **Security-First v2.0 Architecture:**
  - **Mandatory TLS (`wss://`):** All LAN and WAN connections require encrypted WebSockets (`wss://`). Plaintext connections are rejected.
  - **Certificate Pinning & TOFU:** Automatic ECDSA P-256 SHA-256 fingerprint pinning via QR code / mDNS TXT (`proto=2`), plus Trust-On-First-Use (TOFU) modal verification for manual IP entry.
  - **6-Digit PIN & Brute-Force Lockout:** Cryptographically random 6-digit PIN verified in constant time, with progressive lockouts (30s / 120s / 900s) after 5 failed attempts.
- 🌐 **Free LAN (with Instant Refresh) + One-Tap Pro WAN Relay:**
  - **LAN Mode (100% Free):** Zero-config Bonjour/mDNS (`_macremote._tcp.local.`) discovery with a manual **Refresh** button, automatic ghost-device cleanup (`onServiceLost` / browser removal), no account required, and zero ads on control surfaces.
  - **Pro WAN Mode:** Encrypted `wss://` relay behind Caddy Let's Encrypt TLS, paired via a 6-character **Device Link** code (`desktop_refresh_token` stored in Windows Credential Manager / macOS Keychain) and one-tap **Linked Computers** connection.
- 🎨 **Unified Dark-First Design System, In-App Setup Guide & Store Update Alerts:**
  - Consistent Dark Mode & English defaults across Desktop (PyQt6), iOS/iPadOS (SwiftUI adaptive layout), and Android (Jetpack Compose) with persistent Theme (`Dark` / `Light` / `System`) and Language (`English` / `Türkçe`) settings.
  - Built-in Windows & macOS Help & Setup Guide and direct App Store / Google Play Store update prompts.

---

## 🏗️ Architecture & How It Works

```text
┌───────────────────────────────────────────────┐
│                 Mobile Client                 │
│  • iOS / iPadOS (SwiftUI / Network.framework) │
│  • Android (Jetpack Compose / OkHttp)         │
└───────────────────────┬───────────────────────┘
                        │
                        ├── 1. Bonjour / mDNS Auto-Discovery (LAN: _macremote._tcp.local., proto=2)
                        ├── 2. Mandatory wss:// (SHA-256 Pinning / TOFU) + 6-Digit PIN & Lockout
                        ├── 3. JSON Input Commands + set_stream  ───► ┌───────────────────────────────┐
                        │                                             │        Desktop Server         │
                        │                                             │     (Windows & macOS / PyQt6) │
                        │                                             ├───────────────────────────────┤
                        │                                             │ • Zeroconf / dns-sd Broadcaster
                        │                                             │ • Asyncio TLS WSS Server      │
                        │                                             │ • Win32 SendInput / Quartz    │
                        └── 4. Real-Time JPEG Stream (or Pro WSS) ◄── │ • Thread-Safe 'mss' Capturer  │
                                                                      └───────────────────────────────┘
```

---

## 📥 Installation

### 🪟 Windows (Server)
1. Install **Desktop Remote** from the [Microsoft Store](https://apps.microsoft.com/detail/9MWQBN375TSJ), or download and run the `DesktopRemote-Windows-v2.0.3-Setup.exe` installer from the [Releases](https://github.com/ibrahimtemur/mac-remote-app/releases/latest) page.
2. Launch **Desktop Remote** from the Start Menu (when prompted by Windows Firewall, allow **Private** networks for TCP port `8765`).
3. Click **Start Server** and pair using the QR code or 6-digit PIN.

### 🍏 macOS (Server, Apple Silicon)
1. Download the Developer ID signed & Apple Notarized `DesktopRemote-macOS-v2.0.3.dmg` from the [Releases](https://github.com/ibrahimtemur/mac-remote-app/releases/latest) page and drag **Desktop Remote.app** into `/Applications`.
2. Grant **Accessibility** and **Screen Recording** permissions under **System Settings > Privacy & Security**.
3. Open **Desktop Remote**, click **Start Server**, and scan the QR code or enter the 6-digit PIN from your mobile device.

### 📱 iOS & iPadOS (Client)
1. Install **Desktop Remote** from the [App Store](https://apps.apple.com/tr/app/desktop-remote/id6812348430?l=tr).
2. Connect to the same Wi-Fi network as your computer (or link via Pro WAN Device Link), select your host, verify the TLS fingerprint if prompted, and enter the 6-digit PIN.

### 🤖 Android (Client)
1. Install **Desktop Remote** from the [Google Play Store](https://play.google.com/store/apps/details?id=com.ibrahimtemur.macremote).
2. Select your discovered Windows or macOS host (or scan the QR code), enter the 6-digit PIN, and start controlling.

---

## 🔒 Security

- Mandatory `wss://` (TLS 1.2+) with ECDSA P-256 SHA-256 certificate pinning and TOFU verification.
- Dynamic 6-digit CSPRNG PIN with constant-time comparison and 5-attempt exponential brute-force lockout.
- Local Wi-Fi traffic never leaves your private network; optional Pro WAN Relay routes encrypted frames transiently in memory without storing screen or input logs.
- In-app Account Deletion (`Settings → Delete Account`) and Google UMP / Apple ATT consent controls.
- See our [Security Policy (SECURITY.md)](SECURITY.md) and [Privacy Policy](https://ibrahimtemur.github.io/mac-remote-app/privacy-policy.html) for full details.

---

## 🗺️ Roadmap

See [ROADMAP.md](ROADMAP.md) for post-v2.0.0 milestones (WebRTC P2P direct WAN, Bluetooth LE offline fallback, multi-monitor selector, biometric quick unlock, and desktop audio streaming).

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

<div align="center">
  <sub>Desktop Remote v2.0.3 • Developed by <b>Ibrahim Temur</b> for Windows, macOS, iOS, iPadOS, and Android.</sub>
</div>
