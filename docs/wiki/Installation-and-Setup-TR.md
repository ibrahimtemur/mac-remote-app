# 📦 Kurulum & Başlangıç Rehberi

<p align="center">
  <a href="Installation-and-Setup"><b>🇬🇧 English</b></a> •
  <a href="Installation-and-Setup-TR"><b>🇹🇷 Türkçe</b></a>
</p>

Bu rehber; **Windows** veya **macOS** üzerine **Desktop Remote** sunucusunu kurmanız, **iOS** / **Android** mobil istemcilerini yüklemeniz ve TLS (`wss://`) üzerinden güvenli eşleşme yapmanız için gereken adımları içerir.

---

## 1. Windows Sunucu Kurulumu

1. [Microsoft Store](https://apps.microsoft.com/detail/9MWQBN375TSJ) üzerinden **Desktop Remote**'u yükleyin (Store ID `9MWQBN375TSJ`) veya [Desktop Remote Sürümler](https://github.com/ibrahimtemur/mac-remote-app/releases/latest) sayfasından taşınabilir `DesktopRemote-Windows-v2.0.3-Setup.exe` arşivini indirin.
2. **Desktop Remote**'u başlatın; Windows Defender Güvenlik Duvarı TCP `8765` portu için izin isterse **Özel (Private)** ağlara izin verin.
3. **Sunucuyu Başlat** butonuna tıklayın.
4. *(UAC Notu)*: Windows güvenlik mimarisi (UIPI), yönetici olarak açılan pencerelere standart kullanıcının girdi göndermesini engeller; böyle bir pencereyi yönetmek için sunucuyu da yönetici olarak başlatabilirsiniz.

---

## 2. macOS Sunucu Kurulumu (Apple Silicon)

1. [Desktop Remote Sürümler](https://github.com/ibrahimtemur/mac-remote-app/releases/latest) sayfasından Developer ID imzalı ve Apple Notarized `DesktopRemote-macOS-v2.0.3.dmg` dosyasını indirin.
2. `.dmg` dosyasını açıp **Desktop Remote.app** uygulamasını `/Applications` klasörüne sürükleyin.
3. **Sistem Ayarları > Gizlilik ve Güvenlik** altından şu iki izni verin:
   - **Erişilebilirlik (Accessibility)** → **Desktop Remote** iznini açın.
   - **Ekran Kaydı (Screen Recording)** → **Desktop Remote** iznini açın.
4. Uygulamayı başlatın ve **Sunucuyu Başlat** butonuna tıklayın.

---

## 3. Mobil İstemci Kurulumu (iOS & Android)

- **iOS / iPadOS:** **Desktop Remote**'u [App Store](https://apps.apple.com/tr/app/desktop-remote/id6812348430?l=tr) üzerinden yükleyin ve istendiğinde **Yerel Ağ** iznini onaylayın.
- **Android:** [Google Play Store](https://play.google.com/store/apps/details?id=com.ibrahimtemur.macremote) üzerinden yükleyin.

---

## 4. İlk Eşleştirme (Şifreli Yerel Wi-Fi)

```mermaid
sequenceDiagram
    autonumber
    actor Kullanici as Kullanıcı
    participant Mobil as Mobil Uygulama (iOS / Android)
    participant Sunucu as Masaüstü Sunucu (WSS Port 8765)

    Kullanici->>Sunucu: Desktop Remote'u Aç & "Sunucuyu Başlat"a Tıkla
    Sunucu->>Sunucu: 6 Haneli PIN Üret & mDNS Yayınla (_macremote._tcp, proto=2, fp=...)
    Kullanici->>Mobil: Aynı Wi-Fi'da Uygulamayı Aç (veya QR Tara)
    Mobil->>Mobil: ECDSA P-256 SHA-256 Parmak İzini Doğrula (Pinning / TOFU)
    Kullanici->>Mobil: 6 Haneli PIN'i Gir
    Mobil->>Sunucu: wss:// El Sıkışma (Sabit Zamanlı PIN Kontrolü)
    Sunucu-->>Mobil: Doğrulandı (veya 5 Hatalı Denemede Kilit)
    Mobil->>Sunucu: Şifreli Dokunma / Klavye / Medya Komutları Gönder
    Sunucu-->>Mobil: Canlı JPEG Ekran Kareleri Akışı
```

1. Bilgisayarınızda **Sunucuyu Başlat** butonuna tıklayın; ekranda rastgele **6 haneli PIN** ve **QR kod** (yalnızca `wss://` adresi ve SHA-256 parmak izi içerir, PIN içermez) belirecektir.
2. Mobil uygulamada keşfedilen bilgisayarınıza dokunun (veya QR kodu taratın). Manuel IP girerseniz masaüstündeki parmak iziyle eşleşen **TOFU** onayını verin.
3. **6 haneli PIN**'i girip kontrole başlayın.
