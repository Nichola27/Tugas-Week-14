# Tugas — Laporan PDF Daftar Siswa

**Nama:** Nichola Matthew HutabaraT

**NRP:** 5025251231

**Kelas:** B

## Form dan alur penggunaan

Aplikasi menampilkan daftar siswa kelas IX jurusan Rekayasa Perangkat Lunak yang diambil dari database MySQL. Tombol **Unduh Laporan PDF** membuat laporan A4 landscape dengan nomor urut, NIM, nama lengkap, tanggal lahir, dan nomor HP. Data contoh yang disediakan di `database.sql` dapat diganti dengan data kelas yang sebenarnya.

## Struktur kode

| File | Fungsi |
| --- | --- |
| [database.sql](./database.sql) | Membuat database dan tabel `siswa`, sekaligus mengisi data contoh. |
| [koneksi.php](./koneksi.php) | Membuka koneksi MySQL menggunakan PDO. |
| [index.php](./index.php) | Menampilkan daftar siswa dalam tabel HTML. |
| [laporan.php](./laporan.php) | Mengambil data siswa dan mengunduh laporan PDF. |
| [style.css](./style.css) | Mengatur tampilan responsif halaman daftar siswa. |
| [composer.json](./composer.json) | Mendefinisikan pustaka FPDF yang digunakan. |
| [composer.lock](./composer.lock) | Mengunci versi pustaka agar instalasi dapat diulang. |

## Penjelasan kode

### 1. Membuat database dan tabel

Jalankan `database.sql` di MySQL. Tabel `siswa` memiliki kolom `nim` sebagai primary key, `nama_lengkap`, `tanggal_lahir`, dan `no_hp`. Data contoh memakai nama generik agar bisa diganti dengan data sebenarnya.

### 2. Membuat koneksi database

`koneksi.php` menggunakan PDO dengan charset `utf8mb4` dan mode exception agar kegagalan koneksi/query tidak disamarkan. Sesuaikan host, nama database, username, dan password jika konfigurasi MySQL berbeda.

### 3. Menampilkan daftar siswa

`index.php` mengambil siswa dan mengurutkannya berdasarkan nama. Nilai yang dimasukkan ke HTML di-escape dengan `htmlspecialchars`, sedangkan tanggal ditampilkan dalam format `DD-MM-YYYY`.

### 4. Menghasilkan laporan PDF

`laporan.php` menggunakan FPDF dengan orientasi landscape. Header tabel ditampilkan kembali pada halaman baru, isi laporan mengikuti data pada database, dan footer mencantumkan nomor halaman.

## Cara menjalankan

1. Pastikan PHP, Composer, dan MySQL/MariaDB tersedia.
2. Impor `database.sql` melalui phpMyAdmin atau MySQL.
3. Periksa pengaturan database pada `koneksi.php`.
4. Dari folder proyek, jalankan `composer install`.
5. Jalankan server lokal, misalnya `php -S localhost:8000`.
6. Buka `http://localhost:8000` dan tekan **Unduh Laporan PDF**.

## Usulan final project EAS 2024

### Sistem Informasi Perpustakaan Sekolah

**Deskripsi:** Aplikasi web untuk membantu petugas perpustakaan mengelola katalog buku, anggota, peminjaman, pengembalian, serta laporan transaksi. Siswa dapat mencari buku berdasarkan judul atau kategori, sementara petugas dapat memantau buku yang sedang dipinjam dan keterlambatan pengembalian.

**Fitur utama:**

- Login dengan peran petugas dan siswa.
- CRUD data buku, kategori, dan anggota.
- Pencarian dan filter katalog.
- Pencatatan peminjaman dan pengembalian beserta tanggal jatuh tempo.
- Laporan buku dan transaksi yang dapat dicetak.

**Teknologi yang diusulkan:** PHP, MySQL, HTML, CSS, dan JavaScript.

## Dokumentasi
<img width="1142" height="922" alt="image" src="https://github.com/user-attachments/assets/2586c55b-2584-4e20-94ae-136945ab1f7c" />

<img width="1917" height="995" alt="image" src="https://github.com/user-attachments/assets/917bee8c-fcde-4b29-8632-408984c0fa1d" />

