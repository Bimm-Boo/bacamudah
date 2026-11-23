# BacaMudah

**Materi belajar jadi lebih mudah dibaca, didengar, dan dipahami, terutama bagi penyandang disleksia.**

BacaMudah adalah website alat bantu baca berbasis AI. Pengguna menempelkan teks atau mengunggah PDF materi pelajaran. AI lalu mengubahnya menjadi bahasa yang lebih sederhana, poin-poin, analogi, atau daftar istilah. Hasilnya tampil dengan pengaturan baca ramah disleksia, bisa dibacakan sambil kalimatnya disorot, dan bisa dicek pemahamannya lewat kuis singkat.

| | |
|---|---|
| Website | **https://bacamudah.vercel.app** |
| Video demo | [ISI: tautan YouTube] |
| Lomba | IT RUSH 2026 (HIMATIF UNIB), subtema 5: Pendidikan, Tata Kelola, dan Teknologi Inklusif |
| Tim | Sangatta Keren |

> **Cara tercepat mencoba:** buka website, lalu tekan **Coba demo**. Contoh materi langsung disederhanakan tanpa menunggu AI. Setelah itu tekan **Dengarkan hasil** dan **Kerjakan kuis** di panel demo.

---

## Daftar isi

1. [Masalah yang ingin dibantu](#masalah-yang-ingin-dibantu)
2. [Fitur](#fitur)
3. [Aksesibilitas](#aksesibilitas)
4. [Cara kerja](#cara-kerja)
5. [Menjalankan di komputer sendiri](#menjalankan-di-komputer-sendiri)
6. [Deploy ke Vercel](#deploy-ke-vercel)
7. [Penggunaan AI](#penggunaan-ai)
8. [Tim dan peran](#tim-dan-peran)
9. [Library, font, dan aset](#library-font-dan-aset)
10. [Privasi dan batasan](#privasi-dan-batasan)

---

## Masalah yang ingin dibantu

- Materi pelajaran sering ditulis dengan kalimat panjang, istilah teknis, dan paragraf padat.
- Penyandang disleksia sulit mengenali kata dan mudah kehilangan baris saat membaca. Huruf yang rapat dan latar putih terang membuatnya makin berat.
- Alat bantu baca yang ada biasanya berbahasa Inggris, berbayar, atau hanya menyelesaikan satu masalah (misalnya hanya suara).

Akibatnya, siswa yang kesulitan membaca bisa tertinggal **bukan karena kurang mampu, tetapi karena akses ke materinya tidak setara**.

BacaMudah menggabungkan tiga hal dalam satu website gratis berbahasa Indonesia, tanpa akun dan tanpa instalasi:

1. **Menyederhanakan isi** dengan AI (apa yang dibaca).
2. **Menyesuaikan tampilan** agar nyaman bagi disleksia (bagaimana dibaca).
3. **Mendukung pemahaman** lewat suara dan kuis (apakah sudah paham).

**Untuk siapa?** Siswa SMP/SMA dengan disleksia atau kesulitan membaca, mahasiswa yang membaca modul padat, serta guru, guru BK, guru inklusi, dan orang tua yang menyiapkan materi untuk murid atau anaknya.

---

## Fitur

| Fitur | Penjelasan |
|---|---|
| **Input materi** | Tempel teks (maks. 15.000 karakter) atau unggah PDF berisi teks (maks. 4 MB). Teks dari PDF muncul di kolom input agar bisa dicek dulu. |
| **4 mode AI** | **Teks Sederhana** (kalimat pendek, kata sehari-hari), **Poin-Poin** (5-10 poin utama), **Analogi** (perumpamaan sehari-hari), **Istilah Sulit** (daftar istilah dan artinya). Istilah penting ditebalkan. |
| **Jenjang pembaca** | Pilih **SD**, **SMP**, **SMA**, atau **Mahasiswa**. Jenjang mengatur panjang kalimat (sekitar 10 kata untuk SD sampai 20 kata untuk mahasiswa) dan pilihan kata di keempat mode. Pilihan bawaannya SMP. |
| **Bandingkan dengan materi asli** | Materi asli bisa dibuka tepat di bawah hasil, agar hasil AI mudah dicek, terutama angka, nama, dan definisi penting. |
| **Tampilan ramah disleksia** | Huruf OpenDyslexic / Lexend / biasa, ukuran 16-28 px, jarak baris 1,5-2,5, jarak antarhuruf, 4 warna latar lembut (krem, kuning pucat, biru muda, gelap lembut), penggaris baca, dan Bionic Reading. Pilihan tersimpan di browser. |
| **Baca nyaring + sorot kalimat** | Hasil dibacakan dengan suara bahasa Indonesia dari browser. Kalimat yang sedang dibaca disorot agar tidak kehilangan baris. Kecepatan 0,75x / 1x / 1,25x. Jika perangkat punya lebih dari satu suara bahasa Indonesia, pengguna bisa memilih suaranya. |
| **Kamus kontekstual** | Ketuk istilah bergaris putus-putus, atau blok kata lain di hasil, untuk melihat artinya sesuai kalimatnya, tanpa pindah halaman. |
| **Kuis pemahaman** | AI membuat 3-5 soal pilihan ganda dari materi. Satu soal per layar, langsung ada umpan balik dan penjelasan, lalu skor akhir. Setelah itu, pengguna bisa mengulang soal yang salah saja. |
| **Salin dan unduh** | Salin ke clipboard, unduh .txt, atau unduh **PDF "ramah baca"** yang memakai huruf, ukuran, warna, dan Bionic Reading pilihan pengguna. |
| **Riwayat materi** | Lima materi terakhir beserta mode, jenjang, hasil, dan skor kuisnya tersimpan di browser, bisa dibuka lagi tanpa menunggu AI. |
| **Demo satu klik** | Tombol **Coba demo** menampilkan contoh hasil, perbandingan sebelum dan sesudah, lalu menuntun ke baca nyaring dan kuis. |
| **Halaman Tentang** | Penjelasan masalah, cara pakai, penggunaan AI, privasi, dan batasan. |

---

## Aksesibilitas

Aksesibilitas adalah inti dari BacaMudah, bukan tambahan.

- HTML semantik: judul berurutan, landmark (`header`, `main`, `nav`, `footer`), dan label pada semua input.
- Semua fitur bisa dipakai dengan keyboard. Fokus terlihat jelas.
- `aria-live` mengumumkan proses, hasil, dan pesan error ke pembaca layar.
- Keempat warna latar memenuhi kontras minimal WCAG AA. Latar putih murni dan hitam murni sengaja dihindari.
- Tombol berukuran besar dan berlabel teks, bukan ikon saja.
- Tampilan dibuat mobile-first. Semua fitur bisa dipakai di layar 360 px tanpa geser ke samping.
- Pesan error memakai bahasa yang ramah, dan setiap kegagalan AI punya tombol **Coba lagi**.
- Bionic Reading hanya mengubah susunan kata saat dinyalakan, sehingga pembaca layar tetap membaca kata secara utuh.
- Skor Lighthouse (diuji lewat PageSpeed Insights, 20 November 2026): **100** untuk Performance, Accessibility, Best Practices, dan SEO, di HP maupun desktop.

---

## Cara kerja

```
Browser (HTML, CSS, JavaScript)
   â  teks materi / file PDF
   â¼
Server Flask (Python)
   ââ pypdf ............ mengambil teks dari PDF
   ââ prompts.py ....... menyusun perintah untuk AI
   ââ ai.py ............ memanggil Gemini API dan memeriksa jawabannya
   ââ rate_limit.py .... membatasi 20 permintaan per menit per perangkat
   â
   â¼
Gemini API (Google)
```

- **API key hanya ada di server**, tidak pernah dikirim ke browser.
- Materi pengguna dibungkus tanda batas khusus, dan AI diminta memperlakukannya sebagai bahan bacaan, bukan perintah (mencegah *prompt injection* sederhana).
- Jawaban kuis dari AI diperiksa server (jumlah soal, 4 pilihan, kunci jawaban). Jika tidak valid, server mencoba sekali lagi.
- Jika Gemini sedang sibuk (error 5xx), server mencoba ulang sekali sebelum menampilkan pesan ramah.
- Baca nyaring memakai Web Speech API bawaan browser, jadi tidak memakai kuota API.
- PDF "ramah baca" dibuat langsung di browser dengan jsPDF.

### Endpoint

| Method | Path | Fungsi |
|---|---|---|
| GET | `/` | Halaman utama |
| GET | `/tentang` | Halaman Tentang |
| GET | `/health` | Cek status server |
| POST | `/api/extract-pdf` | Unggah PDF â `{ "text": "..." }` |
| POST | `/api/process` | `{ "text", "mode", "level" }` â `{ "result": "..." }` (`level`: `sd`, `smp`, `sma`, atau `mahasiswa`; bawaan `smp`) |
| POST | `/api/quiz` | `{ "text" }` â `{ "questions": [...] }` |
| POST | `/api/define` | `{ "term", "context" }` â `{ "term", "definition" }` |

Semua error API dikembalikan sebagai JSON `{ "error": "pesan ramah" }` dengan status code yang sesuai.

### Struktur folder

```
bacamudah/
âââ app.py              # Aplikasi Flask: halaman, endpoint API, penanganan error
âââ ai.py               # Pemanggil Gemini, coba ulang, dan validasi kuis
âââ prompts.py          # Template perintah AI untuk tiap mode, kuis, dan kamus
âââ pdf_utils.py        # Mengambil teks dari PDF
âââ rate_limit.py       # Pembatas jumlah permintaan per perangkat
âââ templates/          # Halaman HTML (Jinja2)
âââ public/static/
â   âââ css/style.css   # Seluruh tampilan, termasuk 4 tema warna
â   âââ js/             # app, settings, tts, quiz, dictionary, history, pdf-export, demo
â   âââ fonts/          # Lexend dan OpenDyslexic (di-host sendiri) + font untuk PDF
â   âââ img/logo.svg
âââ sample/             # Contoh materi dan data demo
âââ requirements.txt
âââ .env.example        # Contoh variabel lingkungan (tanpa key asli)
```

---

## Menjalankan di komputer sendiri

Langkah ini untuk macOS. Butuh **Python 3.11 atau lebih baru** (proyek diuji dengan Python 3.13) dan **API key Gemini** gratis dari [Google AI Studio](https://aistudio.google.com/apikey). Cek versi Python dengan `python3 --version`. Jika belum ada atau versinya lebih lama, pasang dari [python.org](https://www.python.org/downloads/).

1. Unduh kode dan masuk ke foldernya:

   ```bash
   git clone https://github.com/Bimm-Boo/bacamudah.git
   cd bacamudah
   ```

2. Buat lingkungan Python terpisah, lalu pasang library:

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt
   ```

3. Salin file contoh pengaturan, lalu buka file `.env` dan isi `GEMINI_API_KEY` dengan API key kamu:

   ```bash
   cp .env.example .env
   ```

4. Jalankan server:

   ```bash
   python app.py
   ```

5. Buka **http://127.0.0.1:5001** di browser. Tekan `Ctrl + C` di Terminal untuk berhenti.

> File `.env` sudah masuk `.gitignore`, jadi API key tidak ikut ter-upload ke GitHub.

### Variabel lingkungan

| Nama | Wajib? | Keterangan |
|---|---|---|
| `GEMINI_API_KEY` | Ya | API key Gemini. Jangan pernah di-commit. |
| `GEMINI_MODEL` | Tidak | Nama model Gemini. Default: `gemini-3.5-flash-lite`. |

---

## Deploy ke Vercel

Website publik berjalan di Vercel (paket Hobby, gratis). Vercel mengenali aplikasi Flask di `app.py` secara otomatis, dan file di folder `public/` disajikan langsung sebagai file statis.

1. Di [vercel.com](https://vercel.com), pilih **Add New â Project**, lalu impor repository ini.
2. Di **Environment Variables**, tambahkan `GEMINI_API_KEY` (dan `GEMINI_MODEL` jika perlu).
3. Tekan **Deploy**. Setiap push ke branch `main` akan ter-deploy otomatis.

Endpoint `/health` bisa dipakai untuk memeriksa apakah server menyala.

---

## Penggunaan AI

Lomba ini mewajibkan transparansi penggunaan AI. Berikut rinciannya.

**1. AI sebagai fitur di dalam website: Gemini API (Google)**

- Dipakai untuk 4 mode penyederhanaan (dengan 4 pilihan jenjang pembaca), kamus kontekstual, dan pembuatan kuis, melalui library `google-genai`.
- AI diminta memakai bahasa Indonesia sederhana dan tidak menambah informasi di luar materi asli.
- Hasil dan kuis untuk tombol **Coba demo** dibuat sekali dengan Gemini dari contoh materi, lalu diperiksa dan dirapikan sebelum disimpan di folder `sample/`. Hal ini juga dijelaskan di panel demo dan halaman Tentang.
- AI tetap bisa keliru, sehingga pengguna diingatkan untuk membandingkan hasil dengan materi asli lewat bagian **Bandingkan dengan materi asli**.

**2. AI sebagai asisten pemrograman: Claude Code (Anthropic)**

- Kode website ini ditulis dengan bantuan **Claude Code** sebagai *AI coding assistant*.
- Tim menentukan masalah, fitur, prioritas, dan arah desain. Claude Code menulis dan menguji kode berdasarkan arahan tersebut, lalu tim meninjau hasilnya dan memberi masukan.
- Riwayat commit dibiarkan utuh sesuai aturan lomba. Sebagian commit mencantumkan Claude sebagai *co-author*, sehingga Claude juga tampil di daftar contributor GitHub.

---

## Tim dan peran

**Tim Sangatta Keren**

| Nama | Peran |
|---|---|
| Abhim Khafillah Agata | Ketua tim dan pengembang produk: menyusun PRD, mengarahkan pembuatan kode bersama Claude Code, memilih desain, mengatur deploy, dan menguji fitur. |
| Fadlan Iffat Inayat | Pengujian dan dokumentasi: menguji website di HP, mengumpulkan masukan pengguna, menyusun README, proposal, dan video demo. |

Yang dikerjakan tim:

- Menyusun dokumen kebutuhan produk (PRD): masalah, target pengguna, fitur, batasan, dan jadwal.
- Memilih arah desain dari beberapa mockup, lalu meminta penyesuaian tata letak untuk HP dan desktop.
- Mengumpulkan masukan penguji dan menentukan perbaikan serta fitur tambahan.
- Menentukan alur demo lomba, menguji website, dan menyiapkan proposal serta video demo.

---

## Library, font, dan aset

Semua aset di-host sendiri. Website tidak memuat file apa pun dari CDN luar.

| Nama | Dipakai untuk | Lisensi |
|---|---|---|
| [Flask](https://flask.palletsprojects.com/) 3.1 | Server web | BSD-3-Clause |
| [google-genai](https://github.com/googleapis/python-genai) 3.3 | Memanggil Gemini API | Apache-2.0 |
| [pypdf](https://github.com/py-pdf/pypdf) 7.1 (dengan `cryptography`) | Mengambil teks dari PDF | BSD-3-Clause |
| [python-dotenv](https://github.com/theskumar/python-dotenv) 1.2 | Membaca file `.env` | BSD-3-Clause |
| [gunicorn](https://gunicorn.org/) 27.0 | Server produksi jika tidak memakai Vercel | MIT |
| [jsPDF](https://github.com/parallax/jsPDF) 2.5.1 | Membuat PDF "ramah baca" di browser | MIT |
| [Lexend](https://github.com/googlefonts/lexend) | Huruf utama website dan PDF | SIL Open Font License 1.1 |
| [OpenDyslexic](https://opendyslexic.org/) | Huruf ramah disleksia | SIL Open Font License 1.1 |
| Web Speech API | Baca nyaring (bawaan browser) | - |

Catatan font:

- Teks lisensi ada di `public/static/fonts/OFL-Lexend.txt` dan `public/static/fonts/OFL-OpenDyslexic.txt`.
- Untuk ekspor PDF, OpenDyslexic dipangkas ke huruf Latin dan diubah ke format TrueType. Karena "OpenDyslexic" adalah *Reserved Font Name*, versi yang diubah ini diberi nama **BacaMudah Disleksia** sesuai ketentuan OFL. Rinciannya ada di `public/static/fonts/pdf/README.txt`.
- Logo, maskot, dan ikon dibuat khusus untuk proyek ini dalam bentuk SVG.

---

## Privasi dan batasan

**Privasi**

- Tidak ada akun, dan materi **tidak disimpan di server**. Materi hanya diproses, lalu dibuang.
- Agar bisa diolah, materi dikirim ke Gemini API versi gratis. Google dapat memakai data tersebut untuk meningkatkan layanannya, dan petugas Google dapat membacanya. Karena itu, peringatan agar tidak memasukkan data pribadi ditampilkan tepat di atas kolom input.
- Pengaturan tampilan dan riwayat materi hanya disimpan di browser pengguna (`localStorage`) dan bisa dihapus kapan saja.

**Batasan**

- Teks maksimal 15.000 karakter sekali proses. PDF maksimal 4 MB dan harus berisi teks (PDF hasil scan belum bisa dibaca).
- Hasil AI bisa sedikit mengubah makna, terutama pada jenjang SD yang kalimatnya paling pendek. Karena itu materi asli selalu bisa dibuka di bawah hasil.
- Suara bahasa Indonesia paling lengkap ada di Google Chrome (desktop dan Android). Pilihan suara hanya muncul jika perangkat punya lebih dari satu suara bahasa Indonesia.
- Satu perangkat bisa mengirim hingga 20 permintaan AI per menit, agar kuota tetap aman untuk semua pengunjung.
- Website memakai server gratis, sehingga akses pertama setelah lama tidak dibuka bisa sedikit lebih lambat.

---

Dibuat oleh tim **Sangatta Keren** untuk IT RUSH 2026.
