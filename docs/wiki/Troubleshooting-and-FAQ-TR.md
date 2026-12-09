# 🔧 Sorun Giderme & Sıkça Sorulan Sorular

<p align="center">
  <a href="Troubleshooting-and-FAQ"><b>🇬🇧 English</b></a> •
  <a href="Troubleshooting-and-FAQ-TR"><b>🇹🇷 Türkçe</b></a>
</p>

Windows 11, macOS, iOS ve Android üzerinde **Desktop Remote v2.0** kullanırken karşılaşabileceğiniz yaygın sorunlar ve çözümleri:

---

## ❓ Sıkça Sorulan Sorular

### S1: Telefonum bilgisayarımı otomatik olarak bulamıyor.
**Kontrol Listesi:**
1. **Aynı Wi-Fi Kontrolü:** Bilgisayarınızın ve telefonunuzun **birebir aynı Wi-Fi ağına** bağlı olduğundan ve *AP/İstemci İzolasyonu* olan bir misafir ağında olmadığınızdan emin olun.
2. **Windows Defender Güvenlik Duvarı:** Özel (Private) ağ profilinde **Desktop Remote (TCP 8765)** gelen kuralının açık olduğunu doğrulayın (`DesktopRemote-Setup-2.0.0.exe` bunu otomatik ekler).
3. **macOS Güvenlik Duvarı & iOS Yerel Ağ:** **Sistem Ayarları > Ağ > Güvenlik Duvarı** altında `Desktop Remote.app` izinli olmalı; iOS'ta **Yerel Ağ** izni verilmiş olmalıdır.
4. **Manuel `wss://` Bağlantısı (TOFU):** Manuel Bağlantı alanına `wss://<YEREL-IP>:8765` yazın ve **TOFU** onay penceresinde görünen SHA-256 parmak izinin masaüstü ekranındakiyle eşleştiğini onaylayın.

---

### S2: Windows 11'de Görev Yöneticisi veya Yönetici pencerelerine tıklayamıyorum.
**Sebep:** Windows Kullanıcı Arayüzü Ayrıcalık İzolasyonu (UIPI), standart izinli uygulamaların Yönetici (UAC) pencerelerine girdi göndermesini engeller.
**Çözüm:** Yükseltilmiş pencereleri kontrol etmek için Desktop Remote'u kapatıp **Sağ Tık → Yönetici olarak çalıştır** ile başlatın.

---

### S3: macOS'ta bağlantı kuruldu ama imleç hareket etmiyor veya ekran siyah görünüyor.
**Sebep:** macOS Erişilebilirlik veya Ekran Kaydı izni eksik.
**Çözüm:**
1. **Sistem Ayarları > Gizlilik ve Güvenlik > Erişilebilirlik** bölümünden **Desktop Remote**'u açın.
2. **Ekran Kaydı** bölümünden **Desktop Remote**'u açın.
3. Uygulamayı yeniden başlatın.

---

### S4: "Çok fazla hatalı PIN denemesi" kilit sayacı görünüyor.
**Sebep:** Güvenlik gereği 5 hatalı 6 haneli PIN girişinden sonra artan süreli kilit (`30 sn`, `120 sn`, `900 sn`) devreye girer.
**Çözüm:** Geri sayımın bitmesini bekleyin (veya masaüstü sunucuda **Sunucuyu Yeniden Başlat** ile yeni bir 6 haneli PIN üretin).

---

### S5: Eski v1.x sunucudan v2.0'a nasıl geçerim?
v2.0 zorunlu `wss://` TLS şifrelemesi ve 6 haneli PIN (`proto=2`) kullanır. Mobil uygulama "Masaüstü Sunucuyu Güncelle" uyarısı veriyorsa [Releases](https://github.com/ibrahimtemur/mac-remote-app/releases/latest) sayfasından **Desktop Remote v2.0.0** masaüstü sürümünü yükleyin.

---

### S6: Verilerim güvende mi? Ekranım veya tuş vuruşlarım kaydediliyor mu?
- Tüm LAN ve WAN bağlantıları SHA-256 sertifika sabitlemeli veya Let's Encrypt korumalı zorunlu `wss://` TLS kullanır.
- Ekran kareleri ve girdi komutları yalnızca geçici bellekte işlenir, **asla kaydedilmez veya saklanmaz**.
- Ayrıntılar için [Gizlilik Politikası](https://ibrahimtemur.github.io/mac-remote-app/privacy-policy.html) ve [Güvenlik Politikası](https://github.com/ibrahimtemur/mac-remote-app/blob/main/SECURITY.md) sayfalarını inceleyebilirsiniz.
