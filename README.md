# Restaurant App

Fondasi aplikasi restoran berbasis **CodeIgniter 4** dan **PHP**. Repositori ini masih berada pada **tahap awal pengembangan**: isinya adalah struktur bawaan CodeIgniter 4 dengan controller `Home` dan halaman welcome standar, dan fitur restoran belum dikembangkan.

> Status: fondasi/scaffold. README ini menjelaskan cara menjalankan fondasinya, bukan fitur restoran yang sudah jadi.

## Teknologi

- CodeIgniter 4
- PHP 8.x
- Composer
- MySQL/MariaDB (disiapkan melalui konfigurasi database CI4)

## Cara Menjalankan

### Prasyarat

- PHP 8.1+ beserta ekstensi standar CodeIgniter 4
- Composer

### Langkah

1. **Install dependency**

   ```bash
   composer install
   ```

2. **Siapkan environment**

   ```bash
   cp env .env
   ```

   Sesuaikan konfigurasi aplikasi dan koneksi database pada `.env` bila diperlukan.

3. **Jalankan server pengembangan**

   ```bash
   php spark serve
   ```

   Buka `http://localhost:8080` — halaman yang tampil adalah halaman welcome bawaan CodeIgniter 4.

## Pengujian

```bash
phpunit
```

## Struktur Singkat

```text
app/
  Config/           Konfigurasi bawaan CodeIgniter 4
  Controllers/      Home (controller bawaan) dan BaseController
  Models/           Masih kosong — model restoran belum dibuat
  Views/            welcome_message.php dan halaman error bawaan
public/             Web root dan front controller (index.php)
system/             Inti framework CodeIgniter 4
tests/              Contoh pengujian bawaan CI4
writable/           Cache, log, dan session
```

## Rencana Pengembangan

Fitur restoran (menu, pesanan, dan sebagainya) belum dimulai. Bagian ini akan diperbarui setelah fitur pertama dikembangkan, agar README selalu mencerminkan isi repositori yang sebenarnya.

## Lisensi

Proyek ini menggunakan lisensi MIT (mengikuti lisensi bawaan CodeIgniter 4 pada repositori ini).
