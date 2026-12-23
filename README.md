# Van2pad 7.2

Gunakan HP Android sebagai gamepad atau mouse untuk Windows. Hubungkan kedua perangkat ke satu jaringan pribadi dan pindai QR dari panel PC.

**[Lihat rilis terbaru](https://github.com/Van2you/Van2pad-Releases/releases/latest)**

### Unduh untuk HP dan PC

- [Van2pad-7.2.apk](https://github.com/Van2you/Van2pad-Releases/releases/download/v7.2/Van2pad-7.2.apk) untuk Android 8 ke atas
- [Van2pad-7.2-Windows-x64.zip](https://github.com/Van2you/Van2pad-Releases/releases/download/v7.2/Van2pad-7.2-Windows-x64.zip) untuk Windows 10/11 x64

Dari 7.1, perbarui kedua perangkat satu kali. Pasang APK langsung di atas 7.1 agar setelan tetap tersimpan. Tutup penerima lama, ekstrak ZIP ke folder baru lalu jalankan `Van2pad.exe` bersama DLL di folder yang sama.

### Perubahan di 7.2

- Satu koneksi otomatis lewat jaringan lokal. Panel langsung menampilkan QR. HP mencoba beberapa alamat PC secara paralel dan mencoba lagi jika sambungan awal terganggu.
- Pengiriman input berjalan terpisah dari animasi. Tampilan stik, pedal dan indikator kemiringan mengikuti laju layar.
- Versi berikutnya diunduh otomatis dari rilis stabil GitHub setelah pemeriksaan. Android meminta konfirmasi **Pasang**. Windows memasang saat penerima dibuka kembali. Van2pad memeriksa tanda tangan indeks rilis dan isi paket sebelum memasang.

### Mulai bermain

1. Hubungkan HP ke Wi-Fi dan PC ke router yang sama. PC boleh memakai kabel LAN. Pindai QR baru melalui aplikasi.
2. Pilih profil di HP. Klik **Aktifkan input** di PC lalu ketuk **Mulai** di HP. Gunakan **F12** untuk menjeda input.
3. Jika QR terbaca tetapi gagal tersambung, izinkan Van2pad di Windows Firewall khusus jaringan pribadi yang dipercaya. Hindari Wi-Fi tamu, periksa isolasi perangkat dan akses lokal VPN, lalu pilih **Buat QR baru**.

Gamepad virtual memerlukan ViGEmBus yang kompatibel. Driver tidak disertakan. Lihat [panduan lengkap](https://github.com/Van2you/Van2pad-Releases/blob/main/MULAI-DI-SINI.txt).

Pengujian mencakup koneksi lokal dalam simulasi, antarmuka, input dan verifikasi paket. Performa pada HP fisik dan keluaran gamepad di Windows belum diuji langsung.

### Pengaturan

Saat berpindah aplikasi, input dijeda. Ketuk **Mulai** saat kembali jika sesi masih terhubung. Untuk mengakhiri sesi, pilih **Hentikan input & putuskan** di panel. Ikon lonceng di HP mengatur izin Jangan Ganggu.

Mode Mouse dapat digunakan tanpa ViGEmBus. Akurasi mode Meja bergantung pada sensor HP. Pengembangan driver ViGEmBus telah berakhir.

Pilih APK dan ZIP Windows pada halaman rilis. Arsip yang dibuat GitHub dari repositori hanya berisi dokumentasi dan lisensi.
