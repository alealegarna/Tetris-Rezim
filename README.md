# Tetris Rezim

Game Tetris berbasis HTML, CSS, dan JavaScript murni (Canvas 2D) dengan pop-up meme bertema Indonesia, efek suara Web Audio API, combo, level progresif, dan kontrol responsif untuk desktop maupun mobile.

## Mainkan Langsung

- **GitHub Pages:** https://alealegarna.github.io/Tetris-Rezim/

## Fitur

- **Papan 10×20** dengan 7-bag randomizer dan preview balok berikutnya yang terpusat rapi.
- **Gravitasi berbasis delta time** sehingga kecepatan jatuh konsisten di layar 60Hz, 120Hz, maupun 144Hz.
- **Wall kick** saat memutar balok di dekat dinding atau tepi.
- **Skor, Combo, High Score** (`localStorage`), dan **naik level setiap 15 baris** dengan perubahan warna tema otomatis.
- **Animasi hapus baris & efek suara** menggunakan Web Audio API + pengumuman TTS generik (`Web Speech API` `id-ID`) saat pop-up Level Up dan Game Over, dengan fallback otomatis ke efek Web Audio.
- **Slot audio kustom opsional** di folder [`audio/`](audio/README.md) (`levelup.mp3` dan `gameover.mp3`) serta tombol **Suara On/Off** (mute).
- **Tombol Main Lagi (Restart)** langsung di layar Game Over (atau tekan `Enter` / `R`).
- **Responsif untuk mobile & desktop**, dengan tombol kontrol sentuh otomatis pada layar `<= 768px`.

## Kontrol

### Keyboard (Desktop)
| Tombol | Aksi |
| --- | --- |
| `←` / `→` atau `A` / `D` | Geser kiri / kanan |
| `↑` atau `W` | Putar balok |
| `↓` atau `S` | Soft drop |
| `Spasi` | Hard drop |
| `P` | Jeda / Lanjut |
| `M` | Suara On / Off (Mute) |
| `Enter` / `R` | Main lagi (saat Game Over) |

### Sentuh (Mobile)
Gunakan tombol arah, putar, soft drop, dan **HARD DROP** yang tampil di bawah papan permainan.

## Menjalankan Secara Lokal

Cukup buka file `index.html` langsung di browser, atau jalankan server statis lokal:

```bash
python3 -m http.server 8000
```

Lalu buka `http://localhost:8000`.
