# Proctima — Landing Page

Proctima Hemoroid Rahatlatıcı Mendiller için tek sayfalık, mobil uyumlu tanıtım sitesi.

## İçerik

- `index.html` — Tüm sayfa (statik, derleme gerektirmez)
- `assets/` — Ürün ve logo görselleri
- `netlify.toml` — Netlify yayın yapılandırması

## Yerelde görüntüleme

Herhangi bir statik sunucu yeterli:

```bash
npx serve .
```

Ardından `http://localhost:3000` adresini açın.

## Yayına alma (Netlify)

Netlify'da **Add new site → Import an existing project** ile bu repoyu seçin.
Derleme komutu gerekmez; publish dizini `.` (kök) olarak `netlify.toml` içinde ayarlıdır.

## Teknik notlar

- Tek dosya, harici bağımlılık yok (yalnızca Google Fonts).
- Mobil uyumluluk `index.html` içindeki media query'lerle sağlanır (960px ve 640px kırılımları).
- İletişim formu istemci tarafında teşekkür mesajı gösterir; sunucuya veri göndermez.
