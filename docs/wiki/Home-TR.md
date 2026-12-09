# 🖥️ Desktop Remote Wiki'ye Hoş Geldiniz

<p align="center">
  <a href="Home"><b>🇬🇧 English</b></a> •
  <a href="Home-TR"><b>🇹🇷 Türkçe</b></a>
</p>

**Desktop Remote**, **iPhone, iPad veya Android** cihazınızı **Windows 11 ve macOS** için donanım düzeyinde şifreli bir kablosuz dokunmatik yüzeye (trackpad), klavyeye, medya kumandasına ve canlı ekran yansıtıcısına dönüştüren uzaktan kontrol paketidir.

---

## 🚀 Öne Çıkan Özellikler

- **🖥️ Çapraz Platform Sunucu (Windows 11 & macOS):** Windows 11'de yerel Win32 `SendInput` (HiDPI & Unicode) ve macOS'ta CoreGraphics (`Quartz`) desteği.
- **⚡ Anında Keşif (Sıfır Kurulum):** iOS (`NWBrowser`) ve Android (`NsdManager`) üzerinde mDNS / Bonjour (`_macremote._tcp.local.`, `proto=2`) ile yerel Wi-Fi'daki bilgisayarı otomatik bulma.
- **🔒 Zorunlu TLS (`wss://`) & 6 Haneli PIN:** SHA-256 sertifika sabitleme / TOFU doğrulaması ve 5 hatalı denemede artan süreli kilit korumalı 6 haneli PIN.
- **🖥️ Canlı Ekran Yansıtma (800p – 2200p):** 4 çözünürlük kademesi (**800p**, **1200p**, **1600p**, **2200p**), yatay tam ekran ve taşınabilir dokunmatik çekmece.
- **🌐 Ücretsiz LAN + Pro WAN WSS Relay:** Hesap gerektirmeyen %100 ücretsiz yerel Wi-Fi kontrolü (trackpad üzerinde sıfır reklam) ve isteğe bağlı Pro aboneler için Caddy Let's Encrypt `wss://` Relay + 6 karakterli Device Link.
- **🌐 Çift Dilli Dark & Light Arayüz:** Masaüstü, iOS ve Android genelinde eksiksiz Türkçe ve İngilizce desteği.

---

## 🗺️ Dokümantasyon İndeksi

| Bölüm | Açıklama |
| :--- | :--- |
| [📦 **Kurulum & Başlangıç**](Installation-and-Setup-TR) | Windows 11, macOS, iOS ve Android kurulum adımları, izinler ve QR/PIN eşleştirme. |
| [🌐 **Uzaktan Erişim & WAN Relay**](Remote-Access-and-WAN-TR) | Pro WAN şifreli WSS Relay ve 6 karakterli Device Link kurulumu. |
| [🖐️ **Hareketler & Kontroller**](Gestures-and-Controls-TR) | Çoklu dokunma hareketleri, klavye kısayolları, medya çubuğu ve kalite kademeleri. |
| [🔧 **Sorun Giderme & SSS**](Troubleshooting-and-FAQ-TR) | Güvenlik duvarı kuralları, TOFU onayı, UAC uyarısı, PIN kilidi ve izin çözümleri. |
| [🏗️ **Mimari & Protokoller**](Architecture-and-Development-TR) | v2.0 `wss://` protokol özeti, mDNS TXT üstverisi ve güvenlik sınırları. |

---

## 📱 Desteklenen Platformlar
- **Windows 11 Sunucu:** Windows 10/11 (x64) — `DesktopRemote-Setup-2.0.0.exe` kurulum paketi veya taşınabilir `.zip`.
- **macOS Sunucu:** macOS Monterey (12.0)+ (Apple Silicon & Intel) — `DesktopRemote-v2.0.0.dmg` veya App Store `.pkg`.
- **iOS İstemci:** iOS / iPadOS 16.0+ (SwiftUI).
- **Android İstemci:** Android 8.0 (API 26) – Android 16 (API 36+).
