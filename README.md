# Van2pad 7.3

Gunakan HP Android sebagai gamepad, mouse, atau touchpad untuk Windows. Pilih APK dan ZIP Windows di halaman rilis. Arsip repositori hanya berisi dokumentasi dan lisensi.

**[Rilis terbaru](https://github.com/Van2you/Van2pad-Releases/releases/latest)**

### Memperbarui dari 7.2

Akhiri sesi dahulu. Pilih **Cek pembaruan** di layar awal Android dan panel Windows. Di HP ketuk **Pasang** lalu konfirmasi. Di PC pilih **Pasang & buka ulang**. Perbarui kedua perangkat agar semua fitur tersedia.

### Unduhan manual

- [Van2pad-7.3.apk](https://github.com/Van2you/Van2pad-Releases/releases/download/v7.3/Van2pad-7.3.apk) untuk Android 8 ke atas
- [Van2pad-7.3-Windows-x64.zip](https://github.com/Van2you/Van2pad-Releases/releases/download/v7.3/Van2pad-7.3-Windows-x64.zip) untuk Windows 10/11 x64

Pasang APK di atas 7.1 atau 7.2 agar setelan tetap tersimpan. Tutup penerima lama, ekstrak seluruh ZIP ke folder baru dan jalankan `Van2pad.exe`.

### Mouse

- **Touchpad** mendukung gerakan satu jari, ketuk untuk klik kiri, ketuk dua jari untuk klik kanan, gulir dua jari, serta ketuk dua kali lalu geser untuk menyeret.
- Geser **roda tengah** untuk menggulir. Ketuk untuk klik tengah atau tahan 0,3 detik untuk menahan tombol. Atur kecepatan gulir di **SET**.
- **Meja** memperpanjang gerakan saat kecepatan stabil. Jarak masih berupa perkiraan dari akselerometer. Gunakan Touchpad untuk pekerjaan presisi.
- **Gyro** menyesuaikan gerakan horizontal dengan sudut pegangan saat akselerometer tersedia. HP yang hanya punya akselerometer mendapat mode **Miring**. Kalibrasikan hampir mendatar, lalu miringkan ke arah tujuan.
- Pengaturan mouse tersimpan terpisah per mode.

### Mulai bermain

1. Untuk kabel, hubungkan kabel data dan aktifkan **Tethering USB** di Android. Tunggu adaptor muncul di Windows lalu pilih **Buat QR baru**. Tethering bisa memakai kuota seluler. Tanpa kabel, gunakan jaringan lokal yang sama.
2. Pindai QR dari aplikasi. Periksa nama koneksi di panel. Adaptor USB yang dikenali mendapat prioritas saat penyambungan. Ketuk indikator ms di HP untuk melihat median dan P95 waktu pulang-pergi paket.
3. Pilih profil di HP. Klik **Aktifkan input** di PC lalu ketuk **Mulai** di HP. Tekan **F12** untuk menghentikan input.

### Diagnosis gamepad

Panel menampilkan status ViGEmClient dan ViGEmBus secara terpisah. Bila DLL di samping aplikasi hilang atau tidak cocok, penerima mencoba salinan x64 bawaan yang terverifikasi. Jika driver belum terhubung, buka **Panduan driver** lalu **Periksa ulang**.

Gamepad virtual memerlukan [ViGEmBus](https://github.com/nefarius/ViGEmBus/releases/tag/v1.22.0) yang kompatibel. Pengembangan driver ini sudah berakhir. Driver tidak disertakan. Mouse tetap bisa digunakan tanpanya.

Uji otomatis mencakup gestur, sensor sintetis, koneksi lokal simulasi, pemulihan DLL, dan verifikasi paket oleh updater 7.2. Keluaran driver Windows, tethering fisik, dan latensi dari sentuhan sampai game belum diuji di perangkat nyata. Latensi di bawah 1 ms belum terverifikasi.

Baca [panduan lengkap](https://github.com/Van2you/Van2pad-Releases/blob/main/MULAI-DI-SINI.txt) untuk pengaturan dan kalibrasi.
