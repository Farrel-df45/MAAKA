# MAAKA – Manajemen Akademik

MAAKA (Manajemen Akademik) adalah aplikasi berbasis web yang dirancang untuk membantu pengelolaan administrasi dokumen akademik sekolah. Aplikasi ini memudahkan admin, guru, dan siswa dalam mengelola dokumen, melakukan verifikasi, serta memantau proses administrasi akademik secara terstruktur.

## 1. Tech Stack

Teknologi yang digunakan dalam pengembangan MAAKA:

- **Backend:** Laravel
- **Programming Language:** PHP
- **Database:** MySQL
- **Frontend:** HTML, CSS, JavaScript, Blade
- **Development Environment:** Laragon
- **Version Control:** Git & GitHub

## 2. Fitur Utama

- Dashboard Admin, Guru, dan Siswa.
- Manajemen data siswa dan guru.
- Pengelolaan dokumen akademik.
- Pengajuan dan verifikasi dokumen.
- Fitur pengajuan legalisir.
- Pengelolaan pengambilan ijazah.
- Laporan administrasi akademik.
- Sistem autentikasi berdasarkan hak akses pengguna.

## 3. Screenshot Aplikasi

<img width="1917" height="965" alt="Screenshot 2026-11-18 080829" src="https://github.com/user-attachments/assets/e07a0fc0-c564-459e-8c73-768b6e80382d" />
<img width="1917" height="975" alt="Screenshot 2026-11-18 080738" src="https://github.com/user-attachments/assets/cc388d14-2cfb-4573-a7a9-654635f18bc2" />
<img width="1917" height="972" alt="Screenshot 2026-11-18 080206" src="https://github.com/user-attachments/assets/d800a878-3441-4fb2-98b5-d0c66ef05122" />

## 4. Instalasi dan Menjalankan Project

### Persyaratan

- PHP
- Composer
- MySQL
- Node.js dan NPM
- Git

### Langkah Instalasi

**1. Clone repository**

```bash
git clone URL_REPOSITORY
```

**2. Masuk ke direktori project**

```bash
cd MAAKA
```

**3. Install dependency PHP**

```bash
composer install
```

**4. Install dependency frontend**

```bash
npm install
```

**5. Salin file konfigurasi**

```bash
cp .env.example .env
```

**6. Generate application key**

```bash
php artisan key:generate
```

**7. Konfigurasi database**

Sesuaikan konfigurasi database pada file `.env`.

**8. Jalankan migrasi database**

```bash
php artisan migrate
```

**9. Jalankan aplikasi**

```bash
php artisan serve
```

**10. Akses aplikasi**

Buka browser dan kunjungi:

`http://127.0.0.1:8000`

## 5. Live Demo

Aplikasi dapat diakses melalui:

- Website: https://maaka.fallenlab.my.id
- Dashboard Guru/Admin: https://guru-maaka.fallenlab.my.id

## 6. Edusoft Portfolio

Halaman resmi project pada Edusoft Portfolio:

[Masukkan URL Project Edusoft di sini]

## 7. Commit Message

Pengembangan project menggunakan commit message yang jelas dan deskriptif agar perubahan kode mudah ditelusuri.

Contoh:

```bash
feat: tambahkan dashboard admin
feat: tambahkan verifikasi dokumen siswa
fix: perbaiki validasi upload dokumen
fix: perbaiki autentikasi pengguna
docs: perbarui dokumentasi README
refactor: rapikan struktur kode aplikasi
```

---

**MAAKA – Manajemen Akademik**

Dikembangkan sebagai project pengelolaan administrasi akademik sekolah.
