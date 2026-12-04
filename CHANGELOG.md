# Changelog

Semua perubahan penting pada CDN Image Desktop dicatat di file ini.

Format mengikuti [Keep a Changelog](https://keepachangelog.com/) dan
[Semantic Versioning](https://semver.org/).

## [0.1.2] - 2026-12-04

### Added

- Halaman Settings didesain ulang dengan navigasi tab: Akun Cloudflare,
  CDN URL, Preferensi, License, dan Tentang aplikasi.
- Tab Akun: tes koneksi terpisah, reset kredensial, toggle visibilitas token,
  dan preview URL delivery default.
- Tab CDN: preview URL gambar berdasarkan Account Hash / CDN kustom.
- Tab Preferensi: tema, jumlah kolom, page size, prefix upload, dan folder
  download.
- Tab License dan Tentang aplikasi dengan status update serta link release.

### Fixed

- Link repository pada tab Tentang bisa diklik di Iced 0.13 (rich text
  `on_link_click` tidak tersedia; diganti mouse area + `OpenUrl`).

## [0.1.1] - 2026-12-04

### Added

- Hard block license: aplikasi tidak bisa dipakai tanpa license valid, meskipun
  kredensial Cloudflare sudah diisi.
- Layar aktivasi khusus sebelum setup/gallery, dengan validasi token saat
  startup.

### Changed

- Page size maksimum 30 gambar per request (dari 60).
- Thumbnail grid diturunkan ke 320×240 (dari 480×360) untuk menghemat memori.
- Thumbnail hanya diminta untuk baris yang terlihat (plus 1 baris overscan),
  bukan seluruh halaman. Overscan render dikurangi dari 2 menjadi 1 baris.
- Cache thumbnail di-evict saat keluar window; saat scroll balik, thumbnail
  dimuat ulang mengikuti aturan window yang sama.
- Cache preview detail hanya menyimpan gambar yang sedang dibuka; hasil load
  yang sudah tidak relevan langsung dibuang.
- Validasi license berjalan di background: startup tidak lagi menunggu server
  lisensi. Jika token ternyata invalid, aplikasi langsung dikunci kembali.
- Credentials Cloudflare tidak dimuat sebelum ada license (hard block tetap).
- Windows installer memakai Inno Setup (per-user, tanpa admin, shortcut
  Start Menu/desktop, uninstaller). Portable `.exe` tetap tersedia sebagai
  asset auto-update.

### Fixed

- Icon aplikasi Linux tidak terdeteksi: window memakai
  `application_id = "cloudflare-images"` dan desktop entry punya
  `StartupWMClass=cloudflare-images`.
- Installer lokal Linux (`scripts/install-linux.sh`) untuk binary portable.
- Windows release build memakai subsystem GUI (tanpa jendela console).
- Deskripsi package `.deb` dipersingkat.

## [0.1.0] - 2026-12-04

Rilis pertama CDN Image Desktop.

### Added

- Aplikasi desktop native Rust + Iced — tanpa Electron, Chromium, atau WebView.
- Galeri Cloudflare Images dengan pagination dan infinite scroll.
- Grid virtualized: hanya baris yang terlihat (plus overscan) yang dirender.
- Pencarian metadata `filename` (`meta.filename[eq]`) dengan debounce.
- Halaman detail gambar: preview besar, metadata, copy URL, download, hapus.
- Copy URL CDN dan download gambar ke folder pilihan.
- Upload drag & drop, file picker native, banyak file sekaligus, dan upload
  dari URL.
- Preview thumbnail lokal 4:3 dengan sudut rounded sebelum upload.
- Prefix nama file, progress per file, dan retry file gagal.
- Single delete dengan konfirmasi dan bulk delete lewat selection mode.
- Settings:
  - Akun Cloudflare (Account ID, API Token, Account Hash)
  - CDN URL kustom
  - License
  - Application details + cek update
- Aktivasi license device-bound dengan token yang disimpan lokal.
- Auto-update dari GitHub Releases, verifikasi SHA-256, install `.deb`/`.exe`.
- Tema terang/gelap, toast auto-dismiss, dan scrollbar tipis.
- Icon aplikasi untuk window, Windows `.exe`, dan Linux `.deb`/desktop entry.

### Changed

- Semua tombol aksi memakai tinggi 34px; icon-only 34×34.
- Overlay control (checkbox card, hapus file) memakai ukuran 22px.
- Input memakai tinggi yang seragam (±34px).
- URL gambar default selalu:
  `https://imagedelivery.net/<account_hash>/<image_id>/public`.
- Variant gambar di-hardcode ke `public`.
- Search kembali memakai metadata `eq` (bukan pencarian lokal).

### Fixed

- Icon aplikasi Linux tidak terdeteksi: window sekarang memakai
  `application_id = "cloudflare-images"` dan desktop entry punya
  `StartupWMClass=cloudflare-images`.
- Installer lokal Linux (`scripts/install-linux.sh`) untuk binary portable.
- Thumbnail tidak lagi menimpa header saat scroll.
- Scrollbar horizontal strip thumbnail tidak lagi menutupi gambar.
- Posisi icon dan teks tombol di-center.
- Config lama tanpa `account_hash` tetap bisa dibaca dan dilengkapi lewat setup.
- Warning dead-code pada helper updater macOS di build Linux.

### Security

- Tidak ada token Cloudflare yang di-hardcode di binary.
- Config disimpan dengan permission `0600`; token license juga lokal.
- License key tidak disimpan; hanya token hasil aktivasi.

### Known limitations

- Pencarian metadata bersifat exact match; API Cloudflare tidak mendukung
  `like`/`contains`.
- Gambar lama tanpa `meta.filename` tidak ditemukan lewat pencarian metadata.
- License belum memblokir operasi gambar (baru aktivasi/validasi).
- macOS belum tersedia di pipeline release.
