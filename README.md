<div align="center">

<img src="icon-192.png" width="96" alt="Logo Review.Yuu">

# Review.Yuu

**Latihan kosakata Jepang (JLPT N3) yang ringan, seru, dan bisa dipakai offline.**

![HTML](https://img.shields.io/badge/HTML-single_file-e34f26)
![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-f7df1e)
![PWA](https://img.shields.io/badge/PWA-installable-0f766e)
![Offline](https://img.shields.io/badge/offline-ready-15803d)

[**Coba aplikasinya →**](https://azkaalkirom.github.io/Review-Yuu-V.2.0/)

</div>

<!-- Tambah screenshot: simpan di folder screenshots/, lalu hapus tanda komentar ini.
| Beranda | Kuis | Flashcard |
|---|---|---|
| ![Beranda](screenshots/beranda.png) | ![Kuis](screenshots/kuis.png) | ![Flashcard](screenshots/flashcard.png) |
-->

## ✨ Fitur

**Belajar**
- 140 kotoba bawaan dalam 4 tema: Kata Kerja, Sifat-i, Sifat-na, dan Tempat/Kehidupan.
- Kuis pilihan ganda (Jepang → Indonesia, Indonesia → Jepang, cara baca, atau campuran).
- Mode ketik hiragana dengan pelafalan setelah menjawab (jika perangkat punya suara Jepang).
- Flashcard yang bisa digeser: kiri belum hafal, kanan sudah hafal. Tandanya hanya berlaku di sesi itu.

**Pantau progres**
- Target harian, streak, dan jadwal mingguan.
- Heatmap waktu belajar aktif.
- Statistik per tema, daftar kotoba yang pernah dikerjakan, dan riwayat sesi.

**Kelola data**
- Tambah dan edit kata atau tema.
- Impor CSV/TXT, ekspor CSV, serta cadangan penuh dalam JSON.
- Mode terang dan gelap.

## ⏱️ Aturan timer dan mastery

| Mode | Fast ⚡ | Medium | Slow 🐢 |
|---|---|---|---|
| Pilihan ganda | ≤ 2,5 detik | ≤ 5 detik | > 5 detik |
| Ketik hiragana | ≤ 2 detik + 0,4 × jumlah kana | ≤ 1,8 × batas Fast | di atas Medium |

- Petunjuk muncul di detik ke-10. Di detik ke-15 soal dicatat *tidak terjawab*.
- Kata menjadi **Mastered** setelah 2× Fast di hari yang berbeda.
- Jawaban salah, lambat, atau tidak terjawab membuat kata masuk daftar **Kata Lemah**.
- Kata Mastered diulang lagi setelah 7 hari, lalu setiap 30 hari.
- Riwayat sesi hanya mencatat pengerjaan 6 soal atau lebih.

## ⌨️ Pintasan keyboard

| Tombol | Saat kuis | Saat flashcard |
|---|---|---|
| `1` – `4` | Pilih jawaban | |
| `Enter` | Periksa / lanjut | Balik kartu |
| `Spasi` | Lanjut (pilihan ganda) | Balik kartu |
| `←` / `→` | | Belum hafal / sudah hafal |
| `↑` / `↓` | | Kartu sebelumnya / lewati |
| `Backspace` | | Batalkan penilaian |
| `Esc` | Keluar sesi | Tutup |

## 🚀 Menjalankan di komputer

```bash
git clone https://azkaalkirom.github.io/Review-Yuu-V.2.0/
cd Review-Yuu-V.2.0
python -m http.server 8000
```

Lalu buka `http://localhost:8000`. File `index.html` juga bisa dibuka langsung, tetapi fitur PWA tidak aktif.

### Deploy ke GitHub Pages

1. Upload semua file ke *root* repository.
2. Buka **Settings → Pages**.
3. Pilih **Deploy from a branch**, branch `main`, folder `/ (root)`, lalu **Save**.

### Pasang di HP

- **Android (Chrome):** menu ⋮ → *Instal aplikasi* atau *Tambahkan ke layar utama*.
- **iPhone (Safari):** tombol Bagikan → *Tambahkan ke Layar Utama*.

## 📥 Format impor kosakata

Kolom `kanji` dan `meaning` wajib diisi, sisanya opsional.

```csv
kanji,reading,meaning,category,level,notes
経験,けいけん,pengalaman,Kata Benda,N3,経験を積む
```

## 🔒 Data kamu

Progres disimpan di browser perangkatmu, tanpa akun dan tanpa server. Data tidak tersinkron otomatis antar perangkat, jadi unduh **Cadangan JSON** secara berkala, terutama sebelum ganti HP atau membersihkan data browser.

## 📁 Struktur file

```text
├── index.html             # seluruh aplikasi (HTML, CSS, JavaScript)
├── manifest.webmanifest   # identitas PWA
├── sw.js                  # service worker untuk mode offline
├── icon-192.png
├── icon-512.png
├── icon-maskable.png
└── README.md
```

## 🗺️ Rencana

- [ ] "Paket Hari Ini": kata harian otomatis yang tetap bisa diganti.
- [ ] Menambah kosakata sampai sekitar 3.000 kata.
- [ ] Jarak ulangan bertahap untuk koleksi kata yang besar.

---

<div align="center">

がんばってください！ 🌸

</div>
