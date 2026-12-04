<div align="center">

# 🍎 Mac Remote

### iOS (iPhone & iPad) ve Android Cihazlardan macOS için Ultra Düşük Gecikmeli Kablosuz Trackpad, Klavye ve Canlı Ekran Yansıtma

<p align="center">
  <a href="README.md"><img src="https://flagcdn.com/w20/gb.png" width="20" alt="EN"> <b>English</b></a> •
  <a href="README.tr.md"><img src="https://flagcdn.com/w20/tr.png" width="20" alt="TR"> <b>Türkçe</b></a>
</p>

[![Sürüm](https://img.shields.io/badge/Release-v1.5.0-blue?style=for-the-badge)](https://github.com/ibrahimtemur/mac-remote-app/releases/latest)
[![Lisans: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-macOS%20%7C%20iOS%20%7C%20Android-black?style=for-the-badge&logo=apple)](https://github.com/ibrahimtemur/mac-remote-app)
[![Dokümantasyon Wiki](https://img.shields.io/badge/Documentation-Wiki-orange?style=for-the-badge)](https://github.com/ibrahimtemur/mac-remote-app/wiki)

[![Google Play'den Edinin](https://img.shields.io/badge/Google_Play-414141?style=for-the-badge&logo=google-play&logoColor=white)](https://play.google.com/store/apps/details?id=com.ibrahimtemur.macremote)
[![App Store'dan İndirin](https://img.shields.io/badge/App_Store-0D0D0D?style=for-the-badge&logo=apple&logoColor=white)](https://apps.apple.com/tr/app/desktop-remote/id6812348430?l=tr)

<br/>

**iPhone, iPad veya Android** cihazınızı hem yerel Wi-Fi (LAN) hem de İnternet (WAN) üzerinden macOS için yüksek hassasiyetli, donanım düzeyinde kablosuz bir trackpad, medya kumandası, klavye ve kristal netliğinde canlı ekran yansıtıcısına dönüştürün.

[Özellikler](#ozellikler) • [Nasıl Çalışır](#nasil-calisir) • [Kurulum](#kurulum) • [Güvenlik](#guvenlik) • [Wiki](https://github.com/ibrahimtemur/mac-remote-app/wiki)

</div>

---

## 📸 Ekran Görüntüleri

<div align="center">
  <h3><img src="https://flagcdn.com/w40/gb.png" width="24" alt="EN"> İngilizce Arayüz</h3>
  <table>
    <tr>
      <td align="center"><b>1. Mobil Keşif & Bağlantı</b></td>
      <td align="center"><b>2. Trackpad, Yansıtma & Kalite</b></td>
      <td align="center"><b>3. macOS Sunucu Kontrol Paneli</b></td>
    </tr>
    <tr>
      <td align="center" valign="top"><img src="screenshots/en1.png" alt="Bağlantı Ekranı (EN)" width="230"/></td>
      <td align="center" valign="top"><img src="screenshots/en2.png" alt="Trackpad ve Canlı Ekran (EN)" width="230"/></td>
      <td align="center" valign="top"><img src="screenshots/mac_server_en.png" alt="macOS Sunucu Arayüzü (EN)" width="280"/></td>
    </tr>
  </table>

  <h3><img src="https://flagcdn.com/w40/tr.png" width="24" alt="TR"> Türkçe Arayüz</h3>
  <table>
    <tr>
      <td align="center"><b>1. Cihaz Keşfi & Bağlantı</b></td>
      <td align="center"><b>2. Trackpad, Ekran & Kalite Menüsü</b></td>
      <td align="center"><b>3. macOS Sunucu Kontrol Paneli</b></td>
    </tr>
    <tr>
      <td align="center" valign="top"><img src="screenshots/tr1.png" alt="Bağlantı Ekranı (TR)" width="230"/></td>
      <td align="center" valign="top"><img src="screenshots/tr2.png" alt="Trackpad ve Canlı Ekran (TR)" width="230"/></td>
      <td align="center" valign="top"><img src="screenshots/mac_server_tr.png" alt="macOS Sunucu Arayüzü (TR)" width="280"/></td>
    </tr>
  </table>
</div>

---

<a id="ozellikler"></a>
## ✨ Temel Özellikler

- 🖱️ **Donanım Düzeyinde Trackpad Emülasyonu:**
  - **Akıcı İmleç Hareketi:** macOS CoreGraphics üzerinden piksel altı hassasiyetle sentetik olay iletimi.
  - **Doğal Çoklu Dokunma Hareketleri:** 1 parmak dokunuş (sol tık), 1 parmak uzun basma veya 2 parmak dokunuş (sağ tık) ve akıcı 2 parmak kaydırma (dikey ve yatay).
  - **Metin Seçimi ve Sürükle-Bırak:** Çift dokunup sürükleme veya özel **"Metin Seç"** butonu ile yerleşik `kCGEventLeftMouseDragged` desteği.
  - **Dock ve Aktif Köşe Tetikleme:** İmleç hızı ve kenar algılama sayesinde macOS Dock ve Mission Control / Aktif Köşelere kolayca erişin.
- 📺 **Dinamik Canlı Ekran Yansıtma:**
  - Yerel ScreenCapture API (`mss`) destekli ultra hızlı JPEG kare akışı.
  - **4 Dinamik Çözünürlük Seviyesi:** **800p** (Hızlı / Düşük Veri), **1200p** (Dengeli), **1600p** (Keskin Metin / Kodlama) ve **2200p** (Ultra HD Kristal Netlik) arasında anında geçiş yapın.
  - Tam ekran düzeni, yüzen dokunmatik yüzey çekmecesi ve otomatik dönen yatay arayüz ile iPhone ve iPad geniş ekranlarına tam uyum.
  - Önizleme ekranında etkileşimli imleç göstergesini açıp kapatma.
- 🎵 **Özel Medya ve Sistem Kontrol Çubuğu:**
  - Oynat/Duraklat, Sonraki Parça, Önceki Parça.
  - Video ve müzik oynatıcılar için 10 saniye ileri ve geri sarma.
  - Yerel sistem ses tuşları (Sesi Aç, Sesi Kıs, Sessize Al).
- ⌨️ **Genişletilebilir Sanal Klavye:**
  - Hızlı yardımcı tuşlara sahip tam klavye: `␣ Boşluk`, `⌫ Sil`, `⏎ Enter` ve `Esc`.
  - Tuş takılması veya tekrarlama olmadan tek vuruşta metin iletimi.
- 🌐 **Sıfır Yapılandırmalı Ağ ve Uzaktan Erişim:**
  - **Yerel Ağ (LAN):** iOS (`NWBrowser`) ve Android (`NsdManager`) üzerinde Bonjour / mDNS (`_macremote._tcp.local.`) ile otomatik Mac keşfi.
  - **İnternet Erişimi (WAN):** Yerleşik bağımsız ters tünel (reverse tunnel) ve QR kod oluşturma. Router portu açmadan mobil veri veya harici bir Wi-Fi ağı üzerinden Mac'inizi kontrol edin.
  - **Dinamik 4 Haneli PIN Güvenliği:** Hızlı ve güvenli el sıkışma (handshake) doğrulaması.
- 🍏 **Apple Developer ID İmzalı ve Notarized:**
  - macOS uygulaması, resmi Apple Developer ID ile imzalanmış ve Apple güvenlik taramasından geçmiş `.dmg` yükleyicisi olarak dağıtılır.

---

<a id="nasil-calisir"></a>
## 🏗️ Mimari ve Çalışma Mantığı

```
┌─────────────────────────────────┐
│          Mobil İstemci          │
│  • iOS (SwiftUI / Network.fw)   │
│  • Android (Compose / OkHttp)   │
└────────────────┬────────────────┘
                 │
                 ├── 1. Bonjour Otomatik Keşif (LAN: _macremote._tcp.local.)
                 ├── 2. 4 Haneli PIN El Sıkışma Doğrulaması
                 ├── 3. JSON Kontrol Komutları (Dokunma, Hareketler, Tuşlar) ───► ┌───────────────────────────┐
                 │                                                                │       macOS Sunucu        │
                 │                                                                │   (Python 3.9+ / PyQt6)   │
                 │                                                                ├───────────────────────────┤
                 │                                                                │ • Zeroconf Yayıncısı      │
                 │                                                                │ • Asyncio WebSocket       │
                 │                                                                │ • CoreGraphics (Quartz)   │
                 └── 4. Gerçek Zamanlı JPEG Ekran Akışı ◄──────────────────────── │ • Yerel 'mss' Yakalayıcı  │
                                                                                  └───────────────────────────┘
```

1. **Keşif ve Eşleştirme:**
  - macOS sunucusu başladığında Zeroconf / Bonjour (`_macremote._tcp.local.`) aracılığıyla yerel ağda kendini duyurur.
  - iOS (`NWBrowser`) ve Android (`NsdManager`) Mac sunucusunu otomatik olarak listeler.
  - İstemci, Mac ekranında gösterilen 4 haneli PIN ile el sıkışmayı tamamlar.
2. **Girdi İletimi:**
  - Dokunma ve hareket olayları hafif JSON WebSocket paketleri olarak gönderilir.
  - Sunucu bu paketleri macOS CoreGraphics Quartz olaylarına dönüştürerek donanım düzeyinde girdi sağlar.
3. **Ekran Yansıtma:**
  - Ekran kareleri seçilen çözünürlükte yakalanır, JPEG tamponlarına sıkıştırılır ve doğrudan GPU üzerinde çizilmek üzere WebSocket üzerinden mobil cihaza gönderilir.

---

<a id="kurulum"></a>
## 📥 Kurulum

### 🍏 macOS (Sunucu)
1. [Sürümler (Releases)](https://github.com/ibrahimtemur/mac-remote-app/releases/latest) sayfasına gidin ve `MacRemote-v1.5.0.dmg` dosyasını indirin.
2. DMG dosyasını açın ve **Mac Remote.app** uygulamasını `/Applications` (Uygulamalar) klasörüne sürükleyin.
3. **Erişilebilirlik ve Ekran Kaydı İzinleri:**
  - **Sistem Ayarları** > **Gizlilik ve Güvenlik** > **Erişilebilirlik** bölümüne gidin ve Mac Remote uygulamasına izin verin.
  - **Ekran Kaydı** altında, ekranınızı yayınlayabilmesi için Mac Remote uygulamasına izin verin.
4. **Mac Remote** uygulamasını açın, **Sunucuyu Başlat (Start Server)** butonuna tıklayın ve ekrandaki 4 haneli PIN kodunu not edin.

### 📱 iOS (iPhone & iPad İstemcisi)
1. [App Store](https://apps.apple.com/tr/app/desktop-remote/id6812348430?l=tr) üzerinden Mac Remote uygulamasını yükleyin.
2. Cihazınızın Mac ile aynı Wi-Fi ağında olduğundan emin olun (veya Mac'inizde gösterilen WAN uzak adresini girin / ekrandaki QR kodu okutun).
3. Otomatik olarak bulunan Mac'inizi seçin (veya manuel / QR ile bağlanın), 4 haneli PIN kodunu girin ve bağlanın.

### 🤖 Android (İstemci)
1. [Google Play Store](https://play.google.com/store/apps/details?id=com.ibrahimtemur.macremote) üzerinden Mac Remote uygulamasını yükleyin.
2. **Mac Remote** uygulamasını açın, Mac'inizi seçin (veya QR kodu okutun), PIN kodunu girin ve bağlanın.

---

<a id="guvenlik"></a>
## 🔒 Güvenlik

Mac Remote sistem düzeyinde uzaktan erişim sağladığı için:
- Her oturum dinamik 4 haneli PIN doğrulaması ile korunur.
- Yerel Wi-Fi trafiği asla yerel ağınızın dışına çıkmaz.
- İnternet bağlantıları, Oracle Cloud Always Free VPS üzerinde çalışan izole bir ters TCP tüneli kullanır.
- macOS sunucusu resmi bir Apple Developer ID ile imzalanmış ve Apple Notary tarafından onaylanmıştır.
- Sorumlu bildirim yönergeleri için [Güvenlik Politikamıza (SECURITY.md)](SECURITY.md) göz atın.

---

## 🗺️ Yol Haritası

- [x] Çoklu dokunma hareketleri (Sol Tık, Sağ Tık, 2 Parmak Kaydırma, Sürükleyerek Seçim)
- [x] Dinamik ekran kalitesi kademeleri (800p - 2200p)
- [x] Bağımsız ters tünel ve QR kod ile WAN üzerinden uzaktan erişim
- [x] Yerel iOS (iPhone & iPad) SwiftUI istemcisi
- [x] Apple Developer ID imzalı ve Notarized macOS DMG yükleyicisi
- [ ] Doğrudan WebRTC P2P bağlantı modu
- [ ] Çevrimdışı ortamlar için Bluetooth LE yedek bağlantısı
- [ ] macOS üzerinde çoklu monitör seçici
- [ ] Mobilde biyometrik (Face ID / Parmak İzi) hızlı kilit açma
- [ ] Mac'ten mobil cihazlara ses aktarımı

---

## 📄 Lisans

Bu proje **MIT Lisansı** altında lisanslanmıştır; ayrıntılar için [LICENSE](LICENSE) dosyasına bakın.

---

<div align="center">
  <sub>Mac, iOS ve Android arasında kusursuz bir deneyim için ❤️ ile geliştirildi.</sub>
</div>
