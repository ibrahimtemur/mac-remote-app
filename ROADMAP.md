# 🗺️ Desktop Remote — Project Roadmap

This document outlines upcoming architectural enhancements and features planned for **Desktop Remote** following the **v2.0.0** cross-platform release.

---

## ✅ Completed in v2.0.0
- Cross-platform Desktop Server for **Windows 11** (`SendInput` HiDPI/Unicode + Microsoft Store MSIX / portable ZIP) and **macOS** (`Quartz` + Developer ID signed & Apple Notarized `.dmg`).
- Mandatory TLS (`wss://`) with ECDSA P-256 SHA-256 certificate pinning and TOFU verification.
- Cryptographic **6-digit PIN** with 5-attempt exponential brute-force lockout.
- Pro WAN **WSS Relay** (Caddy Let's Encrypt TLS) with 6-character **Device Link**, one-tap linked device list, and OS Keyring token storage.
- Unified **Dark-first** design system across Desktop, iOS/iPadOS (adaptive layout), and Android with instant **EN / TR** localization, trackpad 16:9 live preview (`set_stream`), LAN refresh, and direct store update alerts.
- Store compliance: Google AdMob + UMP Consent, RevenueCat / StoreKit 2 Pro subscriptions, Sign in with Apple, and In-App Account Deletion.

---

## 🚀 Near-Term Roadmap (v2.1+)

### 1. WebRTC P2P Direct Connection (High Priority)
- **Goal:** Upgrade Pro WAN sessions from centralized WSS Relay forwarding to direct peer-to-peer WebRTC DataChannels whenever NAT traversal succeeds.
- **Benefits:** Ultra-low latency (~5–20 ms) and reduced VPS relay bandwidth load.
- **Architecture:** Reuse the existing WSS Relay signaling channel with public STUN and fallback TURN relay, backed by `aiortc` on desktop and native WebRTC on iOS/Android.

### 2. Multi-Monitor Selector (Windows 11 & macOS)
- **Goal:** Allow switching live screen capture between individual physical displays or viewing the combined virtual desktop.

### 3. Biometric Quick Unlock (Face ID / Touch ID / Android BiometricPrompt)
- **Goal:** Allow trusted previously paired devices to unlock reconnection sessions seamlessly with device biometrics.

### 4. Low-Latency Desktop Audio Streaming
- **Goal:** Optional Opus audio streaming from Windows 11 and macOS hosts to the connected mobile device during media playback.

### 5. Bluetooth LE Offline Fallback
- **Goal:** Basic trackpad and media control fallback when Wi-Fi networks are unavailable.
