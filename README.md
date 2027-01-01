# CBUS Multimedia — Website

Website statis (HTML/CSS/JS murni, tanpa build) untuk jualan aplikasi CBUS Multimedia:
SOROT, AudioFlow, JukeFlow, dan BukuKasbon.

## Struktur

```
index.html          Landing page (hero, 4 aplikasi, kenapa kami, blog, kontak)
blog/index.html     Daftar artikel
blog/*.html         3 artikel contoh (ganti/ tambah sesuai kebutuhan)
assets/css/         style.css — seluruh styling + design tokens di :root
assets/js/main.js   Menu mobile, scroll reveal, tahun footer
assets/img/         Ikon & screenshot aplikasi
```

## Preview lokal

```sh
python3 -m http.server 8000
# buka http://localhost:8000
```

## Deploy ke Hostinger

1. **Beli domain** di Hostinger (domain lu: cbusmultimedia.id).
2. Di hPanel, buka **Files → File Manager** (atau pakai FTP: ftp.cbusmultimedia.id).
3. Upload **isi folder ini** (bukan foldernya) ke `public_html/`:
   - `index.html` harus berada di `public_html/index.html`
   - `blog/` dan `assets/` ikut di dalam `public_html/`
4. Domain otomatis aktif; tunggu propagasi DNS (sampai ~24 jam, biasanya menit).
5. SSL gratis (HTTPS) aktif dari Hostinger — tidak perlu apa-apa.

Alternatif: zip isi folder → upload zip → extract di File Manager (lebih cepat).

## Yang perlu diganti sebelum launch

- [x] Email kontak: yoki.tea@cbusmultimedia.id (sudah diset)
- [ ] Link Play Store / download nyata untuk tiap app (saat ini mengarah ke #kontak)
- [ ] Screenshot BukuKasbon & AudioFlow (sekarang pakai ikon) kalau sudah ada
- [ ] Artikel blog — 3 artikel di `blog/` masih contoh, tulis versi finalmu
- [ ] Social media link di footer — URL-nya udah ada, tinggal pasang:
  - Facebook: https://facebook.com/cbusofficial
  - Instagram: https://instagram.com/cbusmultimedia
  - YouTube: https://youtube.com/c/cbusmultimedia
  - LinkedIn: https://linkedin.com/company/cbus-multimedia
