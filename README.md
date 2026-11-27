https://anggideviyanti.github.io/ais-beauty-clinic/
# AIS Beauty Clinic - Management & Reservation System

Sistem manajemen dan reservasi klinik kecantikan berbasis web yang dirancang untuk mengelola alur pendaftaran pasien, jadwal dokter, rekam medis (EMR), kasir POS, hingga analitik pendapatan secara terintegrasi.

---

Fitur Utama (Multi-Role System)

1. **Client / Pasien Booking**
   - Katalog perawatan interaktif (Facial, Laser, Anti-Aging, Injeksi).
   - Penentuan dokter penanggung jawab otomatis berdasarkan hari praktik.
   - Estimasi biaya langsung dan penerbitan bukti reservasi resmi.

2. **Admin Panel**
   - Pengelolaan antrean pasien aktif dan pendaftaran *walk-in*.
   - Pencetakan kartu anggota (*Regular Member* dan *VIP Exclusive*).
   - Riwayat pendaftaran lengkap.

3. **Dokter & Rekam Medis (EMR)**
   - Pencatatan keluhan, tipe kulit, diagnosa, dan anjuran resep.
   - Dokumentasi foto *Before & After* kondisi kulit.
   - Input tindakan lanjutan dan resep skincare yang terintegrasi ke kasir.

4. **Kasir / POS (Point of Sale)**
   - Kalkulasi tagihan otomatis (tindakan, skincare, biaya konsultasi, dan opsi *VIP Room*).
   - Sistem diskon keanggotaan (*Regular* dan *VIP*).
   - Pemotongan stok produk skincare otomatis setelah pembayaran lunas.
   - Cetak struk/nota pembayaran fisik.

5. **Inventaris & Stok Skincare**
   - Monitoring sisa stok produk secara real-time.
   - Indikator peringatan untuk stok menipis ($\le$ 5 pcs).
   - Fitur penambahan stok dan produk baru.

6. **Executive Analytics & Laporan**
   - Laporan omset pendapatan, total transaksi, dan rata-rata transaksi.
   - Visualisasi grafik tren pendapatan mingguan (Chart.js).
   - Diagram lingkaran (*doughnut chart*) sebaran metode pembayaran (Cash, QRIS, Debit, Transfer).

---

Teknologi yang Penggunaan

- **HTML5** – Struktur halaman aplikasi web.
- **Tailwind CSS** – Styling tampilan UI yang responsif dan modern.
- **JavaScript (ES6+)** – Logika aplikasi, state management, dan manipulasi DOM.
- **Chart.js** – Visualisasi grafik data analitik.
- **Font Awesome & Google Fonts** – Tipografi dan pengayaan ikon.
- **LocalStorage** – Penyimpanan data sementara berbasis browser.

---

 Cara Menjalankan

1. *Clone* atau unggah repository ini ke GitHub.
2. Buka file `index.html` langsung di browser, atau akses tautan live via **GitHub Pages**.
3. Untuk masuk ke mode Staff/Admin/Dokter/Kasir, klik logo klinik di pojok kiri atas dan masukkan PIN default:
   ```text
   PIN Default: 1234
