# CD Roleplay Website

Bu proje, FiveM loading screen'ından standalone bir web sitesine dönüştürülmüş CD Roleplay community sitesidir.

## 🚀 Özellikler

- **Responsive Design**: Tüm cihazlarda mükemmel görüntü
- **Müzik Player**: Otomatik playlist ile müzik çalma
- **Loading Animasyonları**: Görsel yüklenme efektleri
- **Team Showcase**: Ekip üyelerini sergileme
- **Güncellemeler**: Server update'lerini gösterme
- **SEO Optimized**: Arama motorları için optimize edilmiş
- **Domain Ready**: Doğrudan hosting'e yüklenebilir

## 📁 Proje Yapısı

```
website/
├── index.html              # Ana sayfa
├── assets/
│   ├── css/
│   │   └── style.css       # Ana stil dosyası
│   ├── js/
│   │   ├── config.js       # Konfigürasyon dosyası
│   │   └── main.js         # Ana JavaScript dosyası
│   ├── fonts/              # Font dosyaları
│   ├── images/             # Görsel dosyaları
│   │   ├── team/           # Ekip fotoğrafları
│   │   └── slide/          # Arka plan resimleri
│   ├── music/              # Müzik dosyaları
│   │   ├── shevchenko/
│   │   ├── kossandra/
│   │   ├── RISADA/
│   │   ├── dubai/
│   │   ├── tofas/
│   │   └── CUTE/
│   └── video/              # Video dosyaları
├── robots.txt              # Arama motoru kuralları
├── sitemap.xml             # Site haritası
├── .htaccess               # Apache server konfigürasyonu
└── README.md               # Bu dosya
```

## ⚙️ Konfigürasyon

### Temel Ayarlar
`assets/js/config.js` dosyasından aşağıdaki ayarları değiştirebilirsiniz:

- **Server IP**: `serverIP` ve `serverPort`
- **Site Bilgileri**: `siteName`, `siteDescription`
- **Dil**: `language` (TR/EN)
- **Sosyal Medya**: `socialMedia` objesi
- **Team Üyeleri**: `team` array'i
- **Müzik Listesi**: `playlist` array'i
- **Güncellemeler**: `updates` array'i

### Müzik Player
- Müzik dosyalarını `assets/music/` klasörüne ekleyin
- Her şarkı için bir klasör oluşturun (örn: `assets/music/sarki-adi/`)
- Her klasörde `.mp3` ve `.png` dosyası bulunmalı
- Config.js'de playlist'e şarkıyı ekleyin

### Team Üyeleri
- Fotoğrafları `assets/images/team/` klasörüne ekleyin
- Config.js'de team array'ine üye bilgilerini ekleyin

## 🌐 Hosting & Deployment

### Shared Hosting (Önerilen)
1. Tüm `website/` klasörü içeriğini hosting'inizin public_html klasörüne yükleyin
2. Domain'inizi hosting'e yönlendirin
3. SSL sertifikası aktifleştirin

### VPS/Dedicated Server
1. Apache/Nginx web server kurun
2. PHP desteği (opsiyonel)
3. SSL sertifikası yapılandırın
4. Dosyaları web root dizinine yükleyin

### CDN Entegrasyonu (Opsiyonel)
Daha hızlı yüklenme için:
- Cloudflare kullanın
- Görselleri ve müzik dosyalarını CDN'e yükleyin
- Config.js'de URL'leri güncelleyin

## 🔧 Özelleştirme

### Renkler
`assets/css/style.css` dosyasından CSS değişkenlerini düzenleyerek renkleri değiştirebilirsiniz.

### Animasyonlar
Loading animasyonları ve geçiş efektleri CSS ve JavaScript dosyalarından özelleştirilebilir.

### İçerik
Tüm metinler `assets/js/config.js` dosyasındaki `Translations` objesinden kontrol edilir.

## 📱 Responsive Breakpoints

- **Desktop**: 1200px ve üzeri
- **Tablet**: 768px - 1199px  
- **Mobile**: 767px ve altı

## 🎵 Desteklenen Dosya Formatları

- **Müzik**: MP3, OGG, WAV
- **Görsel**: PNG, JPG, JPEG, SVG, WebP
- **Video**: MP4, WebM
- **Font**: TTF, OTF, WOFF, WOFF2

## 🔒 Güvenlik

- XSS koruması
- CSRF koruması
- Content Security Policy (CSP)
- Secure headers
- File access kontrolü

## 📊 Analytics (Opsiyonel)

Google Analytics eklemek için `index.html` dosyasının `<head>` kısmına tracking kodunu ekleyin.

## 🐛 Sorun Giderme

### Müzik Çalmıyor
- Tarayıcı autoplay politikaları nedeniyle ilk tıklamadan sonra çalar
- Dosya yollarını kontrol edin
- Console'da hata mesajlarını inceleyin

### Fontlar Yüklenmiyor
- Font dosyalarının doğru yolda olduğunu kontrol edin
- `.htaccess` dosyasında CORS ayarlarını kontrol edin

### Responsive Sorunları
- CSS viewport meta tag'inin doğru olduğunu kontrol edin
- Browser developer tools ile test edin

## 📞 Destek

Herhangi bir sorun yaşarsanız:
1. Browser console'unu kontrol edin
2. Network tab'inde dosyaların yüklendiğini kontrol edin
3. Hosting provider'ınızın log dosyalarını inceleyin

## 📝 Güncelleme Notları

### v1.0.0 (21.10.2024)
- FiveM loading screen'dan web sitesine dönüşüm
- Responsive design eklendi
- SEO optimizasyonları yapıldı
- Domain deployment hazırlığı tamamlandı

---

**© 2024 CD Roleplay. Tüm hakları saklıdır.**