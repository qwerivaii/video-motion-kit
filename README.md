# Video Motion Kit

Starter kit dan struktur proyek untuk produksi video *motion graphics*, explainer, dan promo berbasis AI agent.

---

## Struktur Proyek

```text
video-motion-kit/
├── footage/           # Tempat menyimpan aset mentah (video, rekaman layar, gambar, audio)
├── referensi/         # Tempat menyimpan referensi visual, gaya animasi, atau contoh video
├── hasil/             # Output video final hasil render (.mp4)
├── design.md          # Input desain: palet warna dan font
├── workflow.md        # Alur kerja produksi video (Riset → Planning → Review → Build → Render)
├── PROMPT-SKILL.txt   # Prompt daftar skill & engine video yang akan di-install
└── .env.example       # Template konfigurasi environment variable (salin ke .env)
```

---

## Kustomisasi Proyek

Starter kit ini dirancang fleksibel dan dapat disesuaikan sepenuhnya dengan kebutuhanmu:

- **`design.md` (Bebas Diubah):** Atur ulang palet warna (latar terang/gelap, surface, teks, aksen) dan pilihan font sesuka hati agar sesuai dengan identitas visual brand atau kanalmu.
- **`workflow.md` (Bebas Diubah):** Sesuaikan alur kerja, struktur naskah, gaya bahasa, tempo *voiceover*, durasi beat, hingga aturan *Review Gate* dan QC sesuai preferensi produksimu.
- **`PROMPT-SKILL.txt` (Pilih Engine Video):** Di file ini kamu bisa mengedit daftar skill yang ingin di-install dan bebas memilih engine pembuatan video yang mau dipakai — apakah menggunakan **Remotion** atau **HyperFrames** (atau keduanya), beserta skill pendukung seperti GSAP, FFmpeg, dan Whisper.

---

## Cara Mulai

1. **Clone repository ini:**
   ```bash
   git clone https://github.com/qwerivaii/video-motion-kit.git
   cd video-motion-kit
   ```

2. **Siapkan API Key:**
   Salin `.env.example` menjadi `.env`, lalu masukkan `GEMINI_API_KEY` milikmu (file `.env` sudah masuk `.gitignore` agar tidak ikut ter-push ke Git).

3. **Sesuaikan Konfigurasi:**
   - Edit `design.md` untuk warna & font.
   - Edit `workflow.md` untuk menyesuaikan alur produksi.
   - Edit `PROMPT-SKILL.txt` untuk memilih engine (**Remotion** atau **HyperFrames**) dan jalankan prompt tersebut ke AI agent untuk meng-install skill yang dibutuhkan.

4. **Mulai Produksi:**
   Taruh aset mentah di `footage/` dan referensi di `referensi/` (jika ada), lalu kirim topik atau instruksi videomu ke agent mengikuti alur di `workflow.md`. Hasil render akhir akan tersimpan di folder `hasil/`.
