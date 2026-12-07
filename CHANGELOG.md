# Changelog

Semua perubahan penting pada CDN Image Desktop dicatat di file ini.

Format mengikuti [Keep a Changelog](https://keepachangelog.com/) dan
[Semantic Versioning](https://semver.org/).

## [0.2.2] - 2026-12-07

### Changed

- Nama file upload sekarang memakai nama asli file. Timestamp otomatis tidak
  lagi ditambahkan; prefix (jika diisi) hanya ditempel di depan:
  `about.webp` → `about.webp`, atau `villa-about.webp` dengan prefix `villa`.

## [0.2.1] - 2026-12-07

### Fixed

- Upload gagal dengan `Bad request: Error parsing form fields` karena client
  mengirim field `metadata` ke one-time upload URL Cloudflare. Upload URL hanya
  menerima field `file`; metadata harus dikirim saat membuat direct upload URL.
- Client sekarang mengirim `filename` ke backend saat meminta upload URL,
  sehingga backend dapat mengisi `meta.filename` Cloudflare.
- Filename tetap diambil dari nama file multipart, jadi nama gambar tidak
  berubah.

## [0.2.0] - 2026-12-04

### Changed

- Client sekarang memakai backend CDN Image untuk daftar, pencarian, hapus,
  dan permintaan upload. Client tidak lagi memanggil Cloudflare Images
  langsung dan tidak menyimpan Account ID, API Token, Account Hash, atau CDN
  URL.
- Aktivasi license mengirim `app: "cloudflare-image"`, sehingga satu license
  bisa dipakai untuk Airbnb Extractor dan Cloudflare Image pada device yang
  berbeda (satu device per aplikasi).
- Upload memakai direct upload URL dari backend. File diunggah langsung ke
  Cloudflare; backend tidak menerima byte gambar.
- Pencarian memakai `q` dari backend (substring filename dan metadata).
- Settings disederhanakan menjadi tab Backend, Preferensi, License, dan
  Tentang aplikasi. Tab Backend menampilkan URL server, holder license, dan
  tes koneksi.
- `variants` tidak lagi disimpan; URL delivery memakai variant `public` yang
  sudah hardcode.
- Decode thumbnail dibatasi satu per satu dan dipisahkan dari limit request
  API. Peak memory untuk 30 gambar 6000×4000 turun dari sekitar 1,8 GB menjadi
  sekitar 300 MB.
- Launcher Linux memakai `MALLOC_ARENA_MAX=2`, dan aplikasi menolak instance
  kedua agar tidak ada dua proses yang masing-masing memakai ratusan MB.
- Thumbnail hasil resize (320×240 PNG) di-cache di disk dengan batas 256 MB
  dan pembersihan LRU saat startup. Scroll balik atau buka ulang aplikasi tidak
  lagi mengunduh dan men-decode gambar full-resolution.
- Settings → Preferensi menampilkan ukuran cache thumbnail dan tombol
  **Hapus cache**.

### Fixed

- Sync backend untuk akun besar: halaman Cloudflare memakai `CDN_SYNC_PAGE_SIZE`
  (default 1000) dan crawl tidak lagi langsung diulang setelah selesai.
- Client menolak upload URL yang bukan http/https dan membatasi ukuran upload
  dari URL maksimal 25 MB.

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
