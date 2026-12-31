# 🚀 Roket Hijaiyah

**Petualangan 29 Huruf Hijaiyah di Tata Surya** — game edukasi interaktif berbasis web (*single-file* HTML/CSS/JS) yang dirancang untuk anak-anak usia 2–10 tahun, tanpa iklan, tanpa backend, dan mudah dijalankan di HP maupun komputer.

## ✨ Fitur Utama

- **Tema Tata Surya & Robot Bip** — Peta orbit 7 planet (Merkurius sampai Neptunus) + Bumi, fakta & teka-teki planet, serta tampilan antariksa futuristik.
- **29 Huruf Hijaiyah** — Mencakup 28 huruf utama ditambah **Hamzah (`ء`)**.
- **3 Tingkat Usia**:
  - **🌱 Bintang Kecil (2–4 th)** — Dua kartu besar, fokus mengenal bunyi & bentuk tanpa nilai/kata salah.
  - **🚀 Penjelajah (5–7 th)** — Alur lengkap: Kenalan → Tulis Terpandu → Pasangkan → Kuis Terbang → Teka-teki Planet.
  - **🪐 Kapten (8–10 th)** — Semua fitur Penjelajah ditambah misi **Bisa Disambung vs Tidak** dan **Misi Harakat** (Fathah / Kasrah / Dhammah).
- **2 Pilihan Urutan Belajar** — **Urutan Alfabet** (Alif → Ya) dan **Urutan Bertahap** (dimulai dari huruf yang mudah diucapkan).
- **Menulis Huruf Terpandu (*Stroke-by-Stroke*)** — Panduan titik awal, panah arah, toleransi koridor, ketuk titik untuk huruf bertitik, tombol **👀 Tonton** (demo animasi), **🧽 Ulangi**, bantuan otomatis, dan opsi **🎨 Mode Bebas**.
- **Kuis Cerdas & Misi Ulasan** — Pengecoh **Cek Titik** & **Dengar Dulu**, penjaga urutan **Muqatta‘at**, pengulangan huruf yang belum tepat, pujian beruntun, serta **Misi Ulasan Huruf**.
- **🌌 Galaksi Huruf** — Koleksi observatorium 29 huruf lengkap dengan bar energi penguasaan (5 segmen).
- **🪪 Kartu Latihan & Kode Cadangan (`RH1-...`)** — Simpan dan pulihkan progres antar perangkat secara lokal.
- **🔒 Pojok Orang Tua & Guru** — Dilindungi soal matematika singkat, berisi ganti urutan, pengatur volume (panduan, efek, antariksa), **Gerakan Tenang**, **Mode Mengajar (Guru)**, buka semua planet, impor cadangan, dan reset progres.

## ▶️ Cara Menjalankan

### Buka langsung
Cukup buka `index.html` (atau `roket-hijaiyah.html`) di browser modern.

### Jalankan lewat server lokal *(direkomendasikan)*
```bash
python3 -m http.server 8000
```
Lalu buka `http://localhost:8000/`.

### Deploy via GitHub Pages
Aktifkan **Settings → Pages → Source: Deploy from a branch (`main` / root)**. Game akan langsung aktif dengan HTTPS tanpa proses build.

## 📁 Struktur File

```text
roket-hijaiyah/
├── index.html          # File utama game (single-file)
├── roket-hijaiyah.html # Salinan sinkron file game
├── LICENSE             # Lisensi MIT
└── README.md
```

## 📄 Lisensi

© 2026 EduGame by GBU-Project. Dirilis di bawah [MIT License](LICENSE).
