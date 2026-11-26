# Clarista Homestay — Backend API

REST API untuk sistem reservasi dan manajemen operasional **Clarista Homestay**, dibangun menggunakan **Laravel 12** dan **Laravel Sanctum**.

> **Frontend Repository:** [brianbagas/ta_fe_clarista](https://github.com/brianbagas/ta_fe_clarista)

---

## Arsitektur Singkat

Clarista Homestay menggunakan arsitektur **decoupled SPA + REST API**:

```text
Vue 3 + Vuetify SPA (ta_fe_clarista)
        │  HTTPS / JSON + Sanctum Bearer Token
        ▼
Laravel 12 REST API (ta_backend_clarista)
  ├── Public API      : Katalog kamar, cek ketersediaan, promo, ulasan, konten homepage
  ├── Customer API    : Pemesanan online, unggah bukti bayar, pembatalan, ulasan (role: customer)
  ├── Owner/Admin API : Manajemen kamar & unit, verifikasi pembayaran, walk-in booking,
  │                     check-in/out, kalender okupansi, laporan PDF, soft-delete restore (role: owner)
  └── Scheduler       : Pembatalan otomatis booking kedaluwarsa & penonaktifan promo
        │
        ▼
Relational Database (MySQL / SQLite) + Local Public Storage
```

- **Auth & RBAC**: Laravel Sanctum Bearer Token dengan middleware `role:customer` dan `role:owner`, ditambah rate limiting (`throttle:5,1` untuk auth, `throttle:30,1` untuk cek promo).
- **Standardized Response**: Seluruh endpoint menggunakan `ApiResponseTrait` untuk struktur JSON yang konsisten (`success`, `message`, `data`).
- **Pelaporan & Notifikasi**: Ekspor laporan pendapatan/okupansi ke PDF (`barryvdh/laravel-dompdf`) serta notifikasi email transaksional (konfirmasi, pembatalan, pembayaran masuk/ditolak).

---

## Engineering Highlights

- **Pessimistic Locking (`lockForUpdate()`)**: Alur pemesanan online (`PemesananController::store`), pemesanan walk-in (`storeOffline`), pengecekan unit tersedia (`Kamar::getAvailableUnits`), check-in unit (`PenempatanKamarController::checkIn`), serta pemotongan kuota promo dibungkus dalam `DB::transaction()` dengan row-level locking untuk mencegah *double booking* dan *race condition* pada kuota promo.
- **Automated Task Scheduler (`routes/console.php`)**:
  - `booking:handle-expired` (`everyMinute`) — membatalkan pesanan berstatus `menunggu_pembayaran` yang melewati `expired_at`, melepas penempatan unit kamar, dan mengembalikan kuota promo secara atomik.
  - `app:deactivate-expired-promos` (`daily`) — menonaktifkan promo yang masa berlakunya telah berakhir.
- **24 PHPUnit Test Suites (122 Test Cases)**: Mencakup autentikasi & RBAC, ketersediaan kamar, transaksi & *concurrent booking*, pembatalan, verifikasi pembayaran, check-in/check-out, promo, ulasan, soft delete & restore, serta pengujian command scheduler.

---

## Tech Stack

- PHP 8.2+ & Laravel 12
- Laravel Sanctum 4
- DomPDF (`barryvdh/laravel-dompdf`)
- MySQL / SQLite
- PHPUnit 11

---

## Quick Start Lokal

### Prasyarat
- PHP >= 8.2 & Composer
- Database MySQL atau SQLite

### Langkah Instalasi

```bash
# 1. Clone repository
git clone https://github.com/brianbagas/ta_backend_clarista.git
cd ta_backend_clarista

# 2. Install dependensi PHP
composer install

# 3. Salin konfigurasi environment & generate app key
cp .env.example .env
php artisan key:generate
```

4. Sesuaikan konfigurasi database (`DB_*`) dan email (`MAIL_*`) pada file `.env`.

```bash
# 5. Jalankan migrasi & seeder data awal
php artisan migrate --seed

# 6. Buat symbolic link storage publik
php artisan storage:link

# 7. Jalankan server API lokal (default: http://localhost:8000)
php artisan serve
```

### Opsional: Scheduler & Pengujian

```bash
# Jalankan Laravel scheduler secara lokal
php artisan schedule:work

# Jalankan seluruh 24 PHPUnit test suites
php artisan test
```

> **Akun Seeder Default (Development Only)**
> - Owner: `owner@clarista.com` / `password`
> - Customer: `customer@clarista.com` / `password`

---

## Repo Terkait

- **Frontend (Vue 3 + Vuetify 3):** [brianbagas/ta_fe_clarista](https://github.com/brianbagas/ta_fe_clarista)
