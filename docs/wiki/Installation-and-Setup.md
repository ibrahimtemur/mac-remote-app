# 📦 Installation & Setup Guide

<p align="center">
  <a href="Installation-and-Setup"><b>🇬🇧 English</b></a> •
  <a href="Installation-and-Setup-TR"><b>🇹🇷 Türkçe</b></a>
</p>

This guide walks you through installing the **Desktop Remote** server on **Windows** or **macOS**, installing the **iOS** and **Android** mobile clients, and pairing securely over TLS (`wss://`).

---

## 1. Windows Server Installation

1. Install **Desktop Remote** from the [Microsoft Store](https://apps.microsoft.com/detail/9MWQBN375TSJ) (Store ID `9MWQBN375TSJ`), or download `DesktopRemote-Windows-v2.0.3-Setup.exe` from [Desktop Remote Releases](https://github.com/ibrahimtemur/mac-remote-app/releases/latest).
2. Launch **Desktop Remote** and allow **Private** network access for TCP port `8765` when prompted by Windows Defender Firewall.
3. Click **Start Server**.
4. *(Note on UAC)*: Windows blocks synthetic input to elevated Administrator windows unless Desktop Remote is also launched with matching privileges.

---

## 2. macOS Server Installation (Apple Silicon)

1. Download the Developer ID signed & Apple Notarized `DesktopRemote-macOS-v2.0.3.dmg` from [Desktop Remote Releases](https://github.com/ibrahimtemur/mac-remote-app/releases/latest).
2. Open the `.dmg` and drag **Desktop Remote.app** into `/Applications`.
3. Grant required permissions under **System Settings > Privacy & Security**:
   - **Accessibility** → Enable **Desktop Remote** (required for cursor & keyboard events).
   - **Screen Recording** → Enable **Desktop Remote** (required for live screen streaming).
4. Launch **Desktop Remote** and click **Start Server**.

---

## 3. Mobile Client Installation (iOS & Android)

- **iOS / iPadOS:** Install **Desktop Remote** from the [App Store](https://apps.apple.com/tr/app/desktop-remote/id6812348430?l=tr) and allow **Local Network** access when prompted.
- **Android:** Install **Desktop Remote** from [Google Play](https://play.google.com/store/apps/details?id=com.ibrahimtemur.macremote).

---

## 4. First-Time Pairing (Encrypted Local Wi-Fi)

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Mobile as Mobile App (iOS / Android)
    participant Host as Desktop Server (WSS Port 8765)

    User->>Host: Launch Desktop Remote & Click "Start Server"
    Host->>Host: Generate 6-Digit PIN & Broadcast mDNS (_macremote._tcp, proto=2, fp=...)
    User->>Mobile: Open App on Same Wi-Fi (or Scan QR Code)
    Mobile->>Mobile: Verify ECDSA P-256 SHA-256 Fingerprint (Pinning / TOFU)
    User->>Mobile: Enter 6-Digit PIN
    Mobile->>Host: wss:// Auth Handshake (Constant-Time PIN Check)
    Host-->>Mobile: Authenticated (or Progressive Lockout After 5 Failures)
    Mobile->>Host: Send Encrypted Touch / Keyboard / Media Events
    Host-->>Mobile: Stream Live JPEG Screen Frames
```

1. Click **Start Server** on your Windows or macOS computer. A random **6-digit PIN** and **QR code** (containing `wss://` URL and SHA-256 certificate fingerprint — never the PIN) will appear.
2. On mobile, tap your discovered computer (or scan the QR code). If connecting by manual IP, confirm the **TOFU** TLS fingerprint matching your desktop panel.
3. Enter the **6-digit PIN** and start controlling.
