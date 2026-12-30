<img width="150" height="150" alt="ntd" src="https://github.com/user-attachments/assets/fd0439ce-2743-4730-8209-8bd33b859a9d" />![Uploading n<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 64 64"><defs><linearGradient id="g" x2="1" y2="1"><stop stop-color="#8b5cf6"/><stop offset="1" stop-color="#22d3ee"/></linearGradient></defs><rect width="64" height="64" rx="16" fill="#08080c"/><path d="M16 48V16l32 32V16" fill="none" stroke="url(#g)" stroke-width="8" stroke-linecap="round" stroke-linejoin="round"/></svg>
td.svg…]()

<p align="center">
  <img src="ntd.svg" width="128" alt="NTD logosu">
</p>

<h1 align="center">NTD Browser</h1>

<p align="center">
  Rust ile yazılmış, Windows'un WebView2 (Chromium) motorunu kullanan küçük ve hafif bir tarayıcı.
</p>

<p align="center">
  <a href="../../releases/latest"><b>Son sürümü indir</b></a> ·
  <a href="../../releases">Bütün sürümler</a>
</p>

---

## İçindekiler

- [Hangi dosyayı indireyim?](#hangi-dosyayı-indireyim)
- [Kurulum](#kurulum)
- [Özellikler](#özellikler)
- [Klavye kısayolları](#klavye-kısayolları)
- [Gizlilik](#gizlilik)
- [Kaynaktan derleme](#kaynaktan-derleme)
- [Proje yapısı](#proje-yapısı)
- [Sorun giderme](#sorun-giderme)

## Hangi dosyayı indireyim?

| Dosya | Kimin için | Ne yapar |
|---|---|---|
| `NTD-Kurulum.exe` | Günlük kullanım | Kurar, masaüstü ve Başlat menüsü kısayolu oluşturur |
| `NTD-tasinabilir.zip` | Kurulum istemeyenler | Ayıkla ve `NTD.exe` dosyasını çalıştır |

**Gereksinimler:** 64 bit Windows 10 veya 11 ve [WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/). Çoğu güncel bilgisayarda zaten yüklüdür.

## Kurulum

1. `NTD-Kurulum.exe` dosyasını indir ve çift tıkla. Yönetici izni gerekmez.
2. Windows SmartScreen uyarırsa **Ek bilgi → Yine de çalıştır** seçeneğine bas. Uyarının nedeni dosyanın imzalı olmamasıdır.
3. Masaüstündeki **NTD Browser** simgesiyle aç.

Kaldırmak için Windows'un **Yüklü uygulamalar** listesinden NTD Browser'ı seç.

Taşınabilir sürümde `NTD.exe` ile `WebView2Loader.dll` aynı klasörde kalmalıdır.

## Özellikler

### Gezinme
- Sekmeler, gizli sekme, kapatılan sekmeyi geri açma
- Sekmelerde arama ve sekme grubu kaydetme
- Sayfada metin bulma, yazdırma, yakınlaştırma (%80 – %150)
- Google, Bing veya DuckDuckGo ile arama

### Yer imleri, geçmiş ve indirmeler
- Yer imleri ve yer imi çubuğu
- Son 500 kayıtlık geçmiş
- İndirme yöneticisi: yüzde, hız, duraklatma, devam ettirme ve iptal

### Kişiselleştirme
- **17 tema:** Mor, Mavi, Lacivert, Camgöbeği, Turkuaz, Yeşil, Fıstık yeşili, Sarı, Altın, Turuncu, Kırmızı, Bordo, Pembe, Kahverengi, Gri, Siyah, Beyaz
- Koyu ve açık mod
- Resim, GIF veya video (MP4, WebM) arka plan
- Simge rengi, çizgi rengi, saydamlık ve bulanıklık ayarı

### Araçlar
- **Uygulamalar paneli:** WhatsApp, Instagram, Telegram, Discord, X, Spotify, YouTube Music
- Notlar
- 25 dakikalık odak sayacı
- Geliştirici araçları

### Performans
- GPU modu: Kapalı, Güç tasarrufu, Dengeli, Yüksek performans
- Videoda donanım hızlandırmayı açıp kapatma

GPU ayarları NTD yeniden açılınca uygulanır.

## Klavye kısayolları

| Kısayol | İşlev |
|---|---|
| `Ctrl` + `T` | Yeni sekme |
| `Ctrl` + `W` | Sekmeyi kapat |
| `Ctrl` + `Shift` + `T` | Kapatılan sekmeyi aç |
| `Ctrl` + `Shift` + `N` | Gizli sekme |
| `Ctrl` + `L` | Adres çubuğuna git |
| `F5` | Yenile |
| `F11` | Tam ekran |

Kısayollar NTD'nin arayüzü veya ana ekranı seçiliyken çalışır.

## Gizlilik

- **Reklam engelleyici:** Varsayılan olarak açıktır.
- **Şifreli DNS (DoH):** Cloudflare kullanır. İnternet açılmazsa ayarlardan kapat.
- **Geçmişi temizle:** Yalnızca gezinme geçmişini siler.
- **Tüm tarama verilerini sil:** Çerezleri ve önbelleği de siler; sitelerdeki oturumların kapanır.
- **Proton VPN:** NTD'nin kendi VPN'i yoktur. Resmi Proton VPN uygulamasını kurup açar.

Reklam engelleyici ve şifreli DNS ayarları NTD yeniden açılınca uygulanır. Kısayollar, yer imleri, geçmiş ve ayarlar bilgisayarında `%APPDATA%\NTD\data.json` dosyasında tutulur.

## Kaynaktan derleme

Gerekenler: [Rust](https://rustup.rs) (stable, MSVC), Visual Studio Build Tools ("C++ ile masaüstü geliştirme") ve WebView2 Runtime.

```bash
cargo test
cargo run --release
```

Kolay yol: `KUR.bat` dosyasına çift tıkla. Eksik araçları `winget` ile kurar, NTD'yi derler ve masaüstüne kısayol ekler.

## Proje yapısı

```
├── src/
│   ├── main.rs        Pencere, sekmeler ve komutlar
│   ├── browser.rs     Adres çözümleme ve arama motorları
│   ├── downloads.rs   İndirme yöneticisi
│   ├── store.rs       Kalıcı veriler
│   ├── vpn.rs         Proton VPN bağlantısı
│   └── adblock.js     Reklam engelleyici
├── ui/                Arayüz (HTML, CSS, JavaScript)
├── assets/icons/      Simgeler
├── Cargo.toml
└── KUR.bat
```

## Sorun giderme

| Sorun | Çözüm |
|---|---|
| Program hiç açılmıyor | WebView2 Runtime'ı kur |
| "WebView2Loader.dll bulunamadı" | Zip'i tamamen ayıkla |
| Siteler açılmıyor | Ayarlardan şifreli DNS'i kapatıp NTD'yi yeniden aç |
| Görüntüde bozulma var | GPU modunu **Kapalı** yap ve NTD'yi yeniden aç |
