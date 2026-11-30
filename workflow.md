# Workflow Produksi Video — Riset → Planning → Review → Build → Render

Dokumen ini mengatur alur kerja otomatis pembuatan video explainer dan promo dengan acuan visual [design.md](design.md), serta integrasi skill **HyperFrames**, **video-shotcraft**, dan **anything2explainer**.

---

## Ringkasan Alur & Pilihan Track

```text
[Input Topik / Info User]
        │
        ▼
  1. DEEP RISET (Otomatis)
        │  → verifikasi fakta, harga, tanggal, sumber ber-URL
        ▼
  2. PLANNING (Otomatis)
        │  → pilih track engine, susun SEO, naskah, peta beat, storyboard
        ▼
  ⛔ REVIEW GATE (Wajib Tunggu Persetujuan User)
        │  → user cek fakta, naskah, track/engine, angle, rencana visual
        │  → revisi sampai disetujui ("oke" / "lanjut" / "acc")
        ▼
  3. BUILD (Otomatis setelah ACC)
        │  → jalankan pipeline sesuai track + skill terkait
        ▼
  4. RENDER & QC (Otomatis)
        │  → validasi check, snapshot/still, render MP4 ke hasil/
        ▼
[Output Video Final: hasil/<slug>.mp4]
```

### Pembagian Peran Engine & Skill

| Track / Kebutuhan | Engine & Skill Utama | Kapan Dipakai |
|---|---|---|
| **Track A — Short Explainer Vertikal (Default)** | `hyperframes` + [design.md](design.md) + `gsap-*` (+ `threejs-*` opsional) | Video TikTok/Reels/Shorts 9:16 (`1080×1920`) dengan komposisi dinamis memakai warna & font dari [design.md](design.md). |
| **Track B — Promo Produk / Web UI (Remotion)** | `video-shotcraft` (124 shot cards, Ink Press template, Freesound SFX) | Promo produk/aplikasi berbasis tangkapan halaman web nyata, demo UI, atau butuh resep motion card & sound design `sfx-source.py`. |
| **Track C — Deep Explainer Panjang (Remotion)** | `anything2explainer` (canvas gelap dot/star-field, subtitle, chapter bar, QC Python) | Video edukasi/sains mendalam (2–8 menit) atau ketika user meminta gaya black-canvas MG dari `anything2explainer`. |

> **Integrasi lintas-track:** Di Track A (HyperFrames), agent tetap boleh memakai alat bantu dari kedua skill lain bila relevan — misalnya `sfx-source.py` dari `video-shotcraft` untuk mencari SFX berlisensi, atau standar verifikasi fakta ber-URL & larangan frame diam > 3 detik dari `anything2explainer`.

**Aturan pemicu:** Saat user mengirim topik, tautan, atau info mentah untuk diriset, agent langsung menjalankan **Fase 1 (Deep Riset)** dan **Fase 2 (Planning)** secara otomatis, lalu **berhenti di Review Gate** sebelum masuk ke Fase 3 & 4.

---

## Fase 1 — Deep Riset (Otomatis)

**Tujuan:** Memastikan seluruh klaim video akurat, terbaru, punya sumber URL jelas, dan memiliki sudut pandang solutif sebelum menulis naskah.

### Langkah Agent
1. Telusuri sumber resmi (rilis pers, dokumentasi produk, halaman harga resmi) dan verifikasi tanggal rilis serta ketersediaan di Indonesia (termasuk harga IDR jika relevan).
2. Catat sumber URL untuk setiap angka, tahun, spesifikasi, dan istilah teknis (aturan verifikasi fakta dari `anything2explainer`: fakta tanpa sumber tidak boleh masuk layar maupun VO).
3. Cek batasan nyata produk (kuota, tier gratis vs berbayar, syarat akses, kekurangan yang sering membingungkan pengguna).
4. Inventarisasi bahan lokal di workspace (`footage/`, gambar, rekaman layar, proyek web) jika sudah disediakan user.
5. Tetapkan **angle utama** (problem-solving / how-to / perbandingan nyata, bukan sekadar daftar fitur generik).

### Output Fase 1
Simpan ringkasan riset ke `_plans/<slug>/riset.md` berisi:
- Ringkasan fakta terverifikasi + tanggal + URL sumber.
- Daftar angka/harga/spesifikasi pasti yang boleh masuk naskah.
- Hal yang dilarang diklaim (fakta belum pasti atau klaim benchmark sepihak).

---

## Fase 2 — Planning (Otomatis)

**Tujuan:** Menghasilkan rancangan konten siap produksi yang patuh SEO, natural saat dibaca, dan memakai warna & font dari [design.md](design.md) atau spec track terpilih.

### Langkah Agent
1. **Penentuan Track & Format:**
   - Default ke **Track A (HyperFrames 9:16)** memakai warna & font dari [design.md](design.md), kecuali user meminta promo produk berbasis web (`video-shotcraft` / Track B) atau explainer berdurasi panjang/black-canvas MG (`anything2explainer` / Track C).
   - Cek [design.md](design.md): jika input warna atau font masih placeholder (`#......` / `...`), wajib tanyakan/minta user mengisinya sebelum masuk Fase 3 (Build) — dilarang memakai warna/font default secara sepihak.
2. **Strategi SEO (untuk Short-Form):**
   - Keyword utama wajib terucap di **detik 0–3** (cold open).
   - Headline cover untuk safe zone tengah `1080×1440` (kontras ≥ 4.5:1, memakai warna & font dari [design.md](design.md)).
   - Draf caption + hashtag relevan.
3. **Naskah Spoken (Humanizer):**
   - Gaya percakapan santai (`aku/kamu`), kalimat pendek-sedang, bebas klise AI, dan **tanpa em dash (`—`) atau en dash (`–`)**.
   - Target tempo **130–150 wpm** (~2.2–2.8 kata/detik) dengan distribusi kata merata per segmen (hindari segmen hook/CTA > 165 wpm).
4. **Peta Beat & Storyboard Visual:**
   - **Track A:** Beat rapat (**1 ide = 1.2–2.5 detik**, ±15–22 beat untuk video 50–60 detik) di atas **satu panggung fokus persisten** tanpa header sudut permanen (`01/05`) maupun bar progress kaku di bawah. Sisakan ruang napas `40–55%`, fokus **1 pesan visual per beat** (kartu UI skeleton bersih + stiker/badge miring menembus pinggir kartu + *depth-of-field blur* pada elemen pasif), *caption* pendek adaptif dengan efek *ghost-blur* (kata belum/sudah terucap pudar & blur ringan), serta terapkan palet warna & font dari [design.md](design.md).
   - **Track B (`video-shotcraft`):** Petakan fungsi/fitur produk ke nama kartu shot dari katalog `video-shotcraft/references/shots/` dan rencana SFX/BGM.
   - **Track C (`anything2explainer`):** Susun chapter, paragraf = 1 shot (≥120 frame), subtitle `<=16` karakter Mandarin / `<=48` karakter Latin, serta whitelist glitch/sweep.

### Output Fase 2
Simpan ke `_plans/<slug>/naskah-plan.md`.

---

## ⛔ Review Gate (Wajib Berhenti Sebelum Build)

Setelah Fase 2 selesai, agent **WAJIB berhenti** dan meminta review user terlebih dahulu. Agent tidak boleh menulis komposisi/kode video atau menjalankan render sebelum user menyetujui isi konten.

**Yang disajikan ke user untuk direview:**
1. Ringkasan temuan riset kunci (fakta, harga, batasan, sumber).
2. Track/engine yang dipakai (`HyperFrames` / `video-shotcraft` / `anything2explainer`) + alasan singkat.
3. Teks lengkap **naskah spoken** per segmen + estimasi durasi & WPM.
4. **Headline cover**, draf caption SEO, dan sudut CTA.
5. **Peta beat visual** / daftar shot card + kebutuhan footage/aset tambahan (jika ada).

**Kondisi lanjut:**
- Jika user meminta revisi → perbarui dokumen planning dan ajukan ulang bagian yang berubah.
- Jika user menyetujui (`acc`, `lanjut`, `oke build`, dll.) → lanjut otomatis menjalankan Fase 3 dan Fase 4 sampai selesai.

---

## Fase 3 — Build (Otomatis Setelah ACC)

**Tujuan:** Mengubah rencana yang disetujui menjadi proyek video yang sinkron dengan audio, memakai warna & font dari [design.md](design.md), dan bebas error.

### Jalur Eksekusi per Track

#### Track A — HyperFrames (`build-<slug>/`)
1. Setup proyek HyperFrames (`hyperframes.json`, `index.html`, `compositions/`, `scripts/`, `assets/`). Pastikan input **warna** dan **font** di [design.md](design.md) sudah terisi dari user.
2. Generate VO per segmen (`edge-tts` via `.venv\Scripts\python.exe` atau audio user) + word/sentence boundaries (`vo.json`), sesuaikan timecode ke durasi audio riil.
3. Generate `compositions/captions.html` sinkron kata (`vo.json`) memakai font & warna dari [design.md](design.md): 1 baris ringkas (4–6 kata) di posisi adaptif, kata aktif tajam (opsional pita stabilo / kotak seleksi Figma untuk CTA), sedangkan kata pasif tampil pudar + *ghost-blur* halus.
4. Bangun komposisi scene HTML/CSS/GSAP (`window.__timelines`, seekable, tanpa `Math.random()` / `Date.now()`) bergaya *editorial motion graphics* sesuai [.agents/rules/video-rules.md](.agents/rules/video-rules.md): selalu variasikan motion & *easing* antar elemen/scene (kecuali subtitle yang harus tetap konsisten), dan sesuaikan layout serta skala maskot secara adaptif (perbesar & taruh di tengah saat ruang kosong berlebih karena info sedikit; perkecil ke tepi/sudut saat info padat agar panggung utama tetap lega).
5. Mix VO jernih + bed musik rendah **tanpa SFX *whoosh* berisik di setiap potongan** (kecuali dibutuhkan penekanan khusus) menjadi `final-mix.wav` dengan loudness **-14.0 LUFS** (±0.3 LU) dan True Peak **-1.0 dBTP**.

#### Track B — `video-shotcraft` (Remotion Product Promo)
1. Ikuti `SKILL.md` dan `references/pipeline.md` (atau `template/TEMPLATE.md` untuk Ink Press) di skill `video-shotcraft`.
2. Tangkap screenshot UI asli + koordinat layout jika menampilkan aplikasi/web nyata.
3. Implementasikan shot Remotion dari demo card yang dipetakan di Planning, sinkronkan beat/SFX (`sfx-source.py`).

#### Track C — `anything2explainer` (Remotion Explainer)
1. Ikuti pipeline `anything2explainer/SKILL.md` memakai Python venv `.venv\Scripts\python.exe` (`edge-tts`, `numpy`, `pillow`, `scipy`, `soundfile`).
2. Generate narasi + `tts_build.py`, susun storyboard & shot Remotion di atas kanvas hitam (`dots` atau `stars`), terapkan aturan hold `>= 30` frame dan batas diam `<= 3` detik.

---

## Fase 4 — Render & QC (Otomatis)

**Tujuan:** Memastikan hasil visual, layout, audio, dan file MP4 siap tayang tanpa cacat teknis.

### Langkah Agent
1. **Validation Check:**
   - Track A (HyperFrames): Jalankan `npm run check` (`hyperframes check`), perbaiki semua error.
   - Track B / C (Remotion): Jalankan `npx tsc --noEmit` + skrip self-check (`selfcheck.py` / `motion_check.py` / `frame_metrics.py` untuk Track C).
2. **Visual Inspection:**
   - Track A: `npx hyperframes snapshot --at <detik-kunci>` dan inspeksi PNG untuk memastikan layout proporsional, kontras warna dari [design.md](design.md) terbaca jelas, dan tidak ada elemen tumpang tindih / terpotong.
   - Track B / C: `npx remotion still` pada frame kunci + review visual.
3. **Render Final:** Render MP4 ke `hasil/<slug>.mp4` (untuk Remotion di Windows dengan RAM terbatas, gunakan `--concurrency=1` agar stabil).
4. **Verifikasi File Akhir:** Cek `ffprobe` & loudness (`-14 LUFS` untuk Shorts/Reels), lalu laporkan lokasi file hasil dan ringkasan QC ke user.

---

## Cara Memakai Workflow Ini

Cukup kirim pesan seperti:
- *"Riset dan buatkan video soal [topik / produk / link / rilis berita]."*
- *"Pakai video-shotcraft untuk promo web/aplikasi [URL/path]."*
- *"Pakai anything2explainer buat bahas [topik] durasi 3 menit."*

Agent akan otomatis menjalankan **Riset → Planning**, lalu berhenti di **Review Gate** sebelum masuk ke **Build → Render**.
