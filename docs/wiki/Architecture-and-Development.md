# 🏗️ Architecture & Protocols Specification

<p align="center">
  <a href="Architecture-and-Development"><b>🇬🇧 English</b></a> •
  <a href="Architecture-and-Development-TR"><b>🇹🇷 Türkçe</b></a>
</p>

This document outlines the v2.0 multi-platform architecture, mandatory TLS (`wss://`) transport, and WebSocket JSON protocol used by **Desktop Remote**.

---

## 🏛️ System Overview

```mermaid
graph TD
    subgraph iOS App ["iOS Client (SwiftUI)"]
        iOS_UI[Touchpad & Live Screen]
        iOS_Discovery[Bonjour Browser (Network.framework)]
        iOS_WS[WSS Client (TLS Pinning / TOFU)]
        iOS_UI --> iOS_WS
        iOS_Discovery --> iOS_WS
    end

    subgraph Android App ["Android Client (Jetpack Compose)"]
        Droid_UI[Touchpad & Live Screen]
        Droid_Discovery[DiscoveryManager (mDNS NsdManager)]
        Droid_WS[OkHttp WSS Client (TLS Pinning / TOFU)]
        Droid_UI --> Droid_WS
        Droid_Discovery --> Droid_WS
    end

    subgraph Desktop Host ["Desktop Server (Windows 11 & macOS / PyQt6)"]
        WSServer[TLS WSS Server (Port 8765)]
        mDNS[Zeroconf / Bonjour (_macremote._tcp, proto=2)]
        InputCtrl[Input Backend (Win32 SendInput / Quartz)]
        ScreenCap[Thread-Safe Screen Capture (mss)]
        Relay[Pro WSS Relay Bridge (Caddy Let's Encrypt)]

        WSServer --> InputCtrl
        WSServer --> ScreenCap
        Relay -.-> WSServer
    end

    iOS_WS <==>|Encrypted wss:// JSON + JPEG Frames| WSServer
    Droid_WS <==>|Encrypted wss:// JSON + JPEG Frames| WSServer
```

---

## 📡 WebSocket Protocol v2 (`wss://`)

All control communication between mobile clients and the desktop server runs exclusively over TLS-encrypted WebSockets (`wss://`) on port **8765** (LAN) or via `:443` (Pro WAN WSS Relay).

### 1. mDNS Discovery Metadata (`_macremote._tcp.local.`)
- `proto=2`
- `tls=1`
- `pin_len=6`
- `os=windows|macos`
- `fp=<64-hex-sha256-spki-or-cert>`

### 2. Authentication Handshake (6-Digit PIN + Device ID)
```json
{
  "type": "auth",
  "proto": 2,
  "pin": "482910",
  "device_id": "a7f3c91d..."
}
```
Failed attempts trigger progressive lockouts (`5` / `10` / `15+` → `30s` / `120s` / `900s`) returning `remaining_attempts` and `retry_after`.

### 3. Relative Mouse Move
```json
{
  "type": "mouse_move",
  "dx": 12.5,
  "dy": -4.2
}
```

### 4. Mouse Clicks & Dragging
- Left Click: `{"type": "mouse_click", "button": "left"}`
- Right Click: `{"type": "mouse_click", "button": "right"}`
- Drag Begin: `{"type": "mouse_drag_begin"}`
- Drag Move: `{"type": "mouse_drag_move", "dx": 10.0, "dy": 5.0}`
- Drag End: `{"type": "mouse_drag_end"}`

### 5. Scrolling
```json
{
  "type": "mouse_scroll",
  "dx": 0.0,
  "dy": 3.5
}
```

### 6. Keyboard Input
```json
{
  "type": "key_press",
  "key": "enter"
}
```

### 7. Media Controls
```json
{
  "type": "media_control",
  "action": "play_pause"
}
```
*(Supported actions: `play_pause`, `next`, `previous`, `volume_up`, `volume_down`, `mute`, `forward_10s`, `rewind_10s`)*

### 8. Dynamic Screen Stream Tiers
```json
{
  "type": "set_quality",
  "quality": "1600p"
}
```
*(Available tiers: `800p`, `1200p`, `1600p`, `2200p`)*
