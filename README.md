Nama : Fajar Istiqomah
Npm  : 4523210045

# Langkah-Langkah Praktikum (75 Menit)
Langkah 1: Instalasi Proyek Laravel "LaraPress"
1. Buka Terminal: Jalankan terminal Kita. Jika menggunakan Laragon, cara termudah
adalah klik tombol "Terminal" di jendela Laragon. Ini akan membuka terminal di direktori
yang tepat.
2. Navigasi ke Direktori Web: Pastikan Kita berada di dalam document root server lokal
Kita. Untuk Laragon, itu adalah C:\laragon\www. Untuk XAMPP, C:\xampp\htdocs.
3. Jalankan Perintah Instalasi: Ketik perintah berikut dan tekan Enter. Perintah ini akan
menyuruh Composer untuk membuat proyek Laravel baru di dalam folder bernama
LaraPress.
composer create-project laravel/laravel LaraPress
4. Proses ini akan memakan waktu beberapa menit karena Composer perlu mengunduh
semua paket yang dibutuhkan. Pastikan koneksi internet Kita stabil.
Langkah 2: Menjalankan Aplikasi untuk Pertama Kali
1. Masuk ke Folder Proyek: Setelah instalasi selesai, masuk ke direktori proyek yang
baru dibuat.
cd LaraPress
2. Jalankan Server Artisan: Gunakan Artisan untuk menyalakan server development
bawaan Laravel.
php artisan serve
3. Lihat Hasilnya: Terminal akan menampilkan alamat server lokal Kita, biasanya seperti
ini: Server running on [http://127.0.0.1:8000].
4. Buka web browser Kita, lalu kunjungi alamat http://127.0.0.1:8000. Kita akan disambut
dengan halaman selamat datang Laravel. Selamat, aplikasi Laravel pertama Kita
sudah berjalan!

<img width="649" height="248" alt="image" src="https://github.com/user-attachments/assets/120fc479-cd74-4192-9a7d-0cc930a46ca4" />
<img width="672" height="538" alt="image" src="https://github.com/user-attachments/assets/99ffc412-7244-474d-a1dc-bbabc23675e0" />
<img width="672" height="633" alt="image" src="https://github.com/user-attachments/assets/78cba4a6-85b1-428c-884f-24b71997b69c" />

1. Memahami Alur Kerja Pertama (Route -> View)
Sekarang kita akan memodifikasi halaman selamat datang tersebut. Ini akan mengajarkan kita
alur kerja paling dasar di Laravel.
  1. Buka Proyek di Code Editor: Buka seluruh folder LaraPress menggunakan VS Code
  atau editor pilihan Kita.
  2. Pahami Rute (The Map): Buka file routes/web.php. File ini adalah "peta" atau "daftar
  alamat" untuk aplikasi web kita. Kita akan melihat kode ini:
<img width="260" height="65" alt="image" src="https://github.com/user-attachments/assets/a3600931-edcd-4a2e-a8b8-3a1852faa6ba" />

3. Artinya: "Ketika seseorang mengunjungi URL utama (/) menggunakan metode GET,
carilah dan tampilkan file view yang bernama welcome."
4. Modifikasi Tampilan (The View):
○ Sekarang, buka file view tersebut di resources/views/welcome.blade.php.
○ Kita akan melihat banyak kode HTML. Untuk latihan, hapus semua isinya dan
ganti dengan kode sederhana ini:
<img width="540" height="216" alt="image" src="https://github.com/user-attachments/assets/2397d2b7-a728-4346-a4f0-ee459917b00f" />
<img width="410" height="89" alt="image" src="https://github.com/user-attachments/assets/b0338163-506b-43c4-9ccf-3c246bcdd48a" />

5. Simpan & Refresh: Simpan file welcome.blade.php tersebut. Kembali ke browser Kita
dan refresh halaman http://127.0.0.1:8000. Tampilan halaman sekarang seharusnya
sudah berubah sesuai dengan kode HTML yang baru Kita tulis.

2.Membuat Halaman Statis Baru ("Tentang Kami")
Sekarang kita akan menerapkan apa yang baru saja kita pelajari untuk membuat halaman baru
dari nol.
1. Buat Rute Baru:
○ Kembali ke file routes/web.php.
○ Di bawah rute yang sudah ada, tambahkan rute baru untuk halaman "Tentang
Kami".
<img width="561" height="69" alt="image" src="https://github.com/user-attachments/assets/e86ccadd-d564-434c-a3d4-42ebf32615c9" />
<img width="722" height="116" alt="image" src="https://github.com/user-attachments/assets/f7bc41af-6f7d-45fd-bf0a-aee203b76dd8" />

2. Buat File View Baru:
○ Di dalam folder resources/views/, buat sebuah file baru bernama
about.blade.php.
○ Isi file tersebut dengan konten HTML sederhana:
<img width="632" height="218" alt="image" src="https://github.com/user-attachments/assets/7f2fb501-f164-4ec5-b3fd-a8e0f12c9abc" />

: Tugas Mandiri (10 Menit)
Untuk memastikan Kita memahami konsepnya, kerjakan tugas kecil berikut:
1. Buat satu halaman statis baru bernama "Kontak".
2. Halaman ini harus bisa diakses melalui URL /kontak.
3. Isi halaman tersebut dengan informasi kontak fiktif (misal: email dan nomor telepon).
4. Jangan lupa tambahkan link navigasi ke dan dari halaman "Kontak" di halaman lainnya.

Tambahkan Route di routes/web.php
Buka file:
<img width="266" height="92" alt="image" src="https://github.com/user-attachments/assets/cac0ec0a-fe1a-4121-bd10-f56eac76896f" />

Buat File View untuk Tiap Halaman
resources/views/kontak.blade.php
<img width="544" height="400" alt="image" src="https://github.com/user-attachments/assets/6e6ea297-ebce-45a1-8acb-301b0db80ec2" />
hasil run :
<img width="1366" height="685" alt="image" src="https://github.com/user-attachments/assets/ad3afdce-33be-4d84-bf66-5f3c4856d918" />


