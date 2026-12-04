# Catat Duit (APK)

Aplikasi pencatat pengeluaran. Ketik `nasi padang, 10k`, langsung tercatat lengkap dengan jam dan tanggal.
Proyek ini membungkus halaman web di folder `www/` menjadi aplikasi Android memakai Capacitor.
File .apk dibuat otomatis oleh GitHub, jadi kamu tidak perlu memasang Android Studio.

## Cara membuat APK lewat GitHub

### 1. Siapkan akun dan repo
1. Daftar atau masuk di https://github.com.
2. Klik tombol **+** di kanan atas, lalu **New repository**.
3. Isi nama, misalnya `catat-duit`. Pilih Public atau Private (dua-duanya bisa). Klik **Create repository**.

### 2. Unggah file proyek
Ekstrak zip ini dulu di komputer, lalu pilih salah satu cara.

**Cara A: lewat browser (komputer)**
1. Di halaman repo kosong, klik **uploading an existing file**.
2. Seret seluruh isi folder hasil ekstrak (`www`, `.github`, `package.json`, `capacitor.config.json`, `.gitignore`, `README.md`) ke halaman itu.
3. Klik **Commit changes**.
4. Pastikan folder `.github/workflows/build-apk.yml` ikut terunggah. Kalau tidak ada, buat manual: **Add file > Create new file**, ketik nama `.github/workflows/build-apk.yml`, tempel isi file itu, lalu commit.

**Cara B: lewat terminal (git)**
```bash
cd catat-duit-apk
git init
git add .
git commit -m "Pertama"
git branch -M main
git remote add origin https://github.com/USERNAME/catat-duit.git
git push -u origin main
```
Ganti `USERNAME` dengan nama akun GitHub kamu.

### 3. Jalankan build
1. Buka tab **Actions** di repo. Kalau muncul tombol untuk mengaktifkan workflow, klik saja.
2. Build berjalan otomatis setelah file diunggah. Kalau belum jalan, pilih **Build APK** di sisi kiri, lalu **Run workflow**.
3. Tunggu sekitar 3 sampai 6 menit sampai ada tanda centang hijau.

### 4. Unduh APK
1. Klik run yang berhasil (yang bercentang hijau).
2. Scroll ke bagian **Artifacts** di bawah, lalu klik **catat-duit-apk**. Isinya zip berisi `app-debug.apk`.
3. Ekstrak zip itu, kirim `app-debug.apk` ke HP (kabel, Drive, atau WhatsApp ke diri sendiri).

### 5. Pasang di HP
1. Buka file `app-debug.apk` di HP.
2. Kalau diminta, izinkan **Pasang aplikasi dari sumber tidak dikenal** untuk aplikasi yang kamu pakai membuka file.
3. Ketuk **Install**. Kalau muncul peringatan Play Protect, pilih **Install anyway**. Ini wajar karena APK dibuat sendiri dan bukan dari Play Store.

## Mengubah aplikasi
Edit `www/index.html` di GitHub (ikon pensil), lalu **Commit changes**. Build berjalan lagi otomatis, dan APK baru muncul di Artifacts. Pasang di atas yang lama, data tetap aman.

## Ganti nama atau ID aplikasi
Ubah `appName` dan `appId` di `capacitor.config.json`. Kalau ID diubah, aplikasi dianggap baru dan data lama tidak ikut.

## Build lokal (opsional)
Butuh Node.js 20+, Java 21, dan Android Studio.
```bash
npm install
npx cap add android
npx cap sync android
npx cap open android
```

## Masalah umum
- **Workflow tidak jalan:** cek tab Actions sudah aktif, dan file ada di `.github/workflows/`.
- **Build gagal:** buka run yang merah, klik langkah yang gagal, lalu kirim pesan error-nya ke Claude.
- **Data hilang:** data tersimpan di dalam aplikasi. Kalau aplikasi di-uninstall atau datanya dihapus, catatan ikut hilang. Pakai tombol **Salin CSV** untuk cadangan.
- **APK ini versi debug:** cukup untuk pemakaian pribadi. Untuk Play Store perlu versi release yang ditandatangani.
