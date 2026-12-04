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
- Pencarian metadata filename
- Auto-update dari repository ini

Riwayat versi: [CHANGELOG.md](CHANGELOG.md)

---

## Download

| Platform                  | File                                                                                                 | Keterangan                              |
| ------------------------- | ---------------------------------------------------------------------------------------------------- | --------------------------------------- |
| Windows 10/11 x64         | `cdn-image-desktop_<versi>_x64.exe`                                                                  | Portable, tanpa installer               |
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

Saat pertama dibuka, isi tiga data berikut:

### 1. Account ID

Ada di dashboard Cloudflare, di halaman **Images**. Bentuknya 32 karakter
heksadesimal. Salin langsung dari dashboard.

### 2. API Token

Buat token di **Cloudflare Dashboard → My Profile → API Tokens** dengan izin
**Cloudflare Images: Read + Write** untuk account yang dipakai.

### 3. Account Hash

Ini adalah _delivery hash_ Cloudflare Images. Biasanya terlihat di URL gambar:

```
https://imagedelivery.net/<ACCOUNT_HASH>/<IMAGE_ID>/public
```

Salin bagian `<ACCOUNT_HASH>`.

> Ketiga data wajib diisi. Kalau Account Hash kosong, thumbnail tidak bisa
> dibentuk karena URL default memerlukan hash tersebut.

Kredensial disimpan **lokal** di komputer:

- Linux: `~/.config/cloudflare-images/config.json`
- Windows: `%APPDATA%\cloudflare-images\config.json`

File config dibuat dengan permission terbatas dan tidak dikirim ke mana pun
selain API Cloudflare.

---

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

Pencarian memakai metadata `filename` dan bersifat **exact match**:

- Harus sama persis dengan nilai `meta.filename`
- Case-sensitive, termasuk spasi dan tanda baca
- Gambar lama yang metadata-nya kosong **tidak akan ditemukan** lewat
  pencarian metadata

Upload yang dibuat dari aplikasi ini otomatis menulis metadata `filename`,
jadi gambar baru bisa dicari.

### Upload

Buka halaman **Upload**:

- Isi **prefix** nama file (opsional)
- Pilih gambar lewat tombol, drag & drop ke jendela, atau upload dari URL
- Preview muncul sebelum diupload
- File diproses berurutan; status per file ditampilkan
- Setelah selesai, galeri otomatis dimuat ulang

### CDN URL kustom

Secara default aplikasi membentuk:

```
https://imagedelivery.net/<account_hash>/<image_id>/public
```

Kalau kamu memakai domain/CDN gateway sendiri, isi **CDN URL** di Settings:

```
https://<domain-cdn-kamu>/images
```

Maka URL menjadi:

```
https://<domain-cdn-kamu>/images/<image_id>/public
```

Variant yang dipakai selalu `public`.

---

## License

Aplikasi ini **wajib diaktivasi** sebelum bisa dipakai, meskipun kredensial
Cloudflare sudah diisi.

- Saat pertama dibuka, muncul layar aktivasi
- Masukkan license key lalu klik **Verifikasi**
- Tanpa license valid, galeri, upload, download, dan Settings tidak bisa diakses

- Satu license untuk satu device
- License key tidak disimpan; yang disimpan hanya token aktivasi lokal
- Kalau perangkat diganti, hubungi admin untuk reset device
- Status **Licensed to …** muncul kalau aktivasi berhasil

---

## Update aplikasi

Buka **Settings → Application details → Cek update**.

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

- Pastikan **Account Hash** sudah benar, atau isi **CDN URL** kustom
- Cek koneksi ke `imagedelivery.net` / domain CDN
- Pastikan API Token punya izin Images Read

**Upload gagal**

- Pastikan API Token punya izin Images Write
- Cek ukuran/format file (PNG, JPG, WEBP, GIF, AVIF, BMP, TIFF)
- Lihat pesan error di tile file

**Gambar tidak ketemu saat search**

- Search memakai exact match `meta.filename`; ketik seluruh nilai persis
- Gambar tanpa metadata `filename` tidak akan muncul lewat pencarian metadata
- Coba kosongkan search untuk melihat semua gambar

**License gagal**

- Pastikan key benar dan belum dipakai di device lain
- Hubungi admin untuk reset device

**Linux tidak mau terbuka**

- Pastikan driver Vulkan terpasang
- Coba jalankan dengan `WGPU_BACKEND=gl cloudflare-images`

---

## Catatan

- Aplikasi ini memakai Cloudflare Images API. Pemakaian API dan bandwidth
  mengikuti kuota/biaya akun Cloudflare kamu.
- Data gambar tetap berada di Cloudflare; aplikasi hanya mengelola lewat API.
- Tidak ada telemetry.

Untuk bantuan lisensi atau masalah lain, hubungi admin yang memberikan
aplikasi ini.
