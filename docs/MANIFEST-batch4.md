# MANIFEST — Berbagi Skill AI, seri ECC Batch 4 (FASE 1: stills + naskah)

Naskah: `SCRIPT-batch4.md` (120 kata, ~64,86 detik @1,85 kata/detik, suara
m27 speed 100 BELUM DIKUNCI). Stills: 10 file PNG 1920×1080, kode PIL saja
(builder: `~/workspace/narator-ai-edukasi/tmp/ecc-10skill-4/build_stills.py`),
0 video digenerate, 0 video dirender. Karakter eratestnet: crop sheet yang
sama seperti Batch 1/2/3 (berkerudung, satu mata merah terlihat) di jendela
kanan bawah tiap still. Verifikasi programatik: subtitle 10/10 sama kata
per kata dengan baris Teks naskah; panel contoh/output 10/10 ada di Bagian
Kedua naskah; nama file 10/10 = `NN-nama-folder.png`; ukuran 10/10
1920×1080; tanpa "$", tanpa "TERMINAL", tanpa nama narator lama di string
yang digambar (ketiganya hanya muncul di docstring builder warisan Batch 3).
QC visual: tiap still dibuka dan dibaca sebagai gambar; 1 putaran perbaikan
(5 cacat) lalu periksa ulang semua yang diperbaiki — LOLOS.

| # | Still | Skill | Gaya | QC |
|---|---|---|---|---|
| 1 | 01-backend-patterns.png | backend-patterns | Steampunk Brass | LOLOS. Tiga roda gigi CTRL SVC REPO + panah pipa, catatan N tambah satu. Minor tersisa: cincin roda latar lewat di belakang judul "01" dan caption — terbaca, dibiarkan sebagai tekstur kuningan. |
| 2 | 02-frontend-patterns.png | frontend-patterns | Stained Glass | LOLOS. Empat panel kaca sama lebar (Header/Kartu/Tombol/Daftar). Perbaikan: kotak latar acak dihapus (menutupi header, judul, tracker, dan memotong panel Daftar); panel Daftar dilebarkan 160→280. |
| 3 | 03-fastapi-patterns.png | fastapi-patterns | Art Deco | LOLOS. Gerbang deco emas, kotak Pydantic v2, AUTH dan ASYNC. Minor tersisa: lengkung deco bawah menyentuh tepi atas kartu konten — terbaca, dibiarkan. |
| 4 | 04-postgres-patterns.png | postgres-patterns | Metro Map | LOLOS. Tiga jalur metro + garis putus-putus INDEX memotong jalur, kotak "INDEX = jalan pintas". Perbaikan: dua garis latar horizontal dihapus (menabrak judul dan subjudul). |
| 5 | 05-redis-patterns.png | redis-patterns | Glitch Art | LOLOS. HIT geser RGB, kotak product:123 TTL 300 detik, KUNCI/ANTRE/PUB-SUB. Perbaikan: batang glitch dibatasi ke zona adegan y 230–740 (sebelumnya menabrak judul, subtitle, dan kartu konten). Minor tersisa: satu batang pink menyentuh tepi atas huruf HIT — dibiarkan, bagian dari gaya glitch. |
| 6 | 06-tdd-workflow.png | tdd-workflow | Mid-Century Poster | LOLOS. Tiga lingkaran MERAH → HIJAU → RAPIKAN + meter cakupan 80%+. Perbaikan: segitiga atom acak dan elips hijau kiri bawah dihapus (menabrak caption dan tracker). |
| 7 | 07-browser-qa.png | browser-qa | Galaxy Space | LOLOS. Tiga planet HP/TABLET/DESKTOP + stempel SHIP kuning. Tanpa perbaikan. Minor tersisa: bintang kecil lewat di atas huruf judul — dibiarkan. |
| 8 | 08-deployment-patterns.png | deployment-patterns | Vintage Newspaper | LOLOS. Headline CANARY LOLOS, tiga kolom BUILD/TEST/DEPLOY terisi centang, catatan rollback siap. Tanpa perbaikan. |
| 9 | 09-github-ops.png | github-ops | Papercut Shadow | LOLOS. Tiga kartu kertas ISSUE #42 / PR #17 / RILIS v1.2 di atas bukit kertas. Minor tersisa: garis penghubung kartu ke caption berupa potongan diagonal pendek — dibiarkan, panah "PR lolos → rilis" sudah menyampaikan alur. |
| 10 | 10-benchmark.png | benchmark | Deep Sea | LOLOS. Batang LCP SEBELUM 2,4 detik vs SESUDAH 1,2 detik + label −50%, stopwatch 1,2s. Perbaikan: sinar cahaya latar dihapus (menabrak header/judul/tracker); lingkaran stopwatch diperbesar dan font 44→32 ("1,2s" meluber); label −50% ganda dihapus jadi satu. |

## Yang TIDAK dilakukan (sesuai brief)

- Tidak ada video yang dirender (FASE 1 berhenti di stills + naskah).
- Tidak ada file Batch 1 / Batch 2 / Batch 3 / batch lama yang disentuh.
- Tidak ada upload/publish ke mana pun, tidak ada push GitHub.

## Skill yang dipakai (baru, terverifikasi di ~/workspace/ecc/skills/)

backend-patterns, frontend-patterns, fastapi-patterns, postgres-patterns,
redis-patterns, tdd-workflow, browser-qa, deployment-patterns, github-ops,
benchmark. Tidak satu pun dari 30 skill Batch 1/2/3 atau 57 skill seri lama.
10 gaya juga baru semua (bukan 20 gaya Batch 1/2/3).
