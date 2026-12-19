# SURUHAN TUGAS — Pembuatan Web Pelanggan BISA RANCAGE (PWA)

Dokumen ini berisi instruksi lengkap (*task prompt*) yang siap diunggah ke **Antigravity** bersama paket kode `bisa-rancage-antigravity.zip` untuk mengembangkan dan men-deploy aplikasi web pelanggan **BISA RANCAGE** ke **GitHub Pages**.

---

## 1. Identitas & Ruang Lingkup Proyek
- **Nama Platform (di UI):** `BISA RANCAGE` *(jangan menampilkan nama PT atau badan hukum pada tampilan yang dilihat pengguna)*
- **Tagline:** *"Praktis dan Serba Bisa"*
- **Ruang Lingkup:** **Khusus Antarmuka Pelanggan (Customer Web App)**. Jangan membuat portal mitra atau dashboard admin di proyek ini.
- **Wilayah Layanan:** Kota Bandung, Kecamatan Jatinangor, Kabupaten Bandung, dan Kabupaten Sumedang.
- **Target Pengguna:** Mahasiswa perantau di kos, pekerja sibuk, dan keluarga dengan lansia.
- **Referensi UX:** Seperti alur pemesanan **Gojek, namun lebih sederhana, bersih, dan ramah lansia** (font minimal 16px, tombol besar, kontras tinggi, alur linear 4 langkah, tanpa footer tulisan kecil di paling bawah).
- **Pilihan Mitra:** **Sukang (Super Kang)** untuk mitra pria dan **Suteh (Super Teh)** untuk mitra wanita.

---

## 2. Panduan Visual & Color Palette (Dominan Putih + Batik Sogan)
- **Warna Utama (Background & Card):** `#FFFFFF` (Putih Bersih)
- **Surface Pendukung / Pemisah:** `#F8F5F1` (Warm Ivory) & Border `#EAE0D5`
- **Aksen Utama Batik Sogan (Tombol CTA & Highlight):** `#B87D52` (hover `#9A633C`)
- **Aksen Gelap Batik (Teks Utama & Header):** `#2C1A12` (Cokelat Espresso) & `#181210` (Hitam Batik)
- **Teks Sekunder:** `#6B5446`
- **Warna Status Fungsional:** Hijau Terverifikasi (`#2E7D32`), Amber Menunggu/Proses (`#D97706`), Merah Pengaduan/Tolak (`#C62828`).
- **Aksen Motif:** Sentuhan motif batik Sogan (Kawung) yang tipis dan modern pada strip header dan kartu langkah agar menyatu rapi dengan dominasi warna putih.

---

## 3. Fitur Utama Pelanggan yang Harus Tersedia
1. **2 Kategori Besar dengan Banyak Pilihan & Tarif Berjenjang (+10% untuk Keahlian):**
   - Kolom pencarian cepat di beranda untuk memfilter semua tugas.
   - **Tugas Personal:** Memasak Harian, Bersih-Bersih Kos/Rumah, Belanja Makanan & Minuman, Belanja Obat/Apotek, Antar Barang/Kurir Lokal, Cuci & Setrika Pakaian, Pendampingan Lansia, Titip Antre/Urus Dokumen, Jaga Rumah/Hewan Peliharaan, Bantuan Pindahan Ringan.
   - **Tugas Keahlian (+10% lebih mahal dari Tugas Personal):** Les Privat SD/SMP/SMA, Pendampingan Tugas & Belajar, Servis Elektronik Ringan, Perbaikan Listrik/Lampu, Perbaikan Ledeng/Keran Air, Rakit Furnitur/Perabot, Instalasi Wi-Fi/Laptop/HP, Potong Rambut/Grooming di Rumah, Foto/Video Konten Sederhana, Perawatan Taman/Kebun.
   - **3 Tingkat Durasi Pengerjaan:**
     - **Tugas Personal:** Mudah (1–2 jam: `Rp10.000 – Rp50.000`), Sedang (3–5 jam: `Rp50.000 – Rp100.000`), Sulit (6–10 jam: `Rp100.000 – Rp300.000`).
     - **Tugas Keahlian (+10%):** Mudah (1–2 jam: `Rp11.000 – Rp55.000`), Sedang (3–5 jam: `Rp55.000 – Rp110.000`), Sulit (6–10 jam: `Rp110.000 – Rp330.000`).
     - Ditambah estimasi **Ongkos Transport** (`Rp10.000 – Rp20.000`).
2. **Tampilan Harga Ringkas untuk Pelanggan:**
   - Pelanggan cukup melihat **rincian biaya yang perlu dibayar** (Tarif Jasa + Ongkos Transport = Total Bayar).
   - **Jangan menampilkan** rincian potongan komisi 10%, upah bersih mitra 90%, maupun keterangan teknis penahanan gaji mitra di tampilan pelanggan.
3. **Pilihan Mitra (Sukang / Suteh) + Alur Menunggu Persetujuan & Harga Balik:**
   - Filter cepat: **Semua**, **Sukang (Pria)**, atau **Suteh (Wanita)**, dilengkapi **Ikon Terverifikasi (KTP/SKCK/SIM)**, **Lulus Pelatihan SOP**, dan **Lencana Keahlian**.
   - Setelah pelanggan memilih mitra, masuk ke layar **Waktu Tunggu Persetujuan Mitra** (dengan *countdown timer*):
     - Mitra dapat **menerima tarif**, **mengajukan harga balik (counter-offer)**, atau **menolak**.
     - Jika mitra **menolak**, pesanan **otomatis dilempar ke mitra terdekat lainnya** dengan alur waktu tunggu yang sama.
     - Jika mitra **mengajukan harga balik / menerima**, keputusan akhir berada di tangan **pembeli** untuk memilih **Setujui & Lanjut** atau **Tolak & Cari Mitra Lain**.
4. **Live Chat dalam Browser & Pelacakan GPS Dua Arah:**
   - Peta pelacakan GPS 2 arah real-time (Leaflet / Maps API) + **Live Chat langsung di browser** dengan tombol pesan cepat (*quick replies*).
5. **Pembayaran Nontunai & Pengaduan/Refund Berbukti:**
   - Pembayaran via **QRIS** atau **Dompet Digital (GoPay, OVO, DANA, ShopeePay)**.
   - Setelah pembayaran dikonfirmasi, pelanggan dapat menekan **Selesaikan Pesanan** atau **Ajukan Pengaduan / Refund Berbukti** (unggah foto bukti & kronologi dalam 24 jam).
6. **Masuk Cepat OTP & Pintasan PWA:**
   - Verifikasi OTP cepat (demo `123456`) dan dukungan PWA (`manifest.json`, `sw.js`, banner pasang pintasan).
   - **Tanpa footer teks kecil di bagian paling bawah halaman.**

---

## 4. Instruksi untuk Agent di Antigravity
> *"Pelajari `SURUHAN_TUGAS_ANTIGRAVITY.md` dan `index.html`. Pastikan tampilan tetap dominan putih + Batik Sogan, nama **BISA RANCAGE** tanpa PT, khusus antarmuka pelanggan, tanpa rincian komisi 10% / upah bersih 90% / footer kecil di bawah, memiliki kategori **Tugas Personal** dan **Tugas Keahlian (+10%)**, serta alur waktu tunggu persetujuan mitra dengan harga balik dan pengalihan otomatis ke mitra lain bila ditolak."*
