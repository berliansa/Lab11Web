# Laporan Praktikum 11: Autentikasi dan Manajemen Sesi PHP
Repositori ini dibuat untuk memenuhi tugas mata kuliah Pemrograman Web - Praktikum 11 yang berfokus pada integrasi fitur autentikasi (registrasi, login, logout), manajemen sesi (session), penyimpanan password hash, serta pembatasan hak akses (role) ke dalam kerangka aplikasi modular PHP OOP (Lab10Web).

## Identitas Mahasiswa
* Nama: Berliansa
* NIM: 312510324
* Mata Kuliah: Pemrograman Web

---

## Perangkat dan Cara Menjalankan Server Lokal

*Perangkat dan software:*
- Laptop/PC dengan Windows 11.
- Visual Studio Code.
- Web Browser.
- PHP dan MySQL/MariaDB melalui XAMPP.
- phpMyAdmin.

*Cara Menjalankan:*
1. Buka XAMPP Control Panel.
2. Jalankan Apache dan MySQL.
3. Pastikan folder project berada di C:\xampp\htdocs\lab10_php_oop.
4. Buka http://localhost/phpmyadmin/.
5. Pastikan database latihan_oop memiliki tabel users, data_barang, artikel, dan kategori.
6. Pastikan konfigurasi koneksi database pada config.php menggunakan database latihan_oop.
7. Buka aplikasi melalui http://localhost/lab10_php_oop/.

---

# Daftar Route Aplikasi

| Route | Fungsi |
|---|---|
| /auth/register | Registrasi pengguna |
| /auth/login | Login pengguna |
| /auth/logout | Logout pengguna |
| /dashboard/index | Dashboard pengguna |
| /profile/index | Halaman profil pengguna |
| /user/list | Menampilkan data pengguna |

Route CRUD lainnya tetap mengikuti route yang sudah tersedia pada Praktikum 10. Seluruh route perubahan data dilindungi agar hanya dapat diakses setelah login.

---

## Langkah-Langkah Praktikum dan Penjelasan

### Tahap 1: Penyesuaian Skema Database dan Perluasan Class Database
Pada tahap ini dilakukan pembaruan struktur tabel users serta penambahan metode pencarian dan registrasi pengguna pada class Database.

#### 1. Pembaruan Struktur Tabel users
Menambahkan kolom password_hash (VARCHAR(255) NOT NULL) dan role (VARCHAR(20) NOT NULL DEFAULT 'user') ke dalam tabel users (yang sebelumnya memiliki id, nama, dan email unik) menggunakan perintah ALTER TABLE melalui phpMyAdmin pada database latihan_oop.

#### 2. Perluasan Class Database (class/Database.php)
Menambahkan dua metode baru dengan prepared statement MySQLi pada file class/Database.php tanpa mengubah metode CRUD dari praktikum sebelumnya:
* findUserByEmail($email): Mengambil data pengguna (id, nama, email, password_hash, role) berdasarkan kecocokan alamat email.
* registerUser($nama, $email, $passwordHash): Menyimpan data pengguna baru ke tabel users dengan default role 'user'.

---

### Tahap 2: Implementasi Class Auth dan Pembaruan Front Controller
Tahap ini berfokus pada pembuatan kontrol terpusat untuk status sesi dan hak akses, serta pendaftaran rute baru ke dalam sistem routing.

#### 3. Pembuatan Class Auth (class/Auth.php)
Membuat file class/Auth.php yang menyediakan fungsi statis untuk pengelolaan autentikasi dan otorisasi:
* check() dan user(): Memeriksa keberadaan sesi $_SESSION["user"] serta mengambil data pengguna yang sedang aktif.
* requireLogin(): Mengarahkan pengguna yang belum masuk ke halaman /lab10_php_oop/auth/login.
* requireRole($role): Memastikan pengguna telah masuk dan memiliki role yang sesuai; jika tidak sesuai, server mengembalikan status HTTP 403.

#### 4. Pembaruan Front Controller (index.php) dan Navigasi (template/sidebar.php)
* Memulai sesi dengan session_start() pada baris paling awal index.php sebelum output HTML dihasilkan, memuat class/Auth.php, serta mendaftarkan rute modul baru (auth/register, auth/login, auth/logout, dan dashboard/index) ke dalam whitelist $routes.
* Menambahkan rute terproteksi ke dalam daftar $protectedRoutes agar diperiksa melalui Auth::requireLogin().
* Memperbarui template/sidebar.php menggunakan kondisi Auth::check() untuk memisahkan tampilan menu bagi pengguna yang sudah masuk (Dashboard, Daftar Artikel, Tambah Artikel, Logout) dan pengunjung yang belum masuk (Login, Registrasi).

---

### Tahap 3: Pembuatan Modul Autentikasi dan Dashboard
Mengembangkan modul registrasi, login, logout, dan halaman dashboard yang terproteksi sesi.

#### 5. Modul Registrasi (module/auth/register.php)
Membuat formulir pendaftaran yang menerima input nama, email, password (minimal 8 karakter), dan konfirmasi password. Sistem melakukan validasi di sisi server, memeriksa duplikasi email, mengamankan password menggunakan password_hash($password, PASSWORD_DEFAULT), dan menyimpannya ke database.

* Tampilan Halaman dan Konfirmasi Registrasi Berhasil:
  ![Registrasi Berhasil](screenshots/22_Registrasi_Berhasil.png)

* Hasil Penyimpanan Hash Password pada Tabel users di phpMyAdmin:
  ![Password Hash Database](screenshots/23_Password_Hash_Database.png)

#### 6. Modul Login (module/auth/login.php) dan Dashboard (module/dashboard/index.php)
* Membuat halaman login yang memverifikasi kredensial menggunakan password_verify(), memanggil session_regenerate_id(true) setelah verifikasi berhasil untuk mencegah session fixation, serta menyimpan data non-sensitif pengguna (id, nama, email, role) ke dalam $_SESSION["user"].
* Membuat halaman module/dashboard/index.php yang menampilkan informasi profil pengguna aktif dari sesi menggunakan htmlspecialchars().

* Tampilan Halaman Login:
  ![Halaman Login](screenshots/24_Halaman_Login.png)

* Tampilan Halaman Dashboard Setelah Berhasil Login:
  ![Dashboard Setelah Login](screenshots/25_Dashboard_Setelah_Login.png)

#### 7. Modul Logout (module/auth/logout.php)
Membuat skrip logout untuk mengosongkan array $_SESSION, menghapus cookie sesi pada browser, menghancurkan sesi di server dengan session_destroy(), dan mengarahkan pengguna kembali ke halaman login.

![Logout Kembali Ke Login](screenshots/26_Logout_Kembali_Ke_Login.png)

---

### Tahap 4: Pengujian Skenario Keamanan dan Pembatasan Hak Akses
Melakukan pengujian akses langsung ke rute terproteksi dan rute khusus administrator.

#### 8. Pengujian Akses Dashboard Tanpa Login
Mencoba mengakses URL http://localhost/lab10_php_oop/dashboard/index dalam kondisi belum login atau setelah logout, dan sistem secara otomatis mengalihkan permintaan ke halaman login.

![Akses Dashboard Tanpa Login](screenshots/27_Akses_Dashboard_Tanpa_Login.png)

#### 9. Pengujian Pembatasan Role (403 Forbidden)
Menguji akses menggunakan akun berstatus role = 'user' ke rute pengelolaan khusus administrator yang dilindungi oleh Auth::requireRole('admin'), sehingga server menolak akses dengan kode respons 403.

![Pengujian Role 403](screenshots/28_Pengujian_Role_403.png)

#### Tampilan Halaman Profil Pengguna
Halaman profil menampilkan informasi pengguna yang sedang login, meliputi nama, email, dan role yang diambil dari session.

![Halaman Profil Pengguna](screenshots/29_Halaman_Profil_Pengguna.png)

#### Struktur Direktori Setelah Integrasi Praktikum 11

Struktur direktori memperlihatkan integrasi fitur autentikasi dan manajemen sesi ke dalam project Praktikum 10, termasuk class Auth, modul autentikasi, dashboard, dan profil pengguna.

![Struktur Direktori Praktikum 11](screenshots/30_Struktur_Direktori_Praktikum_11.png)

---

## Kendala dan Solusi 

#### 1. Koneksi Database dan Proses Registrasi Mengalami Kendala
* *Kendala:* Pada awal pengujian registrasi, aplikasi mengalami error karena konfigurasi database belum mengarah ke database yang memiliki tabel users.
* *Solusi:* Memeriksa file config.php dan menyesuaikan nama database menjadi latihan_oop. Setelah diperbaiki, proses registrasi berhasil dan data pengguna tersimpan dengan password dalam bentuk hash.

#### 2. Halaman CRUD Mengalami Fatal Error
* *Kendala:* Saat membuka halaman daftar pengguna/data, muncul error fetch_all() on bool karena tabel data_barang tidak ditemukan pada database yang sedang digunakan aplikasi.
* *Solusi:* Memeriksa tabel pada phpMyAdmin, kemudian menyalin tabel artikel, data_barang, dan kategori dari database latihan1 ke latihan_oop. Setelah itu, halaman CRUD kembali berjalan dan pengujian tambah, ubah, serta hapus berhasil dilakukan.

---

## Jawaban Pertanyaan Pemahaman

1. *Apa perbedaan autentikasi dan otorisasi?*
   Autentikasi adalah proses memastikan identitas pengguna melalui email dan password. Otorisasi adalah proses menentukan hak akses pengguna terhadap fitur atau halaman tertentu.

2. *Mengapa password tidak boleh disimpan sebagai teks biasa?*
   Karena password dapat diketahui secara langsung jika database diakses oleh pihak yang tidak berwenang. Oleh karena itu, password harus disimpan dalam bentuk hash agar lebih aman.

3. *Apa perbedaan password_hash() dan password_verify()?*
   password_hash() digunakan untuk mengubah password menjadi hash sebelum disimpan ke database. Sedangkan password_verify() digunakan untuk memeriksa apakah password yang dimasukkan sesuai dengan hash yang tersimpan.

4. *Apa fungsi session_start() dan mengapa dipanggil sebelum output?*
   session_start() digunakan untuk memulai atau melanjutkan session PHP. Fungsi ini harus dipanggil sebelum output HTML agar PHP dapat mengatur session dan header dengan benar.

5. *Mengapa session_regenerate_id(true) dipanggil setelah login?*
   Untuk mengganti session ID setelah pengguna berhasil login sehingga membantu mencegah penyalahgunaan session ID lama.

6. *Data apa yang layak disimpan ke session?*
   Data pengguna yang diperlukan selama login, seperti ID, nama, email, dan role. Password asli maupun password hash tidak boleh disimpan ke session.

7. *Mengapa route dashboard harus diperiksa di sisi server?*
   Agar pengguna yang belum login tidak dapat membuka dashboard secara langsung melalui URL. Pemeriksaan server memastikan hanya pengguna yang sudah login yang dapat mengaksesnya.

8. *Apa perbedaan menyembunyikan menu dan membatasi akses route?*
   Menyembunyikan menu hanya mengatur tampilan navigasi. Membatasi akses route melakukan pemeriksaan di server sehingga pengguna yang tidak memiliki izin tetap tidak dapat membuka halaman melalui URL langsung.

9. *Mengapa role tidak boleh dipilih bebas saat registrasi publik?*
   Agar pengguna umum tidak dapat memberikan hak akses admin kepada dirinya sendiri. Role harus ditentukan oleh sistem atau pihak yang berwenang.

10. *Jelaskan alur login hingga dashboard ditampilkan.*
    Pengguna memasukkan email dan password, kemudian sistem mencari akun berdasarkan email di database. Setelah itu, password diperiksa menggunakan password_verify(). Jika sesuai, session dibuat dan ID session diperbarui. Pengguna kemudian diarahkan ke dashboard.

---

## Struktur Direktori Proyek
* *lab10_php_oop/*
  * *screenshots/*
    * 22_Registrasi_Berhasil.png
    * 23_Password_Hash_Database.png
    * 24_Halaman_Login.png
    * 25_Dashboard_Setelah_Login.png
    * 26_Logout_Kembali_Ke_Login.png
    * 27_Akses_Dashboard_Tanpa_Login.png
    * 28_Pengujian_Role_403.png
    * 29_Halaman_Profil_Pengguna.png
    * 30_Struktur_Direktori_Praktikum_11.png
  * *class/*
    * Auth.php
    * Database.php
    * Form.php
  * *module/*
    * *auth/*
      * login.php
      * logout.php
      * register.php
    * *dashboard/*
      * index.php
    * *profile/*
      * index.php
    * *artikel/*
    * *kategori/*
    * *user/*
  * *template/*
    * footer.php
    * header.php
    * sidebar.php
  * .htaccess
  * config.php
  * index.php
  * README_Lab11.md
---

## Kesimpulan Praktikum
Melalui Praktikum 11 ini, fitur autentikasi dan manajemen sesi berhasil diintegrasikan ke dalam arsitektur modular PHP OOP dari praktikum sebelumnya. Penggunaan password_hash() dan password_verify() menjamin keamanan kredensial di database, sementara kombinasi session_start(), session_regenerate_id(true), dan class Auth memastikan setiap rute terproteksi serta pembatasan hak akses (role) divalidasi secara ketat di sisi server.
