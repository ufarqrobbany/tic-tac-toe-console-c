# 🎮 Tic Tac Toe Console Game

## 📖 Deskripsi

Tic Tac Toe Console Game adalah implementasi permainan klasik Tic Tac Toe berbasis Command Line Interface (CLI). Proyek ini dibangun menggunakan bahasa C++ dengan arsitektur modular yang rapi. Tidak hanya sekadar permainan 3x3 biasa, game ini juga dilengkapi fitur bermain melawan bot, sistem pencatatan skor dan *highscore*, serta menu navigasi yang interaktif.

## ✨ Fitur Utama

- 🕹️ **Mode Permainan Ganda:** Mainkan mode **Player vs Player (PvP)** bersama teman, atau tantang komputer dalam mode **Player vs Computer (PvE)**.
- 🤖 **Bot Terintegrasi:** Komputer memiliki logika dasar untuk merespons langkah pemain secara otomatis.
- 🏆 **Sistem Skor & Highscore:** Secara otomatis melacak dan menyimpan riwayat kemenangan serta skor tertinggi ke dalam file eksternal di folder `data/scores/`.
- 🖥️ **Menu Interaktif:** Tampilan antarmuka konsol yang mudah digunakan untuk bermain, melihat panduan (`help.txt`), dan membaca kredit (`credits.txt`).
- 🕒 **Informasi Waktu Real-time:** Menampilkan waktu dan tanggal saat permainan berlangsung.

## 🛠️ Prasyarat

Jika Anda ingin melakukan kompilasi ulang dari kode sumber, pastikan Anda telah menginstal:
- **Compiler C++**, seperti GCC/G++ (MinGW untuk sistem Windows) atau Clang.
- Lingkungan Terminal / Command Prompt.

## 🚀 Instalasi dan Cara Penggunaan

### Opsi 1: Menjalankan Langsung (Khusus Windows)
Jika Anda pengguna Windows, Anda dapat langsung mengeksekusi file yang telah di-*build*:
1. Buka folder proyek.
2. Jalankan file `main.exe` melalui File Explorer atau melalui Command Prompt dengan perintah:
   ```cmd
   .\main.exe
   ```

### Opsi 2: Kompilasi dari Source Code (Multi-platform)
Jika Anda ingin memodifikasi kode atau menjalankan game ini di sistem operasi lain (seperti Linux/macOS), ikuti langkah berikut:
1. Buka Terminal / Command Prompt.
2. Navigasikan (gunakan perintah `cd`) ke direktori proyek ini.
3. Kompilasi seluruh kode sumber menggunakan compiler `g++`:
   ```bash
   g++ main.cpp src/*.cpp -o tictactoe
   ```
4. Setelah kompilasi berhasil, jalankan programnya:
   - **Di Windows:**
     ```cmd
     .\tictactoe.exe
     ```
   - **Di Linux / macOS:**
     ```bash
     ./tictactoe
     ```

## 📂 Struktur Proyek Terpenting

- `main.cpp` : File utama (titik masuk) program.
- `src/` : Kumpulan modul *source code* pendukung (seperti `game.cpp`, `board.cpp`, `bot.cpp`, `menu.cpp`, `score.cpp`, dll).
- `data/` : Folder untuk penyimpanan file eksternal permainan, termasuk riwayat skor, *highscores*, serta teks bantuan dan kredit.

## 👥 Informasi Pengembang

**Politeknik Negeri Bandung**

- **Kelas / Prodi:** 1A / D4 Teknik Informatika
- **Kelompok:** 8 - DedeGacor88
- **Anggota:**
  - Umar Faruq Robbany (231524028)
  - Jizdan Mulkan Nailan (231524011)
  - Muhammad Aslim Salman (231524014)
- **Tahun:** 2023
