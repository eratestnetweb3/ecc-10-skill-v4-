# LAPORAN QC FASE 2 — eratestnet "10 Skill ECC, Batch 4" (SERI BARU)

**File yang di-QC:** `~/workspace/narator-ai-edukasi/out/eratestnet-ecc-10-skill-4-v1.mp4`
**Tim:** TIM QC INDEPENDEN FASE 2 | **Tanggal:** 2026-12-08 ~15:39–16:00 WIB
**Work dir QC:** `~/workspace/narator-ai-edukasi/tmp/ecc-10skill-4/qc-final/`
**Naskah acuan:** `seri-skill-ai/script/naskah-ecc-10-skill-4.txt` (120 kata, 12 beat B0–B11)
**Klaim yang dicek:** `tmp/ecc-10skill-4/BUILD-ASSEMBLY-ECC4.md`,
`tmp/ecc-10skill-4/audio/BUILD-AUDIO-ECC4.md`,
`tmp/ecc-10skill-4/anim/ANIM-NOTES-ECC4-SEG01-05.md`,
`tmp/ecc-10skill-4/anim/ANIM-NOTES-ECC4-SEG06-10.md`
(semua dibaca sebagai klaim yang harus diverifikasi ulang, bukan sebagai hasil QC)

## VERDICT: LOLOS DENGAN CATATAN

**0 cacat blocking.** Semua klaim assembly/audio/animasi yang bisa diukur dari file
final terkonfirmasi. Minor teratas Batch 3 (ekor seg04 nyaris-diam 0,625 dtk longgar /
0,29 dtk ketat akibat `tpad`) **TIDAK terulang** — klaim "tidak ada tpad sama sekali"
terverifikasi: ekor seg04 dan seg06 hidup. Minor baru teratas batch ini adalah efek
samping dari perbaikan itu sendiri: trim ekor memotong fade-in caption di seg04
(tidak pernah terbaca) dan seg05 (hanya ~1/3 kecerahan) — lihat MD-01/MD-02.
Tidak ada yang perlu di-render ulang; perbaikan (bila diminta user) hanya menggeser
awal fade caption lebih awal di builder seg04/seg05, bukan re-render penuh.

## 1. Spesifikasi (diukur sendiri dari file final)

| Item | Klaim | Hasil ukur QC | Status |
|---|---|---|---|
| MD5 | `2cf7206e9b4698e07ababe4e2de11f62` | `2cf7206e9b4698e07ababe4e2de11f62` | ✅ cocok |
| Ukuran | 6.734.947 byte | 6.734.947 byte | ✅ cocok |
| Durasi | 64,958333 dtk | 64,958333 dtk (video) / 64,958000 dtk (audio) | ✅ cocok |
| Frame | 1559 | 1559 (`ffprobe -count_frames`) | ✅ cocok |
| Resolusi / fps | 1920×1080, 24 fps | 1920×1080 (coded 1920×1088), r_frame_rate 24/1 | ✅ cocok |
| Video codec | H.264 | h264, 632.686 kbps | ✅ cocok |
| Audio | AAC 48 kHz stereo 192 kbps | aac, 48000 Hz, 2 ch, 191.161 kbps | ✅ cocok |
| Decode penuh | exit 0 | `ffmpeg -i file -f null -` exit 0, tanpa error | ✅ cocok |
| faststart | moov 32 < mdat 44957 | ftyp 0 (32) → moov 32 (44917) → free 44949 → mdat 44957 | ✅ cocok |
| Frame hitam | 0 | `blackdetect=d=0.04:pix_th=0.10` seluruh file: **0** | ✅ cocok |
| Luma batas segmen | semua terang | frame 129/130 … 1442/1443, 1558: YAVG 43,49–204,77; terendah f658 = 43,49 (latar gelap Glitch Art, bukan hitam); f1558 = 177,61 | ✅ cocok |

## 2. Frame beku & run nyaris-diam (seluruh file, 1558 pasangan)

Skrip: `qc-final/frame_diff_ecc4.py` (decode streaming rawvideo rgb24, MD5 per frame
+ mean |diff| grayscale full-res). Hasil: `qc-final/frame_diff_ecc4.json`.

| Item | Hasil |
|---|---|
| Pasangan frame identik bit-eksak | **0 dari 1558** (MD5 frame semua berbeda) |
| Mean \|diff\| min / mean / max | 0,00005 / 1,23453 / 152,85 |
| Pasangan diff terkecil | f764→765 (seg05) = 0,00005 — 1 pasangan di titik balik idle, bukan beku (MD-04) |
| Run nyaris-diam terpanjang, longgar <0,10 | **0,417 dtk** (10 pasangan) — seg01 f233–243, seg02 f369–379, seg03 f403–413, seg04 f540–550, seg05 f761–771, seg08 f1120–1130, seg10 f1336–1346 |
| Run nyaris-diam terpanjang, ketat <0,02 | **0,208 dtk** (5 pasangan) — seg05 f766–771, seg08 f1125–1130 |
| Ekor seg04 (12 pasangan terakhir, f646–657) | min 0,02044 / mean 0,32832 / 0 pasangan 0-diff — **HIDUP** ✅ |
| Ekor seg06 (12 pasangan terakhir, f905–916) | min 0,00571 / mean 0,25345 / 0 pasangan 0-diff — **HIDUP** ✅ |
| Ekor semua segmen (tail-12) | min 0,00540–0,26064 / mean 0,19365–0,53864 / 0 pasangan 0-diff di semua 12 segmen ✅ |
| Mean diff per segmen | hook 0,215 / seg01 0,180 / seg02 0,252 / seg03 0,104 / seg04 0,227 / seg05 1,279 / seg06 0,237 / seg07 0,522 / seg08 0,140 / seg09 0,271 / seg10 0,177 / closing 0,423 |

Kesimpulan: tidak ada frame beku; tidak ada run nyaris-diam di ekor segmen mana pun;
run terpanjang 0,417 dtk longgar ada di tengah/awal segmen, lebih pendek dari minor
teratas Batch 3 (0,625 dtk longgar di ekor seg04).

## 3. Gerakan — dua segmen wajib paling demonstratif

- **seg04 postgres-patterns (Metro Map):** f548 (awal, t=22,83 dtk) jalur MERAH baru
  digambar sebagian; f612 (tengah, t=25,50 dtk) tiga jalur lengkap, kereta Q merah dan
  biru sedang berjalan, diagonal INDEX baru digambar sebagian; **f642 (t=26,75 dtk)
  kereta Q HIJAU SUDAH TIBA di stasiun akhir hijau lewat diagonal INDEX, sementara
  kereta merah dan biru masih di perjalanan** — "sampai lebih cepat" terbukti visual,
  bukan hanya teks; kotak "INDEX = jalan pintas" tampil; tag "CEPAT ✓" mulai pop.
  f656 (ekor segmen) ketiga kereta di ujung, "CEPAT ✓" hijau penuh.
- **seg06 tdd-workflow (Mid-Century Poster):** f792 (awal segmen, t=33,00 dtk) hanya
  lingkaran MERAH yang sudah pop (sesuai urutan animasi); **f850 (tengah, t=35,42 dtk)
  tiga lingkaran MERAH→HIJAU→RAPIKAN lengkap dengan panah + titik mengalir, meter
  CAKUPAN sedang naik di 58%+**; **f890 (t=37,08 dtk) meter mencapai 80%+**,
  caption mulai fade-in. Gerakan sesuai naskah di frame tengah, bukan hanya frame akhir.

## 4. Frame kunci dilihat langsung sebagai gambar

| Frame | Waktu | Yang dicek | Hasil |
|---|---|---|---|
| hook f036 | 1,50 dtk | Judul, tracker, karakter, subtitle | "10 Skill ECC, Batch 4" lengkap; tracker 0/10 (sorotan biru berjalan di node 6–8 = highlight bergerak, bukan progres); karakter berkerudung SATU mata merah terlihat; subtitle B0 verbatim |
| hook f072 | 3,00 dtk | Subtitle | "Halo, saya eratestnet. / Sepuluh skill ECC baru, siap kamu coba." — verbatim, bilah gelap + teks putih terbaca |
| seg04 f548/f612/f642/f656 | 22,83–27,33 dtk | Kereta INDEX, tracker, subtitle | Lihat §3; tracker 1–3 centang, 4 aktif, 4/10; subtitle B4 verbatim; karakter satu mata merah |
| seg05 f727 | 30,29 dtk | Glitch, kotak cache | Kata HIT mengunci (geser RGB), kotak "product:123 • TTL 300 detik" stabil; batang glitch menyentuh tepi kotak (MD-09) |
| seg06 f792/f850/f890 | 33,00–37,08 dtk | Lingkaran, meter | Lihat §3; tracker 1–5 centang, 6 aktif, 6/10; subtitle B6 verbatim |
| seg10 f1392 | 58,00 dtk | Batang, stopwatch, bendera | Batang SEBELUM 2,4 dtk / SESUDAH 1,2 dtk, "−50%", stopwatch "1,2s", bendera REGRESI terlihat (memudar); subtitle B10 verbatim; tracker 10/10 |
| closing f1500 | 62,50 dtk | Rekap | 10 ubin + 7/10 centang (masih berjalan, sesuai animasi 0,30 dtk/centang); subtitle B11 verbatim |
| closing f1558 | 64,92 dtk | Akhir video | **10/10 lengkap**, CTA "Tulis di komentar, mana favoritmu?" + garis bawah hijau; bilah subtitle sudah kosong (B11 berakhir 64,85 dtk — benar); karakter satu mata merah |

Tidak ada teks terpotong/bertabrakan di semua frame yang dilihat. Tidak ada "$",
"TERMINAL", atau nama narator lama — grep atas `subs_ecc4.ass`: 0 temuan; tidak ada
di frame mana pun yang dilihat.

## 5. Subtitle (bilah + timing)

- Bilah bawah gelap + teks putih, diukur dari PNG frame (zona y 960–1080 vs y 800–960):
  t=3,0 dtk mean bilah 24,4 vs atas 217,3, piksel putih 9.741;
  t=33,0 dtk mean 24,1 vs 207,8, piksel putih 9.384;
  t=58,0 dtk mean 26,5 vs 59,1 (latar gelap Deep Sea), piksel putih 12.224.
  Terbaca di ketiga titik. ✅
- 12 event ASS, teks verbatim dari naskah (dicek baris per baris vs 12 baris `Teks:`),
  1 baris per kalimat, 2 baris per beat. ✅
- Timing subtitle vs narasi (ASS vs `timeline.json` v2): selisih start/end **±0,000–0,005 dtk**
  di semua 12 beat (mis. B0 0,25–5,31 sama persis; B11 60,13–64,85 vs beat 60,125–64,845). ✅

## 6. Audio (diukur ulang dari mp4 final)

- **ASR full-file** (faster-whisper `base`, lang=id, via
  `tmp/10skill-berikutnya-4/venv-fw/bin/python`; audio diekstrak dari mp4 ke wav 16k
  mono karena `av.open` di venv ini rusak untuk file — skrip `qc-final/asr_final_mp4.py`,
  hasil `qc-final/asr_final_mp4.json`): 38 segmen, durasi 64,96 dtk.
- **ASR per-beat** (jendela `timeline.json` v2, metode yang sama dengan tim audio —
  skrip `qc-final/asr_beats_final_mp4.py`, hasil
  `qc-final/asr_beats_final_mp4.json`): **12/12 beat hadir, kata pertama 12/12 onset
  0,00 dtk relatif beat.** B0 "Halo," onset 0,00 (terkonfirmasi di ASR per-beat;
  pada ASR full-file kata "Halo" ada di segmen 0,00–1,96 dtk).
- Perbandingan vs `asr_mix.json` tim audio (dari `audio_mix.wav`): 5/12 beat
  **identik kata-per-kata** (B2, B3, B4, B5, B8); 7 beat berbeda hanya pada
  variansi ejaan ASR (B0 "Eratess" vs "Eras"; B1 "kontroller" vs
  "controller"; B6/B7/B9/B10/B11 tanda baca/kapitalisasi, "sesuda" vs "sesudah") —
  kelas variansi yang sama, bukan kata hilang.
- **Loudness (dari mp4):** loudnorm input_i **−15,24 LUFS**, input_tp **−2,14 dBTP**,
  input_lra 3,00 LU; ebur128 I **−15,2 LUFS**, LRA 2,8 LU, TP **−2,1 dBTP**.
  Dalam pita −16±1 LUFS; TP ≤ −2 dBTP (target) dan ≤ −1,5 dBTP (batas QC). ✅
- **Clipping:** volumedetect max_volume −2,5 dB (peak ≈ 0,75) → **0 sampel ≥ 0,99,
  0 clipping**. ✅

## 7. Batch 1/2/3 tidak tersentuh (MD5 diukur ulang)

| File | MD5 yang diharapkan | MD5 diukur QC |
|---|---|---|
| `eratestnet-ecc-10-skill-v1.mp4` | `4830083e8d4f8c60d369cc300dc094c4` | `4830083e8d4f8c60d369cc300dc094c4` ✅ |
| `eratestnet-ecc-10-skill-2-v1.mp4` | `6d2999aa13de27cd87699f888d9399fe` | `6d2999aa13de27cd87699f888d9399fe` ✅ |
| `eratestnet-ecc-10-skill-3-v1.mp4` | `cff911b537972ca0515e3491ef1bbdc7` | `cff911b537972ca0515e3491ef1bbdc7` ✅ |

## 8. Daftar minor (MD-01 dst)

- **MD-01 — Caption seg04 tidak pernah terbaca di video final (t=22,21–27,42 dtk).**
  Caption "kereta query lewat jalur indeks, sampai lebih cepat" fade-in 5,02–5,48 dtk
  di klip 140 fr, tetapi assembly memotong seg04 ke NEED 125 fr (5,208 dtk, trim 15 fr
  — potongan ekor terbesar kedua) sehingga fade terpotong di ~41%. Bukti: zona caption
  frame terakhir segmen (f656) mean 240,3, **0 piksel gelap (<120)**, min 167 —
  praktis tak terlihat; bandingkan frame akhir klip sumber (f139): 3.165 piksel gelap,
  min 28, terbaca penuh. Kosmetik (isinya redundan dengan kartu konten + subtitle),
  tapi ini cacat paling terlihat di batch ini.
- **MD-02 — Caption seg05 berakhir di ~1/3 kecerahan penuh (t=27,42–32,71 dtk).**
  Fade yang sama (5,02–5,48 dtk) vs NEED 127 fr (5,292 dtk, trim 13 fr).
  Bukti: zona caption f784 piksel terang (>150) 1.203 vs 3.748 di klip sumber f139,
  max 167 vs 255 — terbaca tapi redup abu-abu. Kosmetik.
- **MD-03 — Run nyaris-diam terpanjang 0,417 dtk (longgar <0,10).** 10 pasangan
  berurutan di seg01 f233–243, seg02 f369–379, seg03 f403–413, seg04 f540–550,
  seg05 f761–771, seg08 f1120–1130, seg10 f1336–1346; ketat (<0,02) maks 0,208 dtk
  (seg05 f766–771, seg08 f1125–1130). Bukan di ekor segmen; lebih pendek dari minor
  teratas Batch 3 (0,625 dtk). Kosmetik.
- **MD-04 — Pasangan diff minimum 0,00005 (seg05 f764→765).** Satu pasangan di titik
  balik idle (bob + denyut di puncak); diff > 0, bukan beku. Kosmetik.
- **MD-05 — seg08 paling pelan di batch ini.** Mean diff 0,140 (terendah), min 0,00333
  (f091→092, ujung fade garis bawah rollback); 0 pasangan beku. Sesuai catatan animasi;
  gerakan tetap sesuai naskah (kolom terisi centang berurutan). Kosmetik.
- **MD-06 — Centang closing menutupi sebagian motif 3 ubin.** "CTRL" (Steampunk Brass),
  "HIT" (Glitch Art), "−50%" (Deep Sea) tertutup sebagian oleh centang hijau
  (terlihat f1500 dan f1558). Desain template yang sama seperti Batch 2/3; label nama
  gaya + nama skill di bawah ubin tetap terbaca penuh. Kosmetik.
- **MD-07 — Bendera REGRESI seg10 hanya tampil sementara.** Muncul ~f84–92 klip,
  ditarik kembali f112–124 supaya frame akhir = still; di frame akhir tidak ada.
  Terlihat jelas di tengah segmen (f1392, t=58,00 dtk — teks merah gelap di atas laut
  gelap, kontras rendah saat memudar). Kompromi disengaja, bukan kelalaian. Kosmetik.
- **MD-08 — Stopwatch seg10 kosong ~10 frame.** Lingkaran pop f60–72 klip, teks "1,2s"
  baru fade f70–80 — di antaranya lingkaran kosong sesaat. Transien. Kosmetik.
- **MD-09 — Batang glitch seg05 menyentuh tepi kotak cache di tengah klip.**
  Terverifikasi f727 (t=30,29 dtk): batang abu-abu di tepi kiri kotak
  "product:123 • TTL 300 detik" (493 piksel glitch terang di zona tepi kiri kotak).
  Transien, hilang di p 0,60; kotak bersih di frame akhir. Kosmetik.
- **MD-10 — Artefak ejaan ASR (kelas yang sama seperti Batch 1–3).** ASR mp4-ku
  mereproduksi pola yang sama dengan ASR mix tim audio: "Pisah→Pisa",
  "tepat→Stepat", "Enam→Anam", "qa→Ka", "rilis→Release", "Triase→Triasi",
  "ECC→isti-sih", "Pydantic→Pidantik", "cache→cash", "state→stay terapi".
  Semuanya sudah dibuktikan tim audio dengan probe minimal-pair P1–P18 (bukan asumsi);
  tidak ada kata yang hilang di 12/12 beat. B8 "Delapan" tergabung ke slot "Deployment"
  pada ASR jendela-mix (identik dengan `asr_mix.json` tim audio); bukti kata hadir ada
  di word-timestamps beat terisolasi tim audio ("8." 0,00–0,40 + "Deployment" 0,88–1,36).
  Kosmetik / artefak pengukuran.
- **MD-11 — Outro mepet, durasi mepet batas.** Kata terakhir B11 ("favoritmu?")
  berakhir 64,845 dtk; video berakhir 64,958 dtk — outro hanya 0,113 dtk, dan total
  hanya 0,042 dtk di bawah batas 65 dtk (sama seperti Batch 3). Dalam batas, tapi
  tidak ada ruang sisa. Catatan, bukan cacat.
- **MD-12 — Langkah 1-frame di frame akhir tiap klip.** Idle (bob karakter ±2 px,
  denyut tracker, orbit, gelembung, sapuan) berhenti mendadak di frame terakhir demi
  frame akhir pixel-exact dengan still. Desain disengaja warisan Batch 3; hanya
  terlihat bila dua frame terakhir dibandingkan berdampingan. Kosmetik.

**Bukan cacat (dicatat supaya tidak disalahartikan):** sorotan biru tracker di hook
(node 6–8 terisi biru di f036, node 1–4 di f072) adalah highlight yang berjalan
(1 putaran / 2,4 dtk), bukan progres — penghitung "0 / 10" benar. Bilah subtitle
kosong di f656 (t=27,33 dtk) benar: jeda 0,099 dtk antara B4 (berakhir 27,318) dan
B5 (mulai 27,417). Tracker closing 7/10 di f1500 benar: centang muncul 1 per 0,30 dtk,
lengkap 10/10 di frame akhir f1558.

## 9. Yang TIDAK DAPAT DIVERIFIKASI

- **Lip-sync fonem — TIDAK DAPAT DIVERIFIKASI (dan tidak diklaim lolos).** Karakter
  eratestnet adalah gambar prosedural yang tidak berbicara dengan mulut bergerak;
  tidak ada fonem yang bisa diukur dari file ini. Yang terverifikasi hanyalah
  keselarasan subtitle vs jendela beat (±0,005 dtk) dan kehadiran kata pertama
  12/12 onset 0,00 dtk.
- **Kebenaran ucapan di bawah ambang beda ASR — TIDAK DAPAT DIVERIFIKASI dari file
  final saja.** Pasangan "pisah/pisa", "tepat/stepat", "enam/anam", "rilis/release",
  "triase/teriasa" tidak bisa dibedakan oleh faster-whisper `base` dari ucapan m27;
  bukti yang ada adalah probe TTS ulang P1–P18 tim audio atas render yang sama
  (hasilnya konsisten dengan ASR mp4-ku). Bukan bukti dari file final itu sendiri.
- **Posisi pop SFX terhadap onset kata pertama — TIDAK DIUKUR dalam QC ini.**
  Tim audio mengukurnya dari stem SFX (puncak pop 0,094–0,100 dtk sebelum onset tiap
  beat); dari mp4, yang terverifikasi hanyalah kata pertama 12/12 hadir penuh tanpa
  gangguan terdeteksi di ASR.
- **Kesesuaian warna/palet per gaya dengan still FASE 1 yang disetujui user** —
  hanya dicek visual pada frame sampel (12 frame); bukan perbandingan piksel
  menyeluruh tiap segmen terhadap still (klaim pixel-exact frame akhir adalah klaim
  tim animasi atas PNG sumber, bukan atas decode mp4 yang lossy).

## 10. Satu kalimat kejujuran

Kekurangan terbesar video ini: perbaikan "tanpa tpad" berhasil membuat semua ekor
segmen hidup (minor teratas Batch 3 tidak terulang), tetapi trim ekor yang sama
justru memotong fade-in caption di dua segmen yang paling banyak dipotong — caption
penjelas seg04 tidak pernah terbaca sama sekali di video final, dan caption seg05
hanya mencapai sepertiga kecerahan — jadi pelajaran batch ini bukan lagi soal ekor
yang diam, melainkan soal ekor yang dipotong terlalu agresif untuk elemen yang
fade-in di detik-detik terakhir klip.

## 11. File bukti QC (di `tmp/ecc-10skill-4/qc-final/`)

- `LAPORAN-QC-ECC4.md` — laporan ini
- `frame_diff_ecc4.py` + `frame_diff_ecc4.json` — diff frame full-res 1558 pasangan,
  run nyaris-diam, luma batas segmen
- `asr_final_mp4.py` + `asr_final_mp4.json` — ASR full-file dari audio mp4
- `asr_beats_final_mp4.py` + `asr_beats_final_mp4.json` +
  `asr_beats_final_mp4_words.json` — ASR per-beat 12/12 dari audio mp4
- `audio_final_16k.wav` — audio hasil ekstrak mp4 (untuk ASR; `av.open` venv-fw
  rusak untuk file, dilewati dengan array numpy seperti metode tim audio)
- `loudnorm_qc.txt`, `ebur128_qc.txt`, `volumedetect_qc.txt` — bukti ukur loudness/TP/clipping
- `frames/` — 14 PNG bukti: `hook_f036`, `t3s_f072`, `seg04_early_f548`,
  `seg04_mid_f612`, `seg04_arrive_f642`, `seg04_tail_f656`, `seg04_src_f139`,
  `t33s_f792`, `seg06_mid_f850`, `seg06_late_f890`, `seg05_mid_f727`,
  `seg05_tail_f784`, `seg05_src_f139`, `t58s_f1392`, `closing_f1500`, `last_f1558`

Tidak ada file yang di-render/di-rakit ulang, tidak ada upload/publish, tidak ada push
GitHub, tidak ada file batch lain yang disentuh.
