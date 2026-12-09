# 🔧 Troubleshooting & FAQ

<p align="center">
  <a href="Troubleshooting-and-FAQ"><b>🇬🇧 English</b></a> •
  <a href="Troubleshooting-and-FAQ-TR"><b>🇹🇷 Türkçe</b></a>
</p>

Solutions to the most common questions and connection issues when using **Desktop Remote v2.0** on Windows 11, macOS, iOS, and Android.

---

## ❓ Frequently Asked Questions

### Q1: My phone cannot discover my computer automatically.
**Checklist:**
1. **Same Wi-Fi Check:** Verify that both your computer and mobile device are on the **exact same Wi-Fi network** (not a Guest network with AP/Client Isolation).
2. **Windows Defender Firewall:** Ensure the Private-profile inbound rule for **Desktop Remote (TCP 8765)** is enabled (automatically added by `DesktopRemote-Setup-2.0.0.exe`).
3. **macOS Firewall & Local Network:** Allow incoming connections for `Desktop Remote.app` under **System Settings > Network > Firewall**, and ensure Local Network access is enabled on iOS.
4. **Manual `wss://` Connection (TOFU):** Enter `wss://<LAN-IP>:8765` in Manual Connection and verify the SHA-256 fingerprint shown in the **Trust-On-First-Use (TOFU)** prompt matches your desktop panel.

---

### Q2: I connected to Windows 11, but clicks don't affect Task Manager or Admin windows.
**Cause:** Windows User Interface Privilege Isolation (UIPI) prevents non-elevated apps from sending input to elevated Administrator windows.
**Solution:** Close Desktop Remote and launch it via **Right-click → Run as Administrator** when you need to interact with elevated windows.

---

### Q3: I connected to macOS, but the cursor doesn't move or the screen is blank.
**Cause:** macOS Accessibility or Screen Recording permissions are missing.
**Solution:**
1. Open **System Settings > Privacy & Security > Accessibility** and enable **Desktop Remote**.
2. Open **System Settings > Privacy & Security > Screen Recording** and enable **Desktop Remote**.
3. Restart **Desktop Remote.app**.

---

### Q4: I see a "Too many failed PIN attempts" lockout timer.
**Cause:** For security, Desktop Remote enforces progressive lockouts after 5 incorrect 6-digit PIN entries (`30s`, `120s`, `900s`).
**Solution:** Wait for the live countdown to finish (or click **Restart Server** on the desktop host to generate a fresh 6-digit PIN).

---

### Q5: How do I upgrade from v1.x to v2.0?
v2.0 enforces `wss://` TLS encryption and 6-digit PINs (`proto=2`). If your mobile app shows an "Upgrade Desktop Server" warning, download **Desktop Remote v2.0.0** from [Releases](https://github.com/ibrahimtemur/mac-remote-app/releases/latest) on your computer.

---

### Q6: Is my data safe? Does Desktop Remote store screen frames or keystrokes?
- All LAN and WAN connections use mandatory TLS (`wss://`) with SHA-256 certificate pinning or Let's Encrypt HTTPS/WSS.
- Screen pixels and input events stay strictly in transient memory and are **never recorded or logged**.
- See the [Privacy Policy](https://ibrahimtemur.github.io/mac-remote-app/privacy-policy.html) and [Security Policy](https://github.com/ibrahimtemur/mac-remote-app/blob/main/SECURITY.md) for details.
