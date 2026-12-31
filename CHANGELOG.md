# Changelog

All notable changes to **Desktop Remote** will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [2.0.3] - 2026-12-31

- Added desktop update checks for macOS and Windows. Microsoft Store installations open the Store listing.
- Improved pairing input handling and reduced identifying information in connection logs.
- The macOS disk image targets Apple Silicon. Windows setup targets x64.

## [2.0.0] - 2026-12-10

### Added
- **Windows Desktop Server & Microsoft Store MSIX:**
  - Pure `ctypes` Win32 `SendInput` backend with `SetProcessDpiAwareness(2)`, `MOUSEEVENTF_VIRTUALDESK` multi-monitor coordinate mapping, `KEYEVENTF_UNICODE` UTF-16LE input (Turkish characters & emojis), media/system hotkeys, screen sleep command, and UAC/UIPI privilege hints.
  - Thread-local `mss.mss()` capture worker pool for Windows GDI thread safety.
  - PyInstaller packaging (`DesktopRemote.exe`), Microsoft Store MSIX packaging (`DesktopRemote-v2.0.0-x64.msix`), and portable archive (`DesktopRemote-Windows-v2.0.0.zip`).
- **Developer ID Signed & Notarized macOS Distribution (`DesktopRemote-macOS-v2.0.0.dmg`):**
  - Hardened Runtime codesigning, Apple Notary Service (`MacRemoteNotary`) notarization, `stapler` ticket attachment, and clean mDNS/Bonjour (`dns-sd` / `zeroconf`) unregistration on stop/quit.
- **Trackpad 16:9 Live Preview (`set_stream`), LAN Refresh & Keyboard Toggle:**
  - Toggleable compact 16:9 live screen preview above the Trackpad on iOS, iPadOS, and Android with bandwidth-aware `set_stream` server gating.
  - Dedicated LAN **Refresh** button and immediate ghost-device removal (`onServiceLost` / Bonjour cache clear), plus bottom-bar Keyboard toggle and explicit Disconnect confirmation across all control tabs.
- **One-Tap Pro WAN Devices, iPadOS Layout & Store Update Prompts:**
  - `GET /v1/account/devices` one-tap Linked Computers list, adaptive iPadOS (`regular` width) layout, in-app Windows/macOS Help & Setup Guide, and direct Google Play Store (`market://` / Play In-App Updates) & App Store (`itms-apps://`) update notifications.
- **Mandatory Encrypted Transport (`wss://`), Certificate Pinning & TOFU:**
  - Persistent ECDSA P-256 TLS certificate generation (`server.crt` / `server.key`) with SHA-256 fingerprint broadcast via mDNS TXT (`proto=2`, `tls=1`, `pin_len=6`, `os`, `fp`) and v2 JSON QR payloads (no PIN embedded).
  - Strict rejection of unencrypted connections across Android (`usesCleartextTraffic="false"`) and iOS (ATS enforced), plus Trust-On-First-Use (TOFU) modal verification for manual LAN IP connections.
- **6-Digit PIN & Brute-Force Protection:**
  - Cryptographically random 6-digit PINs (`secrets`) verified in constant time (`hmac.compare_digest`), with progressive lockout (`PinRateLimiter`) across `(peer_ip, device_id)`, `peer_ip`, and global failure counters (5/10/15+ failures → 30s/120s/900s).
- **Pro WAN WSS Relay & Account Services:**
  - Dedicated Caddy (Let's Encrypt TLS) + Python `aiohttp` WSS Relay with 6-character **Device Link** flow and OS Keyring storage (`desktop_refresh_token` in Windows Credential Manager / macOS Keychain).
  - Firebase Authentication (`Google Sign-In` + `Sign in with Apple`), RevenueCat `"pro"` entitlement + Apple StoreKit 2 & Google Play Billing `8.3.0`, and in-app Account Deletion (`DELETE /v1/account/devices`).
- **Google AdMob & UMP/ATT Consent (Free Tier):**
  - Adaptive Banner restricted strictly to the Connection/Discovery screen and frequency-capped post-session Interstitial (zero ads on Trackpad or Live Screen; completely disabled for Pro subscribers), gated by Google UMP / Apple ATT consent and Settings → Privacy Preferences.
- **Unified Dark-First Design System (`DESIGN.md`):**
  - Consistent Dark Mode & English defaults across Desktop (PyQt6), iOS/iPadOS (SwiftUI), and Android (Jetpack Compose) with persistent Theme (`Dark` / `Light` / `System`) and Language (`English` / `Türkçe`) preferences.

### Changed
- Standardized application display name to **`Desktop Remote`** and developer/copyright identity to **`Ibrahim Temur`**, while preserving immutable store package IDs (`com.ibrahimtemur.macremote`, `com.ibrahimtemur.macremote.ios`, and `brahimTemur.DesktopRemote`).
- Upgraded Android Compose BOM (`2025.02.00`), AGP `9.0.0`, Kotlin `2.1.20`, `versionCode 29` (`2.0.0`), Play Billing `8.3.0`, R8 Full Mode rules, and iOS build `14` (`2.0.0`).
- Decommissioned all legacy unencrypted and third-party tunnel components in favor of the Caddy TLS WSS Relay.

---

## [1.5.0] - 2026-09-20

### Changed
- **Brand Identity & Iconography Refresh:**
  - Modernized application icons across iOS, Android, and macOS with squircle borders and Retina assets up to 1024x1024.
  - Updated display naming for App Store Guideline 5.2.5 compliance (unified to `Desktop Remote` in v2.0.0).

---

## [1.4.0] - 2026-09-18

### Changed
- **WAN Architecture Overhaul:**
  - Removed legacy external tunnel dependency in favor of dedicated Oracle Cloud Always Free VPS routing and real-time QR pairing (upgraded in v2.0.0 to mandatory TLS `wss://` Relay behind Caddy with Device Link authentication).

---

## [1.3.0] - 2026-09-17

### Added
- **Movable Trackpad Overlay in Fullscreen Mode:**
  - Trackpad panel on iOS and Android can be freely dragged in fullscreen display view with double-tap reset and grab handle.
- **iPad Full-Width Connection Card & Signed macOS DMG Distribution:**
  - Expanded discovered host cards on tablets and automated deep codesigning for macOS `.dmg` releases.

---

## [1.1.0] - 2026-09-11

### Added
- **Interactive Setup & Connection Guide (Android)** and **Bilingual Interface Support (EN / TR)** across mobile and desktop apps.

### Fixed
- **macOS App Startup Delay:** Disabled `argv_emulation` in `py2app` configuration to eliminate launch UI stalls.

---

## [1.0.0] - 2026-09-11

### Added
- Initial release featuring hardware-level trackpad emulation (`Quartz`), 4-tier live screen mirroring (`800p`–`2200p`), media & volume controls, virtual keyboard, Bonjour/mDNS local discovery, and initial PIN pairing (upgraded to mandatory `wss://` and 6-digit PIN with lockout in v2.0.0).
