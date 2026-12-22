# Paket Proyek APK — TOKO SAYA v7 (Build dari HP)

Karena Anda hanya memakai HP, cara paling aman dan gratis untuk menghasilkan file `.apk` adalah lewat **GitHub Actions** (build otomatis di cloud, tanpa perlu Android Studio di HP).

## Isi Paket
- `www/index.html` — Aplikasi kasir TOKO SAYA v7 (sudah dilengkapi PWA manifest & service worker)
- `www/manifest.json` & `www/icon.svg` — Identitas dan ikon aplikasi
- `www/sw.js` — Cache offline
- `capacitor.config.json` & `package.json` — Konfigurasi pembungkus Android (Capacitor)
- `.github/workflows/build-apk.yml` — Workflow otomatis untuk membuat `app-debug.apk`

## Langkah Build APK dari HP (via GitHub)
1. Buka **github.com** di browser HP, login/buat akun gratis, lalu buat repository baru (misalnya `toko-saya-apk`).
2. Ekstrak file ZIP ini di HP, lalu **Upload files** semua isi folder ke repository tersebut (pastikan `.github/workflows/build-apk.yml` ikut ter-upload).
3. Masuk ke tab **Actions** di repository Anda.
4. Pilih workflow **Build Android APK**, lalu klik **Run workflow** (jika belum jalan otomatis).
5. Tunggu proses selesai (biasanya beberapa menit), lalu buka hasil run tersebut dan unduh artifact **TOKO-SAYA-debug-apk** (`app-debug.apk`).
6. Pindahkan/buka `app-debug.apk` di HP Android Anda dan izinkan instalasi dari sumber tidak dikenal jika diminta.

## Catatan Data
- Data transaksi, saldo akun, dan daftar harga tetap tersimpan lokal di perangkat.
- Lakukan **Unduh Backup (.json)** secara berkala sebelum update APK atau pindah HP.
