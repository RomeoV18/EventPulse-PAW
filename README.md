# EventPulse

Aplikasi web untuk mengelola acara kampus dan membaca seberapa banyak orang yang benar-benar datang.

Saya membuat EventPulse karena informasi acara di kampus biasanya tercecer di grup percakapan dan media sosial. Peserta sulit menemukan detail acara, sementara panitia harus merekap pendaftar dan kehadiran secara manual, dan di situlah salah catat sering terjadi. Lewat EventPulse, saya mencoba menyatukan semuanya di satu tempat: peserta mencari dan mendaftar acara, panitia mengelola acara dan mencatat kehadiran, lalu hasilnya terbaca di dashboard dan laporan.

Aplikasi ini dibangun dengan Laravel 12, MySQL, dan Bootstrap 5, dengan tampilan Glassmorphism.

## Kenapa Glassmorphism

Saya memilih latar gelap bernuansa aurora dengan panel kaca buram supaya halaman yang penuh angka dan tabel tetap enak dilihat. Elemen yang paling saya perhatikan adalah kode registrasi, yang saya tampilkan sebagai tiket kaca. Kode itu memang barang yang paling sering dicari peserta dan paling sering diminta panitia, jadi wajar kalau dibuat paling menonjol. Bagian lainnya sengaja saya buat tenang.

## Apa yang bisa dilakukan

Untuk peserta:
- Mencari acara berdasarkan kata kunci, kategori, tanggal, dan lokasi.
- Mendaftar ke acara dan langsung mendapat kode registrasi, misalnya `EP-7K3QX9`.
- Memantau status pendaftaran, jadwal, dan riwayat keikutsertaan di dashboard.
- Membatalkan pendaftaran selama acara belum selesai.

Untuk panitia:
- Membuat, mengubah, dan menghapus acara, termasuk mengatur kuota.
- Mengonfirmasi atau menolak pendaftar.
- Mencatat kehadiran, baik dengan mengetik kode registrasi maupun lewat tombol Hadir.
- Melihat statistik pendaftaran dan kehadiran, lalu mengunduhnya sebagai CSV.

Ada tujuh halaman utama, sesuai ketentuan tugas:

| Halaman | Alamat |
|---|---|
| Beranda | `/` |
| Katalog dan detail acara | `/acara`, `/acara/{id}` |
| Registrasi dan login | `/daftar`, `/masuk` |
| Dashboard peserta | `/dashboard` |
| Dashboard panitia | `/panitia` |
| Manajemen acara dan peserta | `/panitia/acara`, `/panitia/acara/{id}/peserta` |
| Laporan dan analisis partisipasi | `/panitia/laporan` |

## Teknologi

PHP dan Laravel 12 untuk logika aplikasi, MySQL untuk data, HTML, CSS, dan Bootstrap 5 untuk tampilan, XAMPP sebagai lingkungan lokal, dan Composer untuk memasang Laravel. Bootstrap, ikon, dan font sudah saya simpan di `public/vendor`, jadi tampilan tetap utuh walau komputer sedang tidak terhubung ke internet. Tidak ada proses build dan tidak perlu Node.js.

## Cara menjalankan

Saya menjalankannya di Windows dengan XAMPP. Yang dibutuhkan: XAMPP dengan PHP 8.2 atau lebih baru (cek dengan `C:\xampp\php\php.exe -v`) dan Composer.

Proyek ini hanya berisi lapisan di atas Laravel, jadi Laravel-nya dipasang dulu, lalu isi folder ini disalin ke dalamnya.

1. Nyalakan MySQL dari XAMPP Control Panel. Buka http://localhost/phpmyadmin, buat database baru bernama `eventpulse` dengan collation `utf8mb4_unicode_ci`.

2. Pasang Laravel 12 di folder proyek Anda:
   ```
   composer create-project laravel/laravel:^12.0 eventpulse
   ```
   Pakai Laravel polos, tanpa starter kit seperti Breeze atau Jetstream, karena starter kit membawa login dan rute sendiri yang akan bentrok dengan kode saya.

3. Salin folder `app`, `database`, `lang`, `public`, `resources`, dan `routes` dari folder ini ke dalam folder `eventpulse`. Pilih Replace saat diminta. Empat file bawaan Laravel memang sengaja saya timpa: `routes/web.php`, `app/Models/User.php`, `app/Providers/AppServiceProvider.php`, dan `database/seeders/DatabaseSeeder.php`.

4. Buka file `.env` di folder `eventpulse`, lalu sesuaikan:
   ```
   APP_NAME=EventPulse
   APP_LOCALE=id
   APP_FALLBACK_LOCALE=en

   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=eventpulse
   DB_USERNAME=root
   DB_PASSWORD=
   ```
   Bawaan XAMPP memakai `root` tanpa kata sandi. Hapus tanda `#` di depan baris `DB_` bila ada, dan pastikan tidak ada baris `DB_` yang muncul dua kali.

5. Buat tabel dan isi data contoh:
   ```
   cd eventpulse
   php artisan migrate --seed
   ```

6. Jalankan server lokal, lalu buka http://127.0.0.1:8000:
   ```
   php artisan serve
   ```

## Akun demo

Data contoh berisi 10 acara: ada yang sudah selesai, satu yang berlangsung hari ini, dan sisanya mendatang. Satu acara hampir penuh dan satu lagi sudah penuh. Acara hari ini sengaja saya sediakan supaya fitur presensi bisa langsung dicoba tanpa menunggu hari H.

Kata sandi semua akun adalah `password`.

| Peran | Email |
|---|---|
| Panitia | `panitia@eventpulse.test` |
| Panitia | `panitia2@eventpulse.test` |
| Peserta | `peserta@eventpulse.test` |

## Beberapa keputusan yang saya ambil

**Pendaftar tidak sama dengan semua yang pernah mendaftar.** Saya hanya menghitung pendaftaran berstatus menunggu atau terkonfirmasi. Yang dibatalkan atau ditolak tidak memakai kuota, sehingga kursinya kembali tersedia.

**Persentase kehadiran dihitung dari acara yang sudah atau sedang berlangsung.** Rumusnya peserta hadir dibagi pendaftar. Acara yang belum terjadi tidak saya ikutkan, karena kehadirannya pasti nol dan itu akan menurunkan angka secara tidak adil.

**Presensi baru dibuka pada hari acara.** Panitia tidak bisa mencatat kehadiran untuk acara minggu depan, dan hanya pendaftar yang sudah dikonfirmasi yang bisa dicatat hadir.

**Kuota dijaga dengan transaksi database.** Kalau dua orang mendaftar di detik yang sama untuk kursi terakhir, hanya satu yang berhasil.

**Panitia hanya melihat acaranya sendiri.** Setiap halaman panitia memeriksa pemilik acara, dan rute dibatasi per peran lewat middleware `EnsureRole`.

## Struktur kode

```
app/Http/Controllers/          Home, Event, Auth, Registration, Dashboard
app/Http/Controllers/Panitia/  EventManage, Attendee, Report
app/Http/Middleware/           EnsureRole
app/Models/                    User, Event, Registration
app/Services/                  ParticipationStats (hitungan statistik)
database/migrations/           role dan telepon di users, events, registrations
database/seeders/              data contoh
resources/views/               layouts, partials, auth, events, peserta, panitia, home
public/css/eventpulse.css      seluruh gaya Glassmorphism
public/vendor/                 Bootstrap, Bootstrap Icons, font
```

Kalau ingin mengubah tampilan, mulailah dari `public/css/eventpulse.css`. Warna dan ukuran dasarnya ada di bagian `:root` paling atas, jadi satu perubahan di sana langsung berpengaruh ke seluruh halaman. Saat mengedit file `.blade.php`, jangan ubah `{{ }}`, `@if`, `@foreach`, `@csrf`, atribut `name` pada form, dan `route(...)`, karena controller bergantung padanya.

## Masalah yang pernah saya temui

**`Access denied for user 'root'` saat `migrate`.** MySQL menolak `root` tanpa kata sandi. Biasanya kata sandi `root` sudah pernah diatur dan tercatat di `C:\xampp\phpMyAdmin\config.inc.php` pada baris `$cfg['Servers'][$i]['password']`. Isi nilai itu ke `DB_PASSWORD` di `.env`, lalu jalankan `php artisan config:clear` dan ulangi `php artisan migrate --seed`. Cara lain, buat user baru lewat phpMyAdmin dengan hak penuh atas database `eventpulse`.

**`could not find driver`.** Buka `C:\xampp\php\php.ini`, pastikan `extension=pdo_mysql` tidak diawali `;`, lalu buka terminal baru.

**Tampilan polos tanpa gaya.** Hampir selalu karena folder `public/css` atau `public/vendor` belum ikut tersalin pada langkah 3.

**Perubahan tidak muncul.** Jalankan `php artisan optimize:clear`, lalu refresh dengan `Ctrl+F5`.

**Ingin mengulang dari data awal.** Jalankan `php artisan migrate:fresh --seed`.

## Yang belum ada

Beberapa hal sengaja belum saya kerjakan: pengiriman email konfirmasi, kode QR untuk presensi, unggah poster acara, dan fitur lupa kata sandi. Semuanya masuk akal untuk dikembangkan berikutnya, dan struktur yang ada sudah cukup siap untuk menampungnya.
