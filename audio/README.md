# Slot Audio Kustom

Secara default, game membacakan teks pop-up menggunakan suara generik bawaan browser (`Web Speech API`, bahasa `id-ID`) ditambah efek suara Web Audio API.

Jika ingin memakai file audio milik sendiri yang memiliki izin pakai:

1. Simpan file audio di folder ini dengan nama:
   - `levelup.mp3` — diputar saat pop-up **Level Up** (`HIDUP JOKOWI!!!`) muncul.
   - `gameover.mp3` — diputar saat pop-up **Game Over** (`HEY ANTEK-ANTEK ASING!!!`) muncul.
2. Buka `index.html`, cari `CUSTOM_AUDIO`, lalu ubah `enabled: false` menjadi `enabled: true`.
3. Jika salah satu file tidak ditemukan atau gagal diputar, game otomatis kembali ke suara TTS generik + efek Web Audio.
