# MCS – Manajemen Channel by Sopian

Unduhan resmi aplikasi **MCS (Manajemen Channel by Sopian)**: kelola banyak channel YouTube sekaligus — Dashboard pendapatan, Analytic, AdSense, Scheduler, Auto Translate, Live Streaming 24 jam, Authenticator 2FA, serta Backup & Import.

> Aplikasi membutuhkan **lisensi aktif**. Pembelian & perpanjangan: **[mcs.sopian.web.id](https://mcs.sopian.web.id)**

## Unduh versi terbaru

| Sistem | File |
|---|---|
| Windows 10/11 (portable, tanpa install) | [MCS-2.1.11-Windows-Portable.exe](https://github.com/asopians/MCS-Download/releases/download/v2.1.11/MCS-2.1.11-Windows-Portable.exe) |
| macOS 11+ (Apple Silicon M1–M4) | [MCS-2.1.11-mac.zip](https://github.com/asopians/MCS-Download/releases/download/v2.1.11/MCS-2.1.11-mac.zip) |

Semua versi: [halaman Releases](https://github.com/asopians/MCS-Download/releases) · terakhir diperbarui 1 Desember 2026

## Cara pasang
**Windows:** buat folder khusus (mis. `C:\MCS`), taruh `MCS-2.1.11-Windows-Portable.exe` di dalamnya, lalu klik dua kali. Bila muncul *"Windows protected your PC"*, klik **More info → Run anyway**. Semua data tersimpan di folder `MCS-Data` di samping file .exe.

**macOS:** ekstrak zip, seret **Managemen Channel by Sopian.app** ke folder **Applications**. Saat pertama dibuka: klik kanan aplikasi → **Open** (atau *System Settings → Privacy & Security → Open Anyway*).

**Update:** aplikasi memberi tahu bila ada versi baru (tombol ⬆️ Update di sidebar) dan menyediakan tombol unduh. Hentikan live dan tutup aplikasi. Windows: taruh .exe baru di folder yang sama dengan yang lama. macOS: ganti aplikasi di folder Applications. Data akun, API, jadwal, pengaturan live & lisensi tetap dipakai; sebaiknya backup dulu lewat menu Backup & Import.

## Catatan versi

### 2.1.11 — Lebih banyak tab Live & lebih stabil di RDP

- Banyak tab Live jauh lebih ringan di Windows: tab yang tidak dibuka tidak memakai jatah tampilan Windows
- Aplikasi tidak lagi crash saat jatah tampilan Windows hampir penuh; peringatan muncul lebih dulu dan tab tetap bisa ditambah
- Windows otomatis diatur agar bisa menampung lebih banyak tab (berlaku setelah RDP di-restart)
- Jam & lisensi lebih stabil di RDP: tetap benar walau zona waktu Windows berbeda atau server waktu diblokir
- Membuka MCS kedua tidak lagi menghapus file sementara MCS pertama yang sedang berjalan
- Live Streaming: galat tak terduga saat memulai dicoba lagi tiap 5 menit dengan notifikasi
- Analytic Channel: periode Per Hari berisi 31 hari terakhir, dan ada keterangan bila YouTube belum mengeluarkan data
- Tampilan keterangan di beberapa menu dirapikan
- Cara update Windows: tutup aplikasi lama, lalu taruh .exe baru di folder yang sama

### 2.1.10 — Lisensi lebih stabil & perbaikan untuk RDP

- Lisensi tidak lagi lepas karena gangguan sementara (PC/RDP berat, server lisensi bermasalah, internet putus sebentar)
- Lisensi: penolakan dipastikan dua kali sebelum aplikasi terkunci, dan alasannya tampil serta tercatat di Log
- Windows: jendela pilih file yang gagal dibuka di RDP / Windows Server dicoba ulang; bila tetap gagal, lokasi file bisa ditempel manual
- Windows: banyak tab Live tidak lagi cepat menghabiskan jatah menu Windows (No more menus can be allocated), dan ada peringatan sebelum jatah habis
- Cara update Windows: tutup aplikasi lama, lalu taruh .exe baru di folder yang sama

### 2.1.9 — Lebih ringan & Simpan/Import tab Live lengkap

- Aplikasi jauh lebih ringan: perbaikan nge-lag (CPU 100% terus) di tab Live Streaming, cocok untuk RDP
- Live Streaming: Simpan / Import data tab kini membawa Data Integrasi, Penonton Serentak & Setelah Live
- Live Streaming: nama bawaan tab kini Tab 1, Tab 2, dst. (nama buatan sendiri tetap)
- Live Streaming: API Channel ada di samping nama Live Channel, tombol Tambah Tab ada di baris tab
- Setelah Live: video tetap masuk playlist yang berurutan otomatis, komentar yang ditolak dicoba ulang
- Auto Translate: bahasa asli selalu dideteksi, video tanpa bahasa default tidak gagal lagi
- Dashboard & Analytic: channel monetisasi yang 30 hari terakhir belum ada pendapatan tetap terbaca Monetisasi
- Windows: semua data dirapikan ke folder MCS-Data di samping .exe. Tutup aplikasi lama, lalu taruh .exe baru di folder yang sama agar data & lisensi tetap terbaca

### 2.1.8 — Setelah Live: playlist & komentar otomatis

- Live Streaming: tab baru "⚡ Setelah Live" — video live otomatis masuk playlist (posisi atas/bawah, batas per tab: ganti video terlama atau berhenti menambah)
- Live Streaming: komentar otomatis setelah live, dipilih acak dari daftar Anda (tambah satu-satu atau Bulk dipisah baris kosong), tidak kembar antar tab dalam 24 jam
- Live Streaming: notifikasi Telegram/WA berisi link untuk pin komentar
- Live Streaming: Stream Key pilihan kini benar-benar dipakai & tersimpan per tab
- Live Streaming: daftar Rotasi Metadata rata bawah dengan kartu Jadwal Live
- Metadata: tag bawaan perangkat (Android/iPhone) otomatis disesuaikan dengan Make yang dipilih
- Scheduler: pilihan "Berisi promosi berbayar" saat upload & edit video
- Windows kini versi portable (1 file .exe, data lama tetap terbaca). Update: unduh versi baru lewat tombol di aplikasi, lalu ganti file lama

### 2.1.7 — Jadwal Live per hari & pilihan zona waktu

- Jadwal Live bisa diatur per hari (misalnya hanya Senin–Jumat atau Sabtu–Minggu)
- Jadwal Live ditambah sesuai kebutuhan lewat tombol + Tambah Jadwal (maksimal 5)
- Zona waktu bisa dipilih: Indonesia (WIB/WITA/WIT) dan negara lain di seluruh dunia
- Jam di aplikasi lebih besar dan menampilkan hari & tanggal
- Thumbnail Live bisa diambil dari link Google Drive publik
- Analytic Channel: filter baru Sepanjang Masa
- Jadwal Live yang bentrok atau terlalu dekat langsung diberi peringatan
- AdSense: akun yang belum disetujui Google tetap bisa ditambahkan (tanda kuning)
- Scheduler: perbaikan Gagal Menyimpan saat edit video & Sync Video untuk video lama
- Popup tidak lagi terpotong saat jendela kecil
- Windows: update dari versi lama tidak lagi meninggalkan dua salinan aplikasi

### 2.1.6 — Video dari Google Drive & Live untuk penonton serentak

- Video Live bisa diambil dari link Google Drive publik, diunduh sekali dan dipakai lagi
- Live untuk Penonton Serentak: live tidak berhenti selama penonton masih ramai dan dilanjutkan ke jadwal berikutnya tanpa live baru
- Menu baru Clear Cache untuk menghapus file sisa supaya penyimpanan tidak membengkak
- Windows: aktivasi tidak lagi blank putih, installer ke Program Files, semua ikon tampil berwarna

### 2.1.5 — Pengecekan lisensi lebih aman

- Lisensi kini diverifikasi server dan tidak bisa dipalsukan. Setelah update, aplikasi minta verifikasi online sekali saat pertama dibuka. Live terjadwal juga mencoba ulang otomatis saat YouTube error 503. Pratinjau thumbnail di Scheduler kini langsung menampilkan thumbnail yang baru ditambahkan.

### 2.1.4 — Pasang update di Windows tidak macet lagi

- Windows: memasang versi baru lewat installer saat aplikasi atau live sedang berjalan tidak macet lagi; aplikasi menutup diri dengan rapi dan live menyala lagi setelah aplikasi dibuka (berlaku mulai update dari versi ini)
- Windows: live (ffmpeg) ikut berhenti bila aplikasi dimatikan paksa lewat Task Manager, tidak lagi tertinggal di latar belakang

### 2.1.3 — Tampilan Live lebih rapi & status API lebih jelas

- Live Streaming: tampilan tab dirapikan tanpa scroll; status serta tombol Start/Stop ada di atas, Media Stream + Rotasi Metadata di kiri, Jadwal Live di kanan
- Live Streaming: 🗂️ Data Integrasi Studio YouTube terlipat jadi 1 baris ringkasan; klik untuk membuka pengaturannya
- Live Streaming: 🔐 API Channel pindah ke baris Tab Stream dan bisa dibuka; statusnya jelas (Terhubung, Client ID / Secret salah, atau login kedaluwarsa), plus tombol 🔄 Cek Koneksi
- Live Streaming: keterangan jadwal diperjelas, jika memakai lebih dari 1 jadwal beri jarak minimal 5 menit
- Rotasi Metadata: tombol Edit selalu terlihat walau judul panjang, dan thumbnail yang sudah dipilih bisa dihapus
- Windows: ikon menu di sidebar kini berwarna dan tampil semua
- Update aplikasi: jendela update lebih rapi; bila unduhan gagal, alasannya tampil dan bisa dicoba lagi

### 2.1.2 — Menu Metadata baru, Scheduler lebih lengkap & Authenticator berkategori

- Menu baru 🧬 Metadata: ubah data di dalam video (judul, tanggal, kamera, lokasi, dll.) langsung di file videonya tanpa render ulang. Isi sendiri atau klik acak, lalu pilih field yang ingin diubah
- Scheduler: hanya video privat, tidak publik, terjadwal & gagal yang tampil. Video terjadwal ditandai kuning (⏰ Dijadwalkan)
- Scheduler: tombol ✏️ Edit & Jadwal menggabungkan judul, deskripsi, thumbnail & status video dalam satu jendela
- Scheduler: jadwal otomatis terpasang di YouTube Studio dan ikut berubah saat 🔄 Sinkronkan. Ada juga pratinjau thumbnail & kartu "Channel terhubung"
- Authenticator: akun bisa dikelompokkan per kategori (Channel, AdSense atau buatan sendiri) dan boleh disimpan tanpa kunci rahasia dulu
- Live Streaming: gagal memasang thumbnail tidak lagi memunculkan popup bertumpuk
- Pesan error kini menjelaskan penyebab & cara mengatasinya dengan bahasa sederhana
- Versi aplikasi tertulis di bawah judul menu samping

### 2.1.1 — Live Streaming lebih stabil, update tanpa hentikan live & Scheduler hemat kuota
- Penting – update dari versi 2.1.0: hentikan live terlebih dahulu, lalu pasang update. Akun, API, jadwal, pengaturan live & lisensi tetap aman
- Live Streaming: live tidak lagi gagal dimulai karena judul/deskripsi (tanda < > diganti otomatis, judul maks. 100 & deskripsi maks. 5.000 karakter, termasuk hasil Import Data)
- Live Streaming: nama tab seragam (Live 1, Live 2, dst.) dan nama yang diubah langsung tersimpan; tombol jadwal "Set" kini bernama "Start"
- Update aplikasi: mulai versi berikutnya, update bisa dipasang walau live berjalan; live terputus ±1 menit lalu menyala lagi otomatis dengan judul & metadata yang sama
- Update aplikasi: tidak pernah terpasang sendiri; unduhan & pemasangan hanya saat Anda klik
- Scheduler: lebih hemat kuota; saat kuota YouTube habis, jadwal ditunda bersama dan dicek tiap 30 menit, lalu langsung dipublish begitu kuota pulih
- AdSense: total saldo dijumlahkan dalam Rupiah; akun bermata uang lain tampil terpisah dengan mata uangnya sendiri
- AdSense: email akun kini ikut disamarkan di pesan peringatan saat tombol 👁 Email aktif
- Authenticator: tombol 👁 Nama baru untuk menyamarkan nama akun (hanya 4 huruf terakhir yang tampil, mis. •••••sdas@gmail.com), aman saat layar direkam
- Tampilan: ukuran jendela menyesuaikan layar (laptop kecil, zoom Windows, RDP) dan sidebar otomatis dirapatkan bila layar pendek
- Tampilan: tombol Info Lisensi, Perpanjang & Reset digabung jadi satu tombol 🔑 Lisensi di sidebar
- Tombol 📋 Log baru di sidebar: berisi error & kejadian penting (live gagal/terputus, kuota habis, upload gagal); klik Salin lalu kirim ke admin bila ada masalah
- Error tak terduga dilaporkan otomatis ke developer agar cepat diperbaiki (tanpa data akun, token, atau password)
- Aplikasi tidak lagi macet saat baru dibuka (sebelumnya bisa tidak merespons hingga ±1 menit bila banyak tab Live Streaming)
- Lisensi: tombol "Beli Lisensi" membuka halaman harga di website resmi, dan setelah lisensi terkunci aplikasi langsung menampilkan layar aktivasi saat dibuka ulang

### 2.1.0 — Scheduler, Bulk Upload & Dompet AdSense
- Menu Scheduler: jadwalkan publish video privat / draft langsung dari aplikasi
- Bulk Upload: banyak video sekaligus dengan jadwal berurutan & thumbnail otomatis
- Dompet AdSense: total saldo YouTube & pembayaran terakhir semua akun
- 1 lisensi kini bisa dipakai di beberapa perangkat
- Aplikasi terbuka jauh lebih cepat

### 2.0.0 — Hadir di macOS + 4 menu baru
- Dukungan macOS dan build Windows
- Menu AdSense, Auto Translate 189 bahasa, Authenticator 2FA, Backup & Import
- Kategori channel, tautan AdSense & Authenticator per channel
- Dashboard baru: pendapatan per hari, 7 hari & 30 hari dengan perbandingan ▲/▼

---
© Sopian · [mcs.sopian.web.id](https://mcs.sopian.web.id)
