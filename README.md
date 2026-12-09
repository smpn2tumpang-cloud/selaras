# SELARAS (Sistem Elektronik Laporan Perjalanan Dinas Terarah & Sistematis)

![Version](https://img.shields.io/badge/Versi-v3.4%20ID-C26D38?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-Web%20Responsif%20(Mobile--First)-181C24?style=for-the-badge)
![Backend](https://img.shields.io/badge/Backend-Google%20Apps%20Script%20%26%20Drive-0F9D58?style=for-the-badge)

**SELARAS (Sistem Elektronik Laporan Perjalanan Dinas Terarah & Sistematis)** adalah aplikasi web responsif (*mobile-compatible*) yang dirancang untuk memodernisasi dan menertibkan proses pelaporan perjalanan dinas guru maupun pegawai secara digital. 

Mengusung antarmuka bergaya *Midnight Titanium & Copper*, aplikasi ini menggantikan pencatatan manual menjadi alur pelaporan terpusat yang terhubung langsung dengan **Google Spreadsheet** (sebagai basis data laporan dan master pegawai) serta **Google Drive** (sebagai penyimpanan otomatis berkas foto dokumentasi, PDF Surat Tugas/SPPD, dan dokumen Resume/Notula).

---

## ✨ Fitur Utama

- **📊 Dashboard Statistik & Visualisasi Interaktif:**
  - Filter periode statistik berdasarkan rentang tanggal berformat Indonesia (Tanggal – Bulan – Tahun) maupun pintasan **Bulan Ini** dan **Semua**.
  - Kartu indikator utama otomatis: **Total Perjadin**, **Total Hari Dinas**, dan **Pegawai Teraktif**.
  - Grafik interaktif menggunakan **Chart.js** dengan mode **Tren Bulanan** (*Bar Chart*) dan **Per Jabatan** (*Doughnut Chart*).
- **📝 Formulir Pelaporan Multi-Step Wizard (3 Langkah):**
  - **Langkah 1 (Identitas & SPT):** Fitur *auto-fill* NIP, Jabatan, dan Email otomatis saat memilih nama pegawai dari *dropdown*, serta input Nomor SPT/SPPD.
  - **Langkah 2 (Waktu & Kegiatan):** Input tanggal dan jam berangkat maupun pulang dalam format 24 jam WIB dengan validasi otomatis.
  - **Langkah 3 (Unggah & Kompresi Berkas Otomatis):**
    - **Foto Dokumentasi (Wajib):** Mendukung pengambilan langsung dari kamera maupun galeri, otomatis dikompresi di bawah **1 MB** menggunakan HTML5 Canvas.
    - **Surat Tugas / SPPD PDF (Wajib):** Otomatis dikompresi di bawah **1 MB** di sisi klien menggunakan **PDF.js** & **jsPDF**.
    - **Resume / Notula (Opsional):** Mendukung format PDF (kompresi otomatis `< 1 MB`) maupun Microsoft Word (`.doc`/`.docx`, maks. `1 MB`).
- **🗂️ Arsip, Paginasi & Export Laporan:**
  - Pencarian cepat berdasarkan nama pegawai, acara, nomor SPT, atau lokasi tujuan serta filter rentang tanggal.
  - Paginasi rapi (10 data per halaman) dengan tautan langsung ke berkas lampiran di Google Drive.
  - Ekspor rekapitulasi ke **Excel (`.xlsx`)** menggunakan **SheetJS** dan **PDF Lanskap Siap Cetak (`.pdf`)** menggunakan **jsPDF AutoTable**.
- **🔄 Status Bar Sinkronisasi Real-Time & Mode Offline:**
  - Memantau status koneksi dengan Google Spreadsheet secara langsung lengkap dengan waktu pembaruan terakhir (WIB) serta deteksi status jaringan *online/offline*.
- **💡 Pop-up Panduan Singkat Penggunaan:**
  - Muncul otomatis saat aplikasi pertama kali diakses agar pengguna langsung memahami alur pelaporan dari awal hingga unduh rekapitulasi.

---

## 🛠️ Teknologi yang Digunakan

- **Frontend:** HTML5, Vanilla JavaScript (ES6+), [Tailwind CSS (CDN)](https://tailwindcss.com/), Google Fonts (*Plus Jakarta Sans*)
- **Visualisasi Data:** [Chart.js](https://www.chartjs.org/)
- **Pemrosesan & Ekspor Berkas:**
  - [SheetJS (`xlsx`)](https://sheetjs.com/) — Ekspor data ke format Excel
  - [jsPDF](https://github.com/parallax/jsPDF) & [jsPDF-AutoTable](https://github.com/simonbengtsson/jsPDF-AutoTable) — Pembuatan & kompresi PDF
  - [PDF.js](https://mozilla.github.io/pdf.js/) — Render halaman PDF untuk kompresi otomatis `< 1 MB`
- **Backend & Penyimpanan:** Google Apps Script (Web App), Google Sheets, Google Drive

---

## 📁 Struktur Direktori Repositori

├── index.html          # Kode utama antarmuka, logika kompresi, validasi & integrasi API
├── logo-selaras.png    # Logo aplikasi SELARAS (Favicon, Header & Modal)
├── travel-wall.webp    # Gambar latar belakang aplikasi
└── README.md           # Dokumentasi repositori

🚀 Cara Instalasi & Konfigurasi
Clone atau Unduh Repositori

Bash
git clone [https://github.com/username-anda/selaras.git](https://github.com/username-anda/selaras.git)
cd selaras
Siapkan Backend Google Apps Script

1. Buat Google Spreadsheet baru yang memiliki sheet data laporan dan sheet master pegawai.
2. Buka Extensions > Apps Script, tempelkan skrip penerima metode GET (mengembalikan JSON { status, employees, data }) dan POST (menyimpan data ke Spreadsheet serta mengunggah file Base64 ke Google Drive).
3. Klik Deploy > New deployment > Web app, atur akses ke Anyone (Siapa saja), lalu salin URL Web App yang dihasilkan.
4. Hubungkan URL Apps Script ke Frontend
5. Buka file index.html, cari konstanta APPS_SCRIPT_URL di bagian <script>, lalu ganti dengan URL Web App Anda:
    const APPS_SCRIPT_URL = "[https://script.google.com/macros/s/URL_WEB_APP_ANDA/exec](https://script.google.com/macros/s/URL_WEB_APP_ANDA/exec)";
6. Jalankan / Publikasikan
7. Anda dapat menghosting aplikasi ini secara gratis menggunakan GitHub Pages, Vercel, Netlify, atau membukanya langsung melalui server web lokal.

📖 Alur Singkat Penggunaan
1. Sinkronisasi Awal: Pastikan indikator Status Bar di bagian atas berwarna hijau (Tersinkronisasi dengan Spreadsheet).
2. Input Laporan: Ketuk tombol Input Laporan pada header atas atau pilih menu Lapor di bilah navigasi bawah.
3. Isi Data (Langkah 1 & 2): Pilih nama pegawai (NIP, Jabatan, dan Email otomatis terisi), masukkan Nomor SPT, jadwal berangkat/pulang, serta detail kegiatan.
4. Unggah Lampiran & Kirim (Langkah 3): Unggah Foto Dokumentasi dan PDF Surat Tugas/SPPD (serta Notula jika ada), periksa ringkasan pada jendela konfirmasi, lalu kirim laporan.
5. Pantau & Unduh Rekap: Buka menu Rekap untuk melihat arsip laporan atau mengunduh rekapitulasi dalam format Excel (.xlsx) maupun PDF (.pdf).

📄 Lisensi & Hak Cipta
Copyright © 2026 opit_espero. Hak cipta dilindungi Undang-undang.
