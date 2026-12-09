# Security Policy

## ⚠️ Security Overview for Desktop Remote

Because **Desktop Remote** provides hardware-level remote control capabilities (mouse emulation, keystrokes, live screen capture, and system shortcuts) over your **Windows 11** or **macOS** computer from iOS and Android devices, security and responsible disclosure are our highest priorities.

---

## 🛡️ Supported Versions

We release security fixes and updates for the following versions:

| Version | Supported |
| :--- | :--- |
| `2.0.x` | :white_check_mark: Supported |
| `< 2.0` | :x: End of Life (upgrade to v2.0.0+ required for mandatory TLS & 6-digit PIN) |

---

## 🔒 v2.0 Security Architecture

1. **Mandatory Encrypted Transport (`wss://`):**
   - All LAN and WAN WebSocket connections enforce TLS 1.2+ (`wss://`). Unencrypted plain connections are rejected on both Android (`usesCleartextTraffic="false"`) and iOS (App Transport Security enabled).
   - Desktop hosts generate a persistent ECDSA P-256 certificate (`server.crt` / `server.key`) and advertise its SHA-256 fingerprint via mDNS TXT (`proto=2`, `fp=...`) and QR payloads.
   - Manual LAN IP connections enforce **Trust-On-First-Use (TOFU)** fingerprint verification before sending any PIN or input command.

2. **6-Digit CSPRNG PIN & Brute-Force Lockout:**
   - Every session generates a cryptographically random 6-digit PIN (`secrets`) verified with constant-time `hmac.compare_digest`.
   - `PinRateLimiter` enforces progressive lockouts across `(peer_ip, device_id)`, `peer_ip`, and global failure counters (5 / 10 / 15+ failed attempts → 30s / 120s / 900s lockout).

3. **Pro WAN WSS Relay & OS Keyring Storage:**
   - Remote internet access routes exclusively over Let's Encrypt HTTPS/WSS (`:443`) terminated by Caddy in front of the isolated `desktop-remote-relay` service. Legacy plain tunnels are decommissioned and blocked.
   - Linked desktop refresh tokens (`desktop_refresh_token`) are stored in the operating system's secure vault (`Windows Credential Manager` or `macOS Keychain` via `keyring`) — never in plaintext files.
   - Users can revoke all linked hosts and delete their Firebase account at any time via **Settings → Delete Account** (`DELETE /v1/account/devices`).

4. **Operating System Privilege Boundaries:**
   - **Windows 11:** Distributed as a Microsoft Store MSIX package (`runFullTrust` + `privateNetworkClientServer` + `internetClientServer`) and portable ZIP (`DesktopRemote-Windows-v2.0.0.zip`). Scopes inbound access to Private networks on TCP `8765`, and elevated UAC/UIPI windows are never bypassed silently.
   - **macOS:** Requires explicit user approval under **System Settings > Privacy & Security > Accessibility** and **Screen Recording**.

---

## 🚨 Reporting a Vulnerability

If you discover a security vulnerability in **Desktop Remote**:

1. **DO NOT** disclose the issue publicly (GitHub Issues, social media, or forums) before a fix is released.
2. Submit a confidential report via **GitHub Security Advisories** or email **`ibrahimtemur847@gmail.com`** directly.
3. Include detailed reproduction steps, affected platform/version (`Windows 11`, `macOS`, `iOS`, `Android`, or `Relay`), and impact assessment.
4. We acknowledge reports within **48 hours** and target coordinated remediation within **7 business days**.
