# Manajemen Keuangan (PWA)

Aplikasi web yang bisa dipasang di HP/laptop, jalan offline, dan sinkron lewat Supabase. Hosting: GitHub Pages.

## 1. Siapkan Supabase
1. Buat project di https://supabase.com.
2. **SQL Editor → New query**, tempel isi `supabase/schema.sql`, lalu **Run**.
3. **Project Settings → API**: salin **Project URL** dan **anon public key**.
4. **Authentication → Providers → Email**: aktif. Untuk percobaan, matikan "Confirm email" agar daftar langsung masuk. Kalau dibiarkan aktif, pengguna harus klik link di email dulu.
5. **Authentication → URL Configuration**: isi **Site URL** dengan alamat situsmu, misalnya `https://USERNAME.github.io/NAMA-REPO/` (tambahkan juga ke Redirect URLs).

## 2. Push ke GitHub
```bash
cd keuangan-pwa
git init -b main
git add .
git commit -m "Aplikasi Manajemen Keuangan"
git remote add origin https://github.com/USERNAME/NAMA-REPO.git
git push -u origin main
```

## 3. Aktifkan GitHub Pages
- Repo → **Settings → Pages → Source: GitHub Actions**.
- Repo → **Settings → Secrets and variables → Actions → New repository secret**, buat dua secret:
  - `SUPABASE_URL` = Project URL
  - `SUPABASE_ANON_KEY` = anon public key
- Buka tab **Actions**, jalankan ulang workflow "Deploy ke GitHub Pages" (atau push commit baru).

Situs akan tersedia di `https://USERNAME.github.io/NAMA-REPO/`.

## 4. Pasang di perangkat
- Android/Chrome/Edge: menu **Pasang aplikasi** (atau tombol "Pasang Aplikasi" di dalam pengaturan akun).
- iPhone/Safari: **Bagikan → Tambah ke Layar Utama**.

## Catatan
- Kunci anon Supabase memang publik. Keamanan data dijaga oleh Row Level Security di `schema.sql` (tiap pengguna hanya bisa akses datanya sendiri). **Jangan pernah** memakai `service_role` key di aplikasi ini.
- Tanpa secret, aplikasi tetap jalan dalam mode lokal (data hanya di browser).
- Setiap deploy mengganti versi cache di `sw.js`, jadi pembaruan otomatis sampai ke pengguna pada pembukaan berikutnya.
- Untuk uji lokal: `python3 -m http.server 8080` lalu buka `http://localhost:8080` (service worker butuh https atau localhost).
