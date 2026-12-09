# 🌐 Uzaktan Erişim & Pro WAN WSS Relay

<p align="center">
  <a href="Remote-Access-and-WAN"><b>🇬🇧 English</b></a> •
  <a href="Remote-Access-and-WAN-TR"><b>🇹🇷 Türkçe</b></a>
</p>

Yerel Wi-Fi (**LAN**) kontrolü hesap gerektirmeden **%100 ücretsiz** çalışırken, **Desktop Remote Pro** aboneliği mobil veri (4G/5G) veya dış Wi-Fi ağları üzerinden Caddy Let's Encrypt destekli **şifreli TLS WSS Relay (`wss://`)** ve **6 karakterli Device Link** ile uzaktan erişim sağlar.

---

## 🛠️ Pro WAN Relay Nasıl Çalışır?

```mermaid
flowchart LR
    Phone[Mobil İstemci<br/>iOS / iPadOS / Android<br/>Pro Abonelik] -->|WSS TLS :443| Caddy[Caddy Ters Vekil<br/>Let's Encrypt HTTPS/WSS]
    Caddy --> Relay[Desktop Remote WSS Relay<br/>Bellek İçi Geçici Köprü]
    Relay <-->|WSS TLS :443| Host[Desktop Remote Sunucu<br/>Windows 11 / macOS]
```

1. **Port Yönlendirme Yok & Kayıt Yok:** Hem masaüstü sunucu hem mobil istemci `:443` üzerinden dışarıya doğru TLS (`wss://`) bağlantısı kurar. Ekran pikselleri ve tuş vuruşları yalnızca bellekte anlık yönlendirilir, kesinlikle kaydedilmez.
2. **OS Keyring Güvenli Depolama:** Eşleştirme sonrası masaüstüne verilen iptal edilebilir `desktop_refresh_token`, OS Keyring aracılığıyla **Windows Credential Manager** veya **macOS Keychain** içinde saklanır.
3. **Masaüstünde 6 Haneli PIN & Kilit:** WAN Relay arkasında da gerçek istemci `peer_ip` + `device_id` bilgisi iletildiği için masaüstü sunucunuz aynı **6 haneli PIN** ve **5 hatalı deneme kilidi** korumasını uygular.
4. **Uyarlanabilir Kalite:** WAN oturumları mobil ağlarda akıcılık için varsayılan olarak `1200p` (`medium`) kalitesinde başlar.

---

## 🚀 İnternetten Bağlanma Adımları

### 1. Adım: Masaüstü Cihazını Bağlama (Tek Seferlik)
1. Aktif **Desktop Remote Pro** aboneliğinizle mobil uygulamada giriş yapın (Google ile Giriş veya Sign in with Apple).
2. Windows 11 veya macOS sunucunuzda **Pro Hesabı Bağla** butonuna tıklayarak 5 dakika geçerli **6 karakterli Device Link kodu** (veya QR) üretin.
3. Mobil uygulamada **Ayarlar → Cihaz Bağlama (Device Link)** ekranından bu kodu onaylayın.

### 2. Adım: WAN Modunu Başlatma & Bağlanma
1. Masaüstü sunucuda **İnternet Erişimi (WAN Relay)** seçeneğini açıp **Sunucuyu Başlat** deyin.
2. Mobil uygulamadan WAN QR kodunu tarayın ve masaüstündeki **6 haneli PIN**'i girerek bağlanın.

> [!TIP]
> Mobil uygulamada **Ayarlar → Hesabı Sil** adımını kullanarak istediğiniz zaman hesabınızı silebilir ve tüm bağlı masaüstü belirteçlerini anında iptal edebilirsiniz.
