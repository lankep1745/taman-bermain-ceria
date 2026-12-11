# Taman Bermain Ceria — Platform 20-in-1 Game Edukasi Anak

**Taman Bermain Ceria** adalah aplikasi web edukasi interaktif berbasis **React** dan **Tailwind CSS** yang menghadirkan **20 mini-game edukatif** dalam satu platform untuk anak usia sekolah dasar, mencakup bidang Matematika, Bahasa, Sains & Alam, Logika, serta Kebiasaan Baik.

- **Detail Portofolio:** [Taman Ceria Game Edukasi Anak](https://portofolio.politeknikidn.id/detail/taman-ceria-game-edukasi-anak/I5TzWY8kqU)
- **Pengembang:** Maulana Ahmad Khairunnas (`NIM: 260558302023`) — TRPL-1A, Politeknik IDN Bogor

---

## Fitur Utama

1. **20 Mini-Game Edukatif Siap Main:**
   - **Matematika:** *Dino Pintar*, *Lompat Katak*, *Jam Berapa*, *Kasir Cilik*, *Pancing Ikan Angka*, *Susun Menara*
   - **Bahasa:** *Kereta Alfabet*, *Balon Kata*, *Teka-Teki Buah*
   - **Sains & Pengetahuan Umum:** *Tebak Hewan*, *Bulan & Bintang*, *Kuis Tata Surya*, *Tebak Bendera*
   - **Logika, Seni & Kebiasaan Baik:** *Pahlawan Sampah*, *Labirin Kelinci*, *Piano Kucing*, *Masak Sup Ceria*, *Tebak Warna Cepat*, *Bantu Kupu-Kupu*, *Juara Kelas*
2. **Sistem Skor & Progres Permainan:**
   - Setiap permainan menyimpan pencapaian skor secara lokal sehingga anak dapat memantau hasil belajarnya.
3. **Efek Visual & Audio Interaktif:**
   - Dilengkapi animasi perayaan (`canvas-confetti`) dan efek suara interaktif (`src/utils/audio.js`) untuk meningkatkan keterlibatan pengguna.
4. **Antarmuka Ramah Anak & Responsif:**
   - Desain kartu warna-warni yang mudah dipahami pada perangkat desktop maupun tablet/mobile.

---

## Teknologi yang Digunakan

- **Frontend Framework:** React `^18.3.1`
- **Build Tool:** Vite `^6.0.1`
- **Styling:** Tailwind CSS `^3.4.17`, PostCSS, Autoprefixer
- **Ikon & Efek:** `lucide-react` `^1.16.0`, `canvas-confetti` `^1.9.4`

---

## Struktur Folder Project

```text
taman-bermain-ceria/
├── index.html          # Entry point HTML
├── package.json        # Daftar dependensi dan script npm
├── tailwind.config.js  # Konfigurasi Tailwind CSS
├── vite.config.js      # Konfigurasi Vite
└── src/
    ├── App.jsx         # Komponen utama & daftar 20 game
    ├── index.css       # Stylesheet global & directive Tailwind
    ├── main.jsx        # Bootstrap aplikasi React
    ├── games/          # 20 komponen mini-game edukatif (.jsx)
    └── utils/
        └── audio.js    # Utilitas efek suara & confetti
```

---

## Cara Instalasi

1. **Clone repository:**
   ```bash
   git clone https://github.com/lankep1745/taman-bermain-ceria.git
   cd taman-bermain-ceria
   ```

2. **Install seluruh dependensi:**
   ```bash
   npm install
   ```

---

## Cara Menjalankan Project

1. **Jalankan mode pengembangan (development server):**
   ```bash
   npm run dev
   ```
   Buka URL lokal yang tampil di terminal (umumnya `http://localhost:5173`).

2. **Build untuk produksi:**
   ```bash
   npm run build
   ```

3. **Preview hasil build:**
   ```bash
   npm run preview
   ```
