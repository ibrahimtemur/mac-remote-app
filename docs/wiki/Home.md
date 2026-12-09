# 🖥️ Welcome to the Desktop Remote Wiki

<p align="center">
  <a href="Home"><b>🇬🇧 English</b></a> •
  <a href="Home-TR"><b>🇹🇷 Türkçe</b></a>
</p>

**Desktop Remote** is an encrypted, ultra-low latency remote control suite that turns your **iPhone, iPad, or Android device** into a hardware-level wireless trackpad, keyboard, media remote, and live screen mirror for **Windows 11 and macOS**.

---

## 🚀 Key Highlights

- **🖥️ Cross-Platform Host (Windows 11 & macOS):** Native Win32 `SendInput` (HiDPI & Unicode) on Windows 11 and CoreGraphics (`Quartz`) on macOS.
- **⚡ Instant Discovery (Zero Setup):** Automatic desktop discovery on local Wi-Fi via mDNS / Bonjour (`_macremote._tcp.local.`, `proto=2`) on iOS (`NWBrowser`) and Android (`NsdManager`).
- **🔒 Mandatory TLS (`wss://`) & 6-Digit PIN:** SHA-256 certificate pinning / TOFU verification plus a 6-digit PIN with 5-attempt progressive brute-force lockout.
- **🖥️ Live Screen Mirroring (800p – 2200p):** Adaptive quality tiers (**800p**, **1200p**, **1600p**, **2200p**) with fullscreen landscape mode and a movable touchpad drawer.
- **🌐 Free LAN + Pro WAN WSS Relay:** 100% free local Wi-Fi control (zero account required, zero ads on trackpad) plus optional Pro WAN access via encrypted Caddy Let's Encrypt `wss://` Relay and 6-character Device Link.
- **🌐 Bilingual Dark & Light UI:** Full English and Turkish (Türkçe) support across Desktop, iOS, and Android.

---

## 🗺️ Documentation Index

| Section | Description |
| :--- | :--- |
| [📦 **Installation & Setup**](Installation-and-Setup) | Step-by-step setup for Windows 11, macOS, iOS, and Android, plus permissions and QR/PIN pairing. |
| [🌐 **Remote Access & WAN Relay**](Remote-Access-and-WAN) | Pro WAN encrypted WSS Relay and 6-character Device Link setup. |
| [🖐️ **Gestures & Controls**](Gestures-and-Controls) | Multi-touch gestures, keyboard shortcuts, media bar, and live screen quality tiers. |
| [🔧 **Troubleshooting & FAQ**](Troubleshooting-and-FAQ) | Firewall rules, TOFU verification, UAC elevation hints, PIN lockout, and permissions. |
| [🏗️ **Architecture & Protocols**](Architecture-and-Development) | v2.0 `wss://` protocol overview, mDNS TXT metadata, and security boundaries. |

---

## 📱 Supported Platforms
- **Windows 11 Host:** Windows 10/11 (x64) via `DesktopRemote-Setup-2.0.0.exe` or portable `.zip`.
- **macOS Host:** macOS Monterey (12.0)+ (Apple Silicon & Intel) via `DesktopRemote-v2.0.0.dmg` or App Store `.pkg`.
- **iOS Client:** iOS / iPadOS 16.0+ (SwiftUI).
- **Android Client:** Android 8.0 (API 26) through Android 16 (API 36+).
