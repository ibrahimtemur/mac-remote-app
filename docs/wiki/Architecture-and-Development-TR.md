# 🏗️ Mimari & Protokol Özellikleri

<p align="center">
  <a href="Architecture-and-Development"><b>🇬🇧 English</b></a> •
  <a href="Architecture-and-Development-TR"><b>🇹🇷 Türkçe</b></a>
</p>

Bu belge, **Desktop Remote** v2.0 çok platformlu mimarisini, zorunlu TLS (`wss://`) aktarım katmanını ve WebSocket JSON protokolünü özetler.

---

## 🏛️ Sisteme Genel Bakış

```mermaid
graph TD
    subgraph iOS İstemci ["iOS İstemcisi (SwiftUI)"]
        iOS_UI[Touchpad & Canlı Ekran]
        iOS_Discovery[Bonjour Tarayıcı (Network.framework)]
        iOS_WS[WSS İstemcisi (TLS Pinning / TOFU)]
        iOS_UI --> iOS_WS
        iOS_Discovery --> iOS_WS
    end

    subgraph Android İstemci ["Android İstemcisi (Jetpack Compose)"]
        Droid_UI[Touchpad & Canlı Ekran]
        Droid_Discovery[Keşif Yöneticisi (mDNS NsdManager)]
        Droid_WS[OkHttp WSS İstemcisi (TLS Pinning / TOFU)]
        Droid_UI --> Droid_WS
        Droid_Discovery --> Droid_WS
    end

    subgraph Masaüstü Sunucu ["Masaüstü Sunucu (Windows 11 & macOS / PyQt6)"]
        WSServer[TLS WSS Sunucusu (Port 8765)]
        mDNS[Zeroconf / Bonjour (_macremote._tcp, proto=2)]
        InputCtrl[Girdi Katmanı (Win32 SendInput / Quartz)]
        ScreenCap[Thread-Safe Ekran Yakalama (mss)]
        Relay[Pro WSS Relay Köprüsü (Caddy Let's Encrypt)]

        WSServer --> InputCtrl
        WSServer --> ScreenCap
        Relay -.-> WSServer
    end

    iOS_WS <==>|Şifreli wss:// JSON + JPEG Kareleri| WSServer
    Droid_WS <==>|Şifreli wss:// JSON + JPEG Kareleri| WSServer
```

---

## 📡 WebSocket Protokol v2 (`wss://`)

Mobil istemciler ile masaüstü sunucu arasındaki tüm iletişim yalnızca TLS şifreli WebSocket (`wss://`) üzerinden yerel ağda **8765** portundan veya Pro WAN WSS Relay için **:443** üzerinden gerçekleşir.

### 1. mDNS Keşif Üstverisi (`_macremote._tcp.local.`)
- `proto=2`
- `tls=1`
- `pin_len=6`
- `os=windows|macos`
- `fp=<64-hex-sha256>`

### 2. Kimlik Doğrulama El Sıkışması (6 Haneli PIN + Cihaz Kimliği)
```json
{
  "type": "auth",
  "proto": 2,
  "pin": "482910",
  "device_id": "a7f3c91d..."
}
```
Hatalı denemelerde artan süreli kilit (`5` / `10` / `15+` → `30 sn` / `120 sn` / `900 sn`) uygulanır ve `remaining_attempts` ile `retry_after` döndürülür.

### 3. Bağıl Fare Hareketi
```json
{
  "type": "mouse_move",
  "dx": 12.5,
  "dy": -4.2
}
```

### 4. Tıklama ve Sürükleme
- Sol Tık: `{"type": "mouse_click", "button": "left"}`
- Sağ Tık: `{"type": "mouse_click", "button": "right"}`
- Sürükleme Başlangıcı: `{"type": "mouse_drag_begin"}`
- Sürükleme Hareketi: `{"type": "mouse_drag_move", "dx": 10.0, "dy": 5.0}`
- Sürükleme Bitişi: `{"type": "mouse_drag_end"}`

### 5. Kaydırma
```json
{
  "type": "mouse_scroll",
  "dx": 0.0,
  "dy": 3.5
}
```

### 6. Klavye Girişi
```json
{
  "type": "key_press",
  "key": "enter"
}
```

### 7. Medya ve Ses Kontrolleri
```json
{
  "type": "media_control",
  "action": "play_pause"
}
```
*(Desteklenen eylemler: `play_pause`, `next`, `previous`, `volume_up`, `volume_down`, `mute`, `forward_10s`, `rewind_10s`)*

### 8. Dinamik Ekran Kalite Kademeleri
```json
{
  "type": "set_quality",
  "quality": "1600p"
}
```
*(Seçenekler: `800p`, `1200p`, `1600p`, `2200p`)*
