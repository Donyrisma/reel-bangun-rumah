# CATATAN PRODUKSI — Reel "Cara Membangun Rumah: 10 Tahap"
Kanal: Semua Tentang Dunia · dibuat 2026-12-12 · mesin: skill **motion-format v3.0.0** (`scripts/mf.py`)

## 1. Spesifikasi render (terverifikasi dari file final)
| Item | Nilai |
|---|---|
| File | `short-bangun-rumah.mp4` · 6.602.737 byte (6,3 MiB) |
| Ukuran gambar | 1080×1920 (9:16) |
| Frame rate | 24 fps · 1398 frame |
| Durasi | 58,26 detik |
| Video | H.264 High, yuv420p, faststart, CRF 26 + maxrate 950 kbps (±1,13 Mbps) |
| Audio | AAC-LC 44,1 kHz stereo 128 kbps |
| Loudness | **-13,2 LUFS** integrated, true peak **-1,1 dBTP**, LRA 3,4 (target -13 LUFS tercapai) |
| Engine render | Chromium 156 headless (`/usr/bin/chromium`, flags `--no-sandbox --disable-dev-shm-usage`) + ffmpeg 5.1.9 — bukan Chrome asli, semua jalan di sandbox |

Render 2 tahap: `mf.py render` (1398 frame screenshot, CRF 23, master 10,1 MB) → remux hemat CRF 26 + loudnorm 2-pass ke -13 LUFS → 6,3 MB. SSIM hasil hemat vs master = **0,996** (visual sama, file jauh lebih kecil).

## 2. Elemen & brand
- Palet: oranye `#FF7A00`, kuning `#FFD400`, tinta `#16243C`, latar langit `#E9F2FA` → flat 2D, satu "dunia" berkesinambungan dengan kamera bergerak (bukan slide ganti gambar).
- Watermark **"Semua Tentang Dunia"** di tengah layar (y 914–945 px), putih 62% + outline gelap 1,35 px, tanpa kotak gelap.
- Font lokal (woff2) Archivo Black + Plus Jakarta Sans 800, diunduh lalu disematkan lewat `@font-face` supaya konsisten tanpa internet.
- Struktur wajib: HOOK VO 0,28–5,8 dtk ("Rumah nggak jadi semalam…") → CTA **FOLLOW** di tengah 27,5–30,9 dtk (kartu + tombol FOLLOW→FOLLOWING) → CTA **KOMENTAR** di akhir 52,0–58,2 dtk (+ 3 contoh komentar + panah ke bawah).

## 3. Audio
- VO: **edge-tts `id-ID-ArdiNeural`, rate +15%** — 13 klip, total bicara 53,06 dtk, jeda antar klip 0,20–0,55 dtk, dipotong silence (ffmpeg, n=-38 dB).
- Subtitle karaoke per kata: `mf.py kata` → `kata.js` (104 kata, estimasi waktu dari durasi tiap klip, akurasi ±0,15 dtk), digaya `polos` putih + aksen kuning, 3 kata per frasa, y 0,795.
- SFX: **42 kejadian** dari aset skill (whoosh transisi, pop per tahap, counter angka, dentum, riser CTA, toggle follow, notif, shutter, logo sting, dll).
- Musik: paket skill hanya berisi SFX (tidak ada bed musik), jadi musik digubah sendiri dengan numpy (100 BPM, progresi C–G–Am–F, arpeggio + kick/hat/bass, 58,6 dtk) lalu di-duck otomatis saat VO (volume dasar 0,17).

## 4. Sumber data (kejujuran angka)
- **PBG menggantikan IMB** → PP No. 16 Tahun 2021; pengajuan lewat SIMBG (dicek 2026-12-12: tokban.com, legalitas.org, dpmptsp.solselkab.go.id, legalmp.id, retrokonsultan.com).
- **Urutan tahapan** → denahku.com (Fase 0–9: desain/RAB/PBG → lahan & bouwplank → galian + sloof → kolom + dinding + ring balk → rangka + genteng → MEP sebelum plester/lantai → plester & acian (kering 2–4 minggu sebelum cat) → lantai keramik → cat/kanopi-plafon/sanitari → pagar/carport/drainase/PLN-PDAM → serah terima), didukung didijaya.id, btnproperti.co.id, bangunrumahindonesia.com, konstruksituntas.com, migunanisuksesmakmur.com.
- **Angka yang dipakai di video: "bisa tiga sampai lima bulan"** (dan chip `±3–5 bulan`) → intisumberbajasakti.com dan jasakontraktorrumah.co.id (3–5 bulan untuk rumah 1 lantai tipe 36/45). Pembanding: mastertukang.co.id 4–6 bulan, dealinarchitect.com 2–4 bulan. Ini kisaran rumah 1 lantai sederhana dengan asumsi tidak ada hambatan bahan/cuaca — bukan jaminan.
- **Angka yang sengaja DIBUANG:** kisaran biaya (rupiah per m² maupun total). Selisih antar sumber dan antar daerah terlalu besar, dan tidak ada sumber resmi yang bisa dipertanggungjawabkan untuk 2026 → tidak disebut sama sekali, fokus ke urutan tahapan. Angka "tipe 36" hanya dipakai sebagai pengikat konteks durasi, bukan klaim harga.
- Catatan kecil: halaman mastertukang.co.id tidak bisa dibaca utuh (hanya metadata), angkanya diambil dari snippet pencarian — karena itu dipakai sebagai pembanding, bukan angka utama di video.

## 5. Audit kualitas (tanpa model vision, jadi numerik)
- **Geometri layout, 42 titik waktu:** 0 teks terpotong, 0 elemen keluar dari area aman (x 58–1022, y 196–1660), 0 tabrakan watermark dengan judul/chip/catatan/CTA/kartu akhir/subtitle aktif, 0 error JavaScript, tumpukan transform canvas seimbang di semua titik.
- **Objek dikenali:** sampling piksel kanvas di titik dunia kunci membuktikan material muncul sesuai tahap — dinding bata RGB ≈ (212,143,99) saat tahap 4–5 → plester/acian ≈ (238,242,245) tahap 8 → cat krem ≈ (252,212,177) tahap 10; genteng ≈ (222,108,63) dari 33 dtk; pintu oranye ≈ (224,122,42) dari 45 dtk; lantai keramik ≈ (203,213,223) dari 45 dtk.
- **Benar-benar bergerak:** 146 selisih frame di 3 jendela waktu (10–12 dtk, 27–29 dtk, 50–52 dtk): rata-rata 1,76, minimum 0,14, **0 frame diam** → bukan slideshow.
- **Sinkron audio:** suara pertama muncul 0,40 dtk (sesuai klip VO ke-1 di 0,28 dtk), jeda 5,67–6,00 dtk = jeda antar klip sebelum tahap 1.
- **Keterbatasan:** aku tidak bisa "melihat" gambar di sesi ini, jadi audit dilakukan lewat geometri DOM + sampling piksel + diff frame. `contact-sheet.jpg` (16 frame berlabel waktu) dan `poster.jpg` disertakan supaya Dony cek mata: kalau ada bentuk/proporsi yang aneh, tinggal sebut frame-nya dan aku perbaiki.
- Air hujan/cuaca, mutu beton, dan kedalaman pondasi sengaja tidak dirinci (butuh insinyur dan kondisi tanah setempat); video hanya urutan kerja umum.

## 6. Isi teknis proyek (kalau mau diedit lagi)
`/workspace/reel/bangun-rumah/` — `scene.html` (689 baris, semua animasi deterministik dari waktu `t`, tanpa CSS animation supaya headless render presisi), `kata.js`, `naskah.md`, `assets/audio/vo-01..13.mp3`, `assets/audio/musik-bed.mp3`, `assets/sfx/*` (42 mp3), `assets/fonts/*.woff2`.
Perintah: `CHROME=/workspace/bin/chrome-wrap MF_PORT=9444 python3 <skill>/scripts/mf.py render bangun-rumah --fps 24 --crf 23` lalu remux CRF 26 + loudnorm -13.
