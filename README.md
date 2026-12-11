# Laravel Unit Converter

Aplikasi web konversi satuan yang dikembangkan menggunakan Laravel. Aplikasi ini memungkinkan pengguna mengonversi nilai dari berbagai kategori pengukuran melalui antarmuka yang sederhana dan mudah digunakan.

## Demo Aplikasi

https://laravel-unit-converter-production-66b3a0e0.up.railway.app

## Repository GitHub

https://github.com/sensor/laravel-unit-converter

## Fitur

- **Konversi Panjang** – Mengonversi satuan mm, cm, m, km, inch, dan foot.
- **Konversi Berat** – Mengonversi nilai antar satuan berat yang didukung aplikasi.
- **Konversi Suhu** – Mengonversi suhu antara Celsius, Fahrenheit, dan Kelvin.
- Validasi input untuk memastikan nilai yang dimasukkan sesuai.
- Antarmuka pengguna yang responsif.
- Struktur aplikasi menggunakan arsitektur Laravel.

## Teknologi yang Digunakan

- PHP
- Laravel
- JavaScript
- Vite
- Tailwind CSS
- HTML

## Persyaratan Sistem

- PHP
- Composer
- Node.js dan npm

## Instalasi

1. Clone repository:

   ```bash
   git clone https://github.com/sensor/laravel-unit-converter.git
   ```

2. Masuk ke direktori project:

   ```bash
   cd laravel-unit-converter
   ```

3. Instal dependensi PHP:

   ```bash
   composer install
   ```

4. Buat file konfigurasi lingkungan:

   ```powershell
   Copy-Item .env.example .env
   ```

5. Buat application key:

   ```bash
   php artisan key:generate
   ```

6. Instal dependensi frontend:

   ```bash
   npm install
   ```

7. Build aset frontend:

   ```bash
   npm run build
   ```

8. Jalankan server lokal:

   ```bash
   php artisan serve
   ```

9. Buka alamat berikut melalui browser:

   ```text
   http://127.0.0.1:8000
   ```

## Pengujian

Untuk menjalankan seluruh pengujian aplikasi, gunakan perintah:

```bash
php artisan test
```

## Struktur Project

Aplikasi ini menggunakan struktur arsitektur Laravel yang terdiri dari:

- **Routes** – Mengatur alamat dan endpoint aplikasi.
- **Controllers** – Menangani permintaan dari pengguna.
- **Services** – Mengelola logika proses konversi satuan.
- **Form Requests** – Menangani validasi data yang dikirimkan.
- **Blade Views** – Menampilkan antarmuka aplikasi.

## Deployment

Aplikasi ini di-deploy menggunakan [Railway](https://railway.com).

## Lisensi

Project ini dikembangkan untuk tujuan pembelajaran dan sebagai portofolio pengembangan aplikasi web.