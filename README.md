# 🔍 EduScan — Pemindai Perangkat Pembelajaran Guru

> Alat bantu digital untuk mengevaluasi kelengkapan perangkat pembelajaran berdasarkan **Kurikulum Merdeka** dan **K-13**, mencakup semua jenjang dari **PAUD hingga SMK**.

[![GitHub Pages](https://img.shields.io/badge/Deploy-GitHub%20Pages-blue?logo=github)](https://pages.github.com)
[![Kurikulum Merdeka](https://img.shields.io/badge/Kurikulum-Merdeka%202024-green)](https://kurikulum.kemdikbud.go.id)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## ✨ Fitur Utama

- 🎯 **Scanner perangkat ajar** — CP, ATP, Modul Ajar, RPP, Asesmen, LKPD, P5, dan lainnya
- 🏫 **Semua jenjang** — PAUD, SD, SMP, SMA, SMK
- 📚 **Dua kurikulum** — Kurikulum Merdeka & Kurikulum 2013
- 📊 **Skor kelengkapan** dengan visualisasi ring chart dan bar chart
- 💡 **Rekomendasi otomatis** berbasis pendekatan Deep Learning
- 📥 **Ekspor JSON** untuk arsip dan pelaporan
- 🖨️ **Cetak laporan** langsung dari browser
- 🌙 **Dark mode** dengan desain modern

---

## 🚀 Deploy ke GitHub Pages

### Langkah 1: Clone / Fork Repositori
```bash
git clone https://github.com/username/eduscan.git
cd eduscan
```

### Langkah 2: Push ke GitHub
```bash
git add .
git commit -m "Initial commit: EduScan"
git push origin main
```

### Langkah 3: Aktifkan GitHub Pages
1. Buka repositori di GitHub
2. Klik **Settings** → **Pages**
3. Di bagian **Source**, pilih branch `main` dan folder `/ (root)`
4. Klik **Save**
5. Website akan tersedia di: `https://username.github.io/eduscan`

---

## 📁 Struktur Proyek

```
eduscan/
├── index.html        # Aplikasi utama (single-file)
├── README.md         # Dokumentasi ini
└── LICENSE           # MIT License
```

> **Catatan:** EduScan adalah aplikasi single-page tanpa dependensi eksternal (selain Google Fonts). Tidak memerlukan build tool, npm, atau server backend.

---

## 🎓 Perangkat yang Didukung

| Kode | Nama Perangkat | Jenjang |
|------|---------------|---------|
| CP   | Capaian Pembelajaran | PAUD–SMK |
| ATP  | Alur Tujuan Pembelajaran | PAUD–SMK |
| MA   | Modul Ajar | SD–SMK |
| RPP  | Rencana Pelaksanaan Pembelajaran | PAUD–SMK |
| AS   | Asesmen Diagnostik | SD–SMK |
| AF   | Asesmen Formatif | SD–SMK |
| AS2  | Asesmen Sumatif | SD–SMK |
| P5   | Modul Projek P5 | SD–SMK |
| BAH  | Bahan Ajar / Media | PAUD–SMK |
| LKPD | Lembar Kerja Peserta Didik | SD–SMK |
| KKTP | Kriteria Ketercapaian Tujuan | SD–SMK |
| PROG | Program Tahunan & Semester | PAUD–SMK |
| STIM | Stimulasi Tumbuh Kembang | PAUD |
| OBS  | Lembar Observasi Perkembangan | PAUD |

---

## 📘 Tentang Deep Learning dalam Kurikulum Merdeka

Pendekatan **Deep Learning** (Pembelajaran Mendalam) mendorong:
- Pemahaman bermakna, bukan hafalan
- Transfer pengetahuan ke konteks nyata
- Pengembangan keterampilan berpikir kritis & kreatif
- Kolaborasi dan komunikasi antar peserta didik

---

## 🤝 Kontribusi

Pull request sangat disambut! Untuk perubahan besar, buka Issue terlebih dahulu.

---

## 📄 Lisensi

[MIT](LICENSE) © 2024 EduScan Contributors
