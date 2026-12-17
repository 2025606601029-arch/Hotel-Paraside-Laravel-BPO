# Hotel Paradise – Laravel 11 PBO

Aplikasi reservasi dan manajemen hotel berbasis **Laravel 11**, **PHP 8.2+**, **MySQL**, dan **Bootstrap 5**, dirancang untuk memenuhi standar **Tugas Besar Praktikum Pemrograman Berorientasi Objek (PBO) × Laravel**.

## Daftar Fitur Utama
- **Halaman Utama & Pencarian Kamar**: Hero interaktif, pencarian berdasarkan nama/fasilitas, filter tipe kamar, kapasitas tamu, batas harga, dan pengurutan.
- **Detail Kamar & Estimator Tarif Live**: Spesifikasi lengkap kamar, ulasan tamu, pemilihan layanan tambahan (*add-ons*), kode promo (`PARADISE10`, `WEEKEND15`, `MAHASISWA20`), serta kalkulasi harga otomatis secara *real-time*.
- **Pemesanan & Bukti Booking**: Validasi aturan bisnis PBO, penyimpanan transaksi ke MySQL, kode booking unik, dan halaman bukti pemesanan siap cetak (*printable receipt*).
- **Cek Status Booking**: Pencarian bukti reservasi berdasarkan kode booking.
- **Autentikasi & Hak Akses (Role)**: Login, Registrasi, dan Logout untuk role **Admin** dan **User (Tamu)** dengan Dashboard Tamu (riwayat pesanan, pembatalan, poin loyalitas).
- **Dashboard Admin & 4+ Entitas CRUD**:
  1. Manajemen **Pemesanan** (filter, ubah status, hapus).
  2. CRUD **Kamar**.
  3. CRUD **Tipe Kamar**.
  4. CRUD **Layanan Tambahan**.
  5. Manajemen **Pengguna / Role**.
- **Laporan Rekapitulasi**: Laporan pendapatan dan performa per kamar dengan filter rentang tanggal serta fitur cetak laporan.

## Pemetaan Implementasi 14 Materi PBO
1. **Class & Object (1–2)**: `KalkulatorTarifAbstract`, `TarifReguler`, `TarifAkhirPekan`, `TarifMenginapPanjang`, `RingkasanBiaya`, `KodeBookingGenerator`, `PerhitunganPemesanan`, `PemesananService`, `LaporanHotelService`.
2. **Property & Method (3)**: Properti domain tarif & method kalkulasi pada seluruh class di `app/Domain/` dan `app/Services/`.
3. **Constructor & Destructor (4)**: `__construct()` pada `KalkulatorTarifAbstract`, `RingkasanBiaya`, `PemesananService`; `__destruct()` pada `app/Domain/RingkasanBiaya.php`.
4. **Encapsulation (5)**: Properti `private` & `protected` beserta getter/setter pada `app/Domain/RingkasanBiaya.php` dan `app/Domain/KalkulatorTarifAbstract.php`.
5. **Inheritance (6)**: `KalkulatorTarifAbstract` diturunkan ke `TarifReguler`, `TarifAkhirPekan`, dan `TarifMenginapPanjang` (`extends`).
6. **Polymorphism (7)**: Method `hitungBiayaMalam()`, `getNamaStrategi()`, dan `getKeterangan()` di-*override* pada masing-masing child class dan dipanggil polimorfik di `app/Services/PerhitunganPemesanan.php`.
7. **Abstraction (8)**: `abstract class KalkulatorTarifAbstract` (`app/Domain/KalkulatorTarifAbstract.php`).
8. **Interface (9)**: `TarifStrategiInterface` (`app/Interfaces/TarifStrategiInterface.php`) dan `DapatDicetakInterface` (`app/Interfaces/DapatDicetakInterface.php`).
9. **Static, Final, & Trait (10)**: `final class KodeBookingGenerator` dengan `static function generate()` (`app/Domain/KodeBookingGenerator.php`) serta `trait FormatRupiahTrait` (`app/Traits/FormatRupiahTrait.php`).
10. **Exception Handling (11)**: `BookingException`, `KamarTidakTersediaException`, `TanggalTidakValidException`, `KapasitasTerlampauiException` di `app/Exceptions/` yang dilempar di Service dan ditangkap `try-catch` di `app/Http/Controllers/HotelController.php`.
11. **Relasi Objek & Database (12)**: Relasi Eloquent `TipeKamar` ↔ `Kamar` ↔ `Pemesanan` ↔ `LayananTambahan` (*many-to-many*), `User` ↔ `Pemesanan`, dan `Kamar` ↔ `Ulasan`.
12. **MVC & Service Layer (13)**: Pemisahan bersih antara `routes/web.php`, `app/Http/Controllers/`, `app/Services/`, `app/Domain/`, `app/Models/`, dan `resources/views/`.
13. **Testing & Publikasi (14)**: Pengujian Unit & Feature di `tests/Unit/PerhitunganPemesananTest.php` dan `tests/Feature/HotelBookingTest.php`.

## Panduan Instalasi Lokal (Windows + XAMPP)
1. Buka folder `Hotel-Paradise-Laravel-PBO` di terminal / VS Code.
2. Pastikan service **MySQL** di XAMPP Control Panel aktif dan buat database bernama `hotel_paradise`.
3. Salin `.env.example` menjadi `.env` dan pastikan konfigurasi DB:
   ```env
   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=hotel_paradise
   DB_USERNAME=root
   DB_PASSWORD=
   ```
4. Jalankan perintah berikut:
   ```powershell
   composer install
   php artisan key:generate
   php artisan config:clear
   php artisan migrate --seed
   php artisan serve
   ```
5. Buka `http://127.0.0.1:8000` di browser.

## Akun Demo
- **Admin**: `admin@hotelparadise.test` | Password: `password`
- **Tamu (User)**: `tamu@hotelparadise.test` | Password: `password`
