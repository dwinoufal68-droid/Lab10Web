# Lab10 PHP OOP dan Framework Modular

## Persyaratan
- XAMPP (Apache dan MySQL)
- PHP dengan ekstensi mysqli
- Visual Studio Code dan browser

## Instalasi
1. Extract folder `lab10_php_oop` ke `C:\xampp\htdocs`.
2. Jalankan Apache dan MySQL di XAMPP.
3. Buka `http://localhost/phpmyadmin`.
4. Impor file `database.sql` melalui menu Import.
5. Periksa konfigurasi database pada `config.php`.
6. Buka `http://localhost/lab10_php_oop/artikel/index`.

## Fitur
- Menampilkan, menambah, mengubah, dan menghapus artikel.
- Class Form dan Database.
- Routing whitelist serta template bersama.

## Catatan
Jika URL rewrite tidak berjalan, aktifkan `mod_rewrite` Apache dan izinkan `AllowOverride All`, lalu restart Apache.
