<p align="center">
  <img src="assets/icons/ntd.svg" width="110" alt="NTD logosu">
</p>

# NTD Browser

Rust ile yazılmış, Windows'un WebView2 motorunu kullanan küçük ve hafif bir tarayıcı.

**[İndir: bütün sürümler](../../releases)**

| Dosya | Kimin için | Motor |
|---|---|---|
| `NTD-Kurulum.exe` | Günlük kullanım (kısayol oluşturur) | WebView2 (Chromium) |
| `NTD-tasinabilir.zip` | Kurulum yapmak istemeyenler | WebView2 (Chromium) |

## Özellikler

- Sekmeler, gizli sekme, kapatılan sekmeyi geri açma, sekmelerde arama
- Yer imleri, geçmiş ve indirme yöneticisi (duraklatma, iptal)
- Reklam engelleyici ve şifreli DNS (Cloudflare DoH)
- Proton VPN uygulamasını kurma ve açma
- Temalar, duvar kağıdı ve saydamlık ayarı
- Notlar ve odak sayacı
- Google, Bing veya DuckDuckGo ile arama

## Hangi dosyayı indireyim?

- **Kurmak istiyorsan:** `NTD-Kurulum.exe`
- **Kurmadan kullanacaksan:** `NTD-tasinabilir.zip`. Tamamen ayıkla; `NTD.exe` ile `WebView2Loader.dll` aynı klasörde kalmalı.

Gereksinim: 64 bit Windows 10 veya 11 ve WebView2 Runtime.

## Kaynaktan derleme

Rust (MSVC), Visual Studio Build Tools ve WebView2 Runtime gerekir.

```
cargo run --release
```

Ya da `KUR.bat` dosyasına çift tıkla.
