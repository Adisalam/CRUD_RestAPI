Langkah-langkah Menjalankan Proyek

1. Persiapan Database (MySQL)
Sebelum menjalankan aplikasi, perlu menyiapkan struktur databasenya terlebih dahulu.
    A. Buka XAMPP Control Panel dan aktifkan modul MySQL (dan Apache jika perlu).
    B. Buka phpMyAdmin (localhost/phpmyadmin) melalui browser.
    C. Buat database baru dengan nama nodejs_workshop.
    D. Klik tab SQL dan jalankan perintah yang ada di dalam file database.sql pada proyek.

2. Instalasi Dependencies
Buka terminal (PowerShell atau Bash) langsung di dalam VS Code pada folder proyek, lalu jalankan:
"npm install"

3. Konfigurasi Environment (.env)
Buka file .env dan pastikan pengaturannya sudah sesuai dengan database. Jika menggunakan XAMPP standar, biasanya konfigurasinya seperti ini:
"PORT=3000
DB_HOST=localhost
DB_USER=root
DB_PASS=
DB_NAME=nodejs_workshop"

4. Menjalankan Server
Jalankan perintah berikut di terminal:
"npm run dev"
Jika berhasil, akan melihat pesan di terminal: Server running on port 3000 (atau sesuai pesan yang buat di server.js).

5. Pengujian API (Testing)
menggunakan aplikasi seperti Postman atau Insomnia untuk mencoba API yang sudah berjalan.
Contoh Cara Mengetes:
    Method: GET
    URL: http://localhost:3000/categories
    Hasil: menerima data JSON berupa daftar kategori yang ada di database.