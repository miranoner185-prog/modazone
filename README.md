# Modazone Web Sitesi

Modazone için hazırlanmış tek sayfalık, mobil uyumlu tanıtım sitesi.

## Dosyalar

- `index.html`: Sayfa yapısı ve içerikler
- `styles.css`: Masaüstü/mobil tasarım, animasyonlar ve responsive kurallar
- `script.js`: Mobil menü davranışı
- Mağaza kataloğu: kategori filtreleri ve yerel sepet sayaç etkileşimleri
- `README.md`: Kurulum ve kullanım notları

## Yerel önizleme

Windows'ta siteyi açmanın en basit yolu `index.html` dosyasını tarayıcıda açmaktır.

Yerel sunucu kullanmak için PowerShell'de proje klasörüne gidin:

```powershell
cd C:\Users\asus\Desktop\modazonee
```

Kurulu Python varsa:

```powershell
python -m http.server 8080
```

Ardından tarayıcıdan `http://localhost:8080/` adresini açın.

Python kurulu değilse VS Code eklentilerinden **Live Server** kullanılabilir.

## İçerik düzenleme

- Metinler: `index.html`
- Renkler, boyutlar ve responsive tasarım: `styles.css`
- Menü davranışı: `script.js`
- Ana renkler `styles.css` içindeki `:root` değişkenlerinde tanımlıdır:
  - `--ink`: Ana koyu renk
  - `--paper`: Sayfa zemini
  - `--acid`: Vurgu rengi

## Notlar

- Görseller Unsplash üzerinden harici olarak yüklenir; internet bağlantısı gerektirir.
- Yazı tipleri Google Fonts üzerinden yüklenir; internet bağlantısı gerektirir.
- Statik bir tanıtım sitesi olarak hazırlanmıştır; sepet butonu ön yüz sayacı olarak çalışır ve ödeme/kalıcı sepet sistemi içermez.
- İletişim butonu `hello@modazone.com` adresine e-posta açar.
