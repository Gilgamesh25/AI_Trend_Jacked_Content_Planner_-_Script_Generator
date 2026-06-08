# 🤖 AI Trend-Jacked Content Planner & Script Generator

[![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)](https://www.python.org/)
[![Google Gemini](https://img.shields.io/badge/Powered%20By-Google%20Gemini%202.5-orange)](https://ai.google.dev/)
[![Environment](https://img.shields.io/badge/Platform-Google%20Colab-yellow)](https://colab.research.google.com/)

Aplikasi berbasis Python yang dirancang untuk membantu *Content Creator*, *Social Media Specialist*, dan *Digital Strategist* memproduksi skrip video pendek (*TikTok/Reels*) secara instan. 

Aplikasi ini bekerja dengan teknik **"Trend-Jacking"**, yaitu mengambil tren berita riil yang sedang hangat detik ini via *Live RSS Scraping*, lalu menggunakan **Google Gemini AI** untuk mengawinkannya dengan *niche* konten spesifik pengguna secara otomatis dan mengarahkannya langsung menjadi dokumen Microsoft Word (`.docx`) siap pakai.

---

## ✨ Fitur Utama

* **🔥 Live Indonesia Trend Aggregator:** Melakukan *scraping* berita dan topik terhangat di Indonesia secara *real-time* tanpa memerlukan API key pihak ketiga yang rumit.
* **🧠 Contextual Prompt Engineering:** Menggunakan model `gemini-2.5-flash` untuk menganalisis tren makro dan menyusun strategi *angle* konten yang relevan dengan target audiens.
* **🎬 Short-Form Script Architecture:** Menghasilkan skrip video berdurasi 30-45 detik yang dilengkapi dengan struktur viral: *Hook (3 detik pertama)*, *Body/Problem*, *Solution*, dan *Call to Action (CTA)* yang natural.
* **📝 Automated Word Formatting (.docx):** Mengonversi output teks dari AI langsung menjadi dokumen Word dengan tatanan tipografi profesional (Judul, Sub-judul berwarna, penanda durasi otomatis tebal) dan langsung memicu unduhan otomatis ke komputer pengguna.

---

## 🛠️ Tech Stack & Library

Proyek ini dibangun sepenuhnya menggunakan ekosistem Python di Google Colab dengan memanfaatkan library berikut:

* **[Google GenAI SDK](https://github.com/google/generative-ai-python):** Menghubungkan aplikasi dengan model LLM Gemini terbaru.
* **Feedparser:** Untuk melakukan parsing data RSS Feed berita lokal secara *real-time*.
* **Python-Docx:** Menyusun format dokumen Word secara struktural via kode Python.
* **Pandas:** Mengelola dan menampilkan tabel tren data di terminal/notebook secara rapi.

---

## 🚀 Cara Penggunaan di Google Colab

### 1. Prasyarat (Prerequisites)
Dapatkan API Key gratis terlebih dahulu melalui [Google AI Studio](https://aistudio.google.com/).

### 2. Setup Google Colab Secrets
1. Buka Google Colab Anda.
2. Klik ikon **Gembok (Secrets)** di menu sebelah kiri.
3. Tambahkan Secret baru dengan nama: `GEMINI_API_KEY`.
4. Masukkan API Key Anda di kolom *Value* dan aktifkan **Notebook Access**.

### 3. Alur Kerja Aplikasi
Saat program dijalankan, Anda akan dipandu melalui langkah-langkah interaktif berikut:

[Sistem mengambil 5 Tren Teratas Hari Ini]
👇
[User memilih nomor indeks Tren Berita]
👇
[User mengetik Niche Akun (Misal: Edukasi Karir, Humor Kantoran)]
👇
[AI Memproses Strategi Konten & Skrip]
👇
[File .docx otomatis terunduh dengan tatanan rapi]

## 📁 Struktur Output Dokumen Word

Dokumen `.docx` hasil ekspor telah diformat secara otomatis dengan panduan visual sebagai berikut:
* **Judul Utama:** Menggunakan font *Calibri (20pt, Bold, Blue-Grey)* diletakkan di tengah.
* **Sub-Heading (###):** Otomatis dikonversi menjadi judul bagian berwarna biru dengan spasi paragraf yang ideal.
* **Penanda Waktu (00:00):** Baris yang mendeteksi durasi skrip otomatis dicetak tebal (*Bold*) untuk mempermudah proses *shooting/voiceover*.


## 📈 Pengembangan Selanjutnya (Roadmap)
* [ ] Integrasi langsung dengan TikTok & Instagram Graph API untuk analisis performa kompetitor.
* [ ] Menambahkan fitur *Voice Synthesis* memanfaatkan library `gTTS` agar skrip bisa langsung bersuara.
* [ ] Fitur *Multi-language output* (Konversi skrip otomatis ke bahasa daerah atau bahasa Inggris).
