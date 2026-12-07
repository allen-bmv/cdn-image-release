<p align="center">
  <img src="assets/icon.png" width="96" height="96" alt="CDN Image Desktop">
</p>

# CDN Image Desktop

Aplikasi desktop native untuk mengelola **Cloudflare Images**: upload, cari,
lihat, copy URL CDN, download, dan hapus gambar — tanpa browser, tanpa Node.js,
dan tanpa Chromium.

- Ringan dan cepat (Rust + Iced, GPU rendering)
- Grid virtualized: hanya gambar yang terlihat yang dirender
- Upload drag & drop, banyak file sekaligus, atau dari URL
- Pencarian cepat lewat server, bukan exact match metadata
- Cache thumbnail di disk supaya scroll balik tidak mengunduh ulang
- Auto-update dari repository ini

Riwayat versi: [CHANGELOG.md](CHANGELOG.md)

---

## Download

| Platform                  | File                                                                                                 | Keterangan                              |
| ------------------------- | ---------------------------------------------------------------------------------------------------- | --------------------------------------- |
| Windows 10/11 x64         | `cdn-image-desktop_<versi>_x64_setup.exe`                                                            | Installer Inno Setup, per-user          |
| Windows portable          | `cdn-image-desktop_<versi>_x64.exe`                                                                  | Portable / asset auto-update            |
| Linux x64 (Debian/Ubuntu) | `cdn-image-desktop_<versi>_amd64.deb`                                                                | Install ke `/usr/bin/cloudflare-images` |
| Update manifest           | [`latest.json`](https://github.com/allen-bmv/cdn-image-release/releases/latest/download/latest.json) | Versi, URL asset, ukuran, SHA-256       |

Ambil file dari halaman **[Latest release](https://github.com/allen-bmv/cdn-image-release/releases/latest)**.

> macOS belum tersedia saat ini.

---

## Instalasi

### Windows

1. Download `cdn-image-desktop_<versi>_x64_setup.exe`.
2. Jalankan installer. Instalasi dilakukan per-user, tanpa admin.
3. Installer membuat shortcut Start Menu; desktop shortcut opsional.
4. Kalau muncul peringatan SmartScreen karena aplikasi belum ditandatangani:
   **More info → Run anyway**.
5. Uninstall lewat **Settings → Apps → CDN Image Desktop**.

### Linux (Debian/Ubuntu)

```bash
sudo apt install ./cdn-image-desktop_<versi>_amd64.deb
```

Jalankan:

```bash
cloudflare-images
```

Uninstall:

```bash
sudo apt remove cloudflare-images
```

Linux membutuhkan driver **Vulkan**. Kalau GPU/driver bermasalah, coba fallback
OpenGL:

```bash
WGPU_BACKEND=gl cloudflare-images
```

---

## Setup pertama kali

Aplikasi ini **tidak meminta Account ID, API Token, atau Account Hash**.
Kredensial Cloudflare disimpan di server, bukan di komputer kamu.

Yang kamu butuhkan hanya **license key**:

1. Buka aplikasi.
2. Masukkan license key yang kamu terima.
3. Klik **Verifikasi**.
4. Setelah berhasil, galeri langsung dimuat.

License key tidak disimpan. Yang disimpan hanya token aktivasi lokal.

---

## Upgrade dari v0.1.x

- Client v0.2.0 tidak lagi memakai Account ID, API Token, atau Account Hash.
  Kredensial lama dihapus otomatis dari file config.
- Token lisensi lama mungkin masih ter-scope ke aplikasi Airbnb. Buka
  **Settings → License**, masukkan license key yang sama, lalu **Verifikasi**.
  Ini membuat aktivasi untuk aplikasi Cloudflare Image.
- Tidak perlu memasukkan kredensial Cloudflare lagi.

## Cara pakai

### Galeri

- Gambar dimuat per halaman dan otomatis menambah saat discroll.
- Klik gambar untuk membuka halaman detail (preview besar, metadata, copy URL,
  download, hapus).
- Arahkan kursor ke card untuk memunculkan lingkaran pilihan; klik untuk
  memilih beberapa gambar sekaligus.
- Tombol **Copy** menyalin URL CDN gambar.
- Tombol **Hapus** menghapus gambar dari Cloudflare Images (permanen).

### Pencarian

Pencarian dilakukan di server dan bersifat **substring** pada nama file dan
metadata `filename`.

- Tidak perlu mengetik nama file secara persis
- Tidak case-sensitive
- Gambar dengan nama file yang sama hanya ditampilkan satu kartu; duplikat
  tetap tersimpan di Cloudflare

### Upload

Buka halaman **Upload**:

- Isi **prefix** nama file (opsional)
- Pilih gambar lewat tombol, drag & drop ke jendela, atau upload dari URL
- Preview muncul sebelum diupload
- File diproses berurutan; status per file ditampilkan
- Gambar baru langsung muncul di galeri

Format yang didukung: PNG, JPG, WEBP, GIF, AVIF, BMP, TIFF.

### Cache thumbnail

Thumbnail 320×240 disimpan di disk supaya scroll balik dan buka ulang aplikasi
tidak mengunduh gambar full-resolution lagi.

- Batas cache: 256 MB
- File lama dihapus otomatis
- Hapus manual: **Settings → Preferensi → Cache thumbnail → Hapus cache**

### Settings

- **Backend** — status koneksi, holder license, tes koneksi
- **Preferensi** — tema, jumlah kolom, gambar per halaman, prefix upload,
  folder download, ukuran cache + hapus cache
- **License** — aktivasi ulang / ganti license
- **Tentang aplikasi** — versi, release, cek update

---

## License

Aplikasi ini **wajib diaktivasi** sebelum bisa dipakai.

- Satu license dapat dipakai di beberapa aplikasi, tetapi hanya **satu device
  per aplikasi**
- Contoh: satu license boleh aktif di Airbnb Extractor dan Cloudflare Image
  pada device yang berbeda
- Satu aplikasi tidak bisa dipakai di dua device dengan license yang sama
  tanpa reset
- License key tidak disimpan; yang disimpan hanya token aktivasi lokal
- Kalau perangkat diganti, hubungi admin untuk reset device
- Status **Licensed to …** muncul kalau aktivasi berhasil

---

## Update aplikasi

Buka **Settings → Tentang aplikasi → Cek update**.

- Kalau ada versi baru, tombol berubah menjadi **Update ke vX**
- Aplikasi mengunduh, memverifikasi SHA-256, lalu memasang update
- Windows: file `.exe` diganti otomatis
- Linux: paket `.deb` dipasang lewat `pkexec`/`apt`

Update diambil dari repository ini:

```
https://github.com/allen-bmv/cdn-image-release
```

---

## Verifikasi download

Setiap release menyertakan SHA-256 di `latest.json`.

Linux:

```bash
sha256sum cdn-image-desktop_<versi>_amd64.deb
```

Windows (PowerShell):

```powershell
Get-FileHash .\cdn-image-desktop_<versi>_x64.exe -Algorithm SHA256
```

Bandingkan hasilnya dengan nilai `sha256` pada platform yang sesuai di
`latest.json`.

---

## Troubleshooting

**Thumbnail tidak muncul / kosong**

- Cek koneksi internet
- Coba **Muat ulang**
- Kalau baru saja menghapus cache, thumbnail akan dibuat ulang saat dibuka

**Upload gagal**

- Cek ukuran/format file
- Lihat pesan error di tile file
- Coba upload satu file dulu

**Gambar tidak ketemu saat search**

- Coba kata kunci yang lebih pendek
- Kosongkan search untuk melihat semua gambar
- Gambar tanpa nama file tetap bisa dicari lewat ID

**License gagal**

- Pastikan key benar
- Pastikan license belum dipakai di device lain untuk aplikasi ini
- Hubungi admin untuk reset device

**Aplikasi terasa berat / memory besar**

- Tutup instance lain; aplikasi hanya boleh berjalan satu instance
- Hapus cache thumbnail di **Settings → Preferensi**
- Gambar beresolusi sangat besar memang membutuhkan memory saat pertama kali
  di-decode; setelah itu thumbnail diambil dari cache

**Linux tidak mau terbuka**

- Pastikan driver Vulkan terpasang
- Coba jalankan dengan `WGPU_BACKEND=gl cloudflare-images`

---

## Catatan

- Data gambar tetap berada di Cloudflare.
- Aplikasi ini tidak menyimpan kredensial Cloudflare di komputer kamu.
- Tidak ada telemetry.

Untuk bantuan lisensi atau masalah lain, hubungi admin yang memberikan
aplikasi ini.
