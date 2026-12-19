# BISA RANCAGE — Web Pelanggan (PWA)

Antarmuka web responsif (khusus pelanggan) untuk **BISA RANCAGE** (*"Praktis dan Serba Bisa"*), siap diunggah ke **Antigravity** dan di-deploy langsung ke **GitHub Pages**.

## Isi Paket
- `index.html` — Aplikasi web pelanggan lengkap (alur 4 langkah sederhana ala Gojek, 3 tingkat durasi, kalkulator 90% hak mitra, GPS 2 arah, Live Chat, QRIS/e-wallet, penahanan dana 1×24 jam, dan form pengaduan/refund berbukti).
- `manifest.json` & `sw.js` — Konfigurasi pintasan Progressive Web App (PWA).
- `.github/workflows/deploy.yml` — Workflow otomatis deploy ke GitHub Pages.
- `SURUHAN_TUGAS_ANTIGRAVITY.md` — Dokumen instruksi tugas siap pakai untuk Antigravity.

## Cara Pakai di Antigravity & GitHub Pages
1. Ekstrak folder ini lalu buka atau unggah ke workspace **Antigravity**.
2. Lampirkan `SURUHAN_TUGAS_ANTIGRAVITY.md` di chat Antigravity jika ingin mengembangkan fitur lanjutan.
3. Push ke branch `main` repositori GitHub Anda, lalu aktifkan **Settings → Pages → Source: GitHub Actions**.
