# PA E-Commerce

Platform e-commerce B2B dan B2C untuk PT GMU KARYA TECH. Project menjual produk alat listrik, kabel, panel, dan kebutuhan kelistrikan melalui storefront customer, panel operasional admin, serta panel laporan owner.

## Fitur

### Storefront

- Homepage modular dengan hero banner, kategori, promo, produk terbaru, dan semua produk.
- Katalog produk dengan pencarian nama, deskripsi, dan SKU.
- Filter kategori, brand, rentang harga, dan produk featured.
- Sorting berdasarkan produk terbaru, harga, nama, dan popularitas.
- Detail produk dengan variant, harga B2C/B2B, gambar, dan informasi stok.
- Cart berbasis session.
- Pagination produk.

### Customer dan B2C

- Registrasi, login, reset password, dan autentikasi customer melalui Laravel Fortify.
- Customer dashboard.
- Profil dan delivery address.
- Checkout dengan validasi alamat dan stok.
- Coupon discount.
- Pembayaran Midtrans.
- Riwayat order, detail order, dan invoice PDF.
- Email konfirmasi order.

### B2B

- Satu akun untuk satu perusahaan.
- Registrasi perusahaan dengan approval admin.
- Status customer B2B: pending, approved, atau rejected.
- Harga wholesale untuk customer B2B yang approved.
- Request for Quotation (RFQ).
- Admin dapat meninjau, memberi quotation, menerima, atau menolak RFQ.
- Customer dapat menerima atau menolak quotation.
- RFQ yang diterima dibuat menjadi order.
- Pembayaran Corporate Virtual Account melalui Midtrans.
- RFQ kedaluwarsa otomatis melalui scheduler.

### Operasional

- Filament admin panel di `/admin`.
- Filament owner panel di `/owner`.
- CRUD produk, variant, gambar, kategori, brand, customer, coupon, order, review, dan RFQ.
- Statistik order, revenue, customer, dan RFQ.
- Role dan permission melalui Filament Shield.
- Queue database untuk email dan job asynchronous.

## Tech Stack

| Area | Teknologi |
|---|---|
| Backend | PHP 8.2+, Laravel 12 |
| Frontend | Blade, Livewire 4, Tailwind CSS 4 |
| Build tool | Vite 7 |
| Admin panel | Filament 5 |
| Authentication | Laravel Fortify |
| Authorization | Filament Shield / Spatie Permission |
| Database | MySQL atau SQLite |
| Payment | Midtrans PHP SDK |
| PDF | Dompdf |
| Reporting | Laravel Trend |
| Queue | Database queue |

Versi dependency lengkap tersedia di `composer.json`, `composer.lock`, `package.json`, dan `package-lock.json`.

## Requirement

- PHP `8.2` atau lebih baru
- Composer
- Node.js `18` atau lebih baru
- NPM
- MySQL atau SQLite
- Credential Midtrans Sandbox untuk menguji pembayaran
- SMTP credential jika ingin menguji pengiriman email melalui provider eksternal

## Instalasi

### 1. Clone repository

```bash
git clone <repository-url>
cd Pa-Ecommerce
```

Ganti `<repository-url>` dengan URL repository sebenarnya.

### 2. Install dependency

```bash
composer install
npm install
```

### 3. Buat file environment

Windows Command Prompt:

```bat
copy .env.example .env
php artisan key:generate
```

PowerShell:

```powershell
Copy-Item .env.example .env
php artisan key:generate
```

### 4. Konfigurasi database

`.env.example` memakai SQLite:

```env
DB_CONNECTION=sqlite
```

Buat file database jika belum tersedia:

```bat
type nul > database\database.sqlite
```

Untuk MySQL, gunakan konfigurasi seperti berikut:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=pa_ecommerce
DB_USERNAME=root
DB_PASSWORD=
```

Sesuaikan nilai dengan database lokal.

### 5. Konfigurasi Midtrans

Isi credential sandbox di `.env`:

```env
MIDTRANS_SERVER_KEY=
MIDTRANS_CLIENT_KEY=
MIDTRANS_IS_PRODUCTION=false
MIDTRANS_IS_SANITIZED=true
MIDTRANS_IS_3DS=true
```

Jangan commit credential atau file `.env`.

### 6. Migrasi dan seed data

```bash
php artisan migrate
php artisan db:seed
```

Seeder membuat data development seperti user, role, kategori, brand, produk, customer, coupon, address, dan setting.

### 7. Build asset

```bash
npm run build
```

## Menjalankan Project

### Development mode

```bash
composer run dev
```

Command ini menjalankan secara bersamaan:

- Laravel development server
- Database queue listener
- Laravel Pail log viewer
- Vite development server

Aplikasi tersedia di URL yang ditampilkan oleh `php artisan serve`, biasanya:

```text
http://127.0.0.1:8000
```

### Menjalankan service satu per satu

```bash
php artisan serve
php artisan queue:listen --tries=1 --timeout=0
npm run dev
```

Untuk email dan job queued, queue worker harus tetap berjalan.

## URL Penting

| URL | Fungsi |
|---|---|
| `/` | Homepage |
| `/products` | Katalog produk |
| `/cart` | Cart |
| `/checkout` | Checkout customer |
| `/my-account` | Dashboard customer |
| `/my-account/orders` | Order customer |
| `/my-account/rfqs` | RFQ customer |
| `/admin` | Panel admin |
| `/owner` | Panel owner |
| `/webhook/midtrans` | Webhook payment Midtrans |

## Flow Pembayaran

```text
Cart
  → Checkout
  → Order dibuat
  → Midtrans Snap
  → Pembayaran customer
  → POST /webhook/midtrans
  → Payment status order diperbarui
```

Webhook Midtrans memvalidasi signature sebelum memproses status pembayaran. Browser return page bukan sumber kebenaran akhir; status webhook menjadi acuan server.

## Flow B2B RFQ

```text
Customer B2B approved
  → Submit RFQ dari cart
  → Admin review
  → Admin memberi quotation
  → Customer accept/reject
  → Accept membuat order
  → Corporate VA Midtrans
```

Status RFQ:

```text
draft → submitted → under_review → quoted → accepted / rejected / expired
```

RFQ expiry dijadwalkan harian. Untuk menjalankan manual:

```bash
php artisan rfq:expire
```

## Testing

Jalankan test suite:

```bash
composer run test
```

Atau:

```bash
php artisan test
```

Catatan: saat dokumentasi ini dibuat, worktree memiliki perubahan test lokal:

- `tests/Feature/HomepageTest.php` terhapus
- `tests/Feature/blackboxtest.php` belum terlacak git

Review perubahan tersebut sebelum menjalankan atau commit test suite.

## Struktur Project

```text
app/
├── Console/Commands/       Command seperti rfq:expire
├── Filament/                Resource, page, dan widget admin/owner
├── Http/Controllers/        Checkout, Midtrans webhook, invoice
├── Livewire/                Storefront, cart, checkout, customer area
├── Mail/                    Email RFQ dan order
├── Models/                  Model domain dan relasi
└── Providers/               App, Fortify, Filament panel

config/                     Konfigurasi Laravel dan service
 database/
├── factories/               Model factory
├── migrations/              Skema database
└── seeders/                 Data awal

resources/
├── css/                     CSS frontend
├── js/                      Entry point JavaScript
└── views/                   Blade layout, Livewire, email, PDF

routes/
├── console.php              Scheduler dan console command
└── web.php                  HTTP routes

docs/project-overview/       Dokumentasi arsitektur dan audit project
tests/                       Unit dan feature tests
```

## Dokumentasi Tambahan

Dokumentasi teknis lebih lengkap tersedia di:

- [`docs/project-overview/README.md`](docs/project-overview/README.md)
- [`docs/project-overview/architecture.md`](docs/project-overview/architecture.md)
- [`docs/project-overview/feature-flows.md`](docs/project-overview/feature-flows.md)
- [`docs/project-overview/local-setup.md`](docs/project-overview/local-setup.md)
- [`docs/project-overview/current-state.md`](docs/project-overview/current-state.md)

## Catatan Keamanan

- Jangan commit `.env`, API key, Midtrans key, password, atau credential SMTP.
- Product description saat ini dirender sebagai raw HTML di detail produk. Sanitasi content sebelum deployment production.
- Webhook Midtrans harus tetap memakai signature verification.
- Jangan mengembalikan exception internal ke client production.
- Hindari logging payload pembayaran penuh.

## Status Project

Project berada pada tahap development aktif. Fitur storefront, checkout, B2B RFQ, pembayaran, admin, owner panel, dan homepage sudah tersedia di kode. Beberapa bagian masih perlu hardening sebelum production, terutama sanitasi HTML product description, logging/error response webhook, dokumentasi deployment, dan review perubahan test yang masih dirty di worktree.

## License

`composer.json` mendeklarasikan license `MIT`. File `LICENSE` terpisah belum tersedia di repository saat dokumentasi ini dibuat.
