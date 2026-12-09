# 🌐 Remote Access & Pro WAN WSS Relay

<p align="center">
  <a href="Remote-Access-and-WAN"><b>🇬🇧 English</b></a> •
  <a href="Remote-Access-and-WAN-TR"><b>🇹🇷 Türkçe</b></a>
</p>

While local Wi-Fi (**LAN**) control is **100% free** with zero account required, **Desktop Remote Pro** enables encrypted **WAN** access over cellular data (4G/5G) or external Wi-Fi networks using a dedicated **TLS WSS Relay** (`wss://` via Caddy Let's Encrypt) and **6-character Device Linking**.

---

## 🛠️ How Pro WAN Relay Works

```mermaid
flowchart LR
    Phone[Mobile Client<br/>iOS / iPadOS / Android<br/>Pro Subscription] -->|WSS TLS :443| Caddy[Caddy Reverse Proxy<br/>Let's Encrypt HTTPS/WSS]
    Caddy --> Relay[Desktop Remote WSS Relay<br/>Transient Memory Bridge]
    Relay <-->|WSS TLS :443| Host[Desktop Remote Server<br/>Windows 11 / macOS]
```

1. **Zero Port Forwarding & Zero Stored Media:** Both the desktop host and mobile client open outbound TLS (`wss://`) connections on `:443` to the relay. Screen pixels and keystrokes are forwarded strictly in memory and are never logged or persisted.
2. **OS Keyring Token Security:** Linking your desktop generates a revocable `desktop_refresh_token` stored inside **Windows Credential Manager** or **macOS Keychain** via OS Keyring.
3. **Host-Side 6-Digit PIN & Rate Limiting:** Even across the WAN Relay, real client `peer_ip` + `device_id` metadata are forwarded so your desktop enforces the exact same **6-digit PIN** and **5-attempt progressive lockout**.
4. **Adaptive Bandwidth:** WAN sessions default to balanced `1200p` (`medium`) streaming for smooth responsiveness over mobile connections.

---

## 🚀 Linking & Connecting Over the Internet

### Step 1: Link Your Desktop Host (One-Time)
1. Sign in inside the mobile app (Google Sign-In or Sign in with Apple) with an active **Desktop Remote Pro** subscription.
2. On your Windows 11 or macOS server, click **Link Pro Account** to generate a 5-minute **6-character Device Link code** (and QR).
3. On mobile, go to **Settings → Device Link** and approve the 6-character code (or scan the link QR).

### Step 2: Start WAN Mode & Connect
1. Enable **Internet Access (WAN Relay)** on your desktop server and click **Start Server**.
2. Scan the WAN QR code from your mobile app (or select the linked WAN session) and enter the **6-digit PIN** displayed on your desktop.

> [!TIP]
> You can revoke all linked desktop tokens and delete your account anytime from **Settings → Delete Account** in the mobile app.
