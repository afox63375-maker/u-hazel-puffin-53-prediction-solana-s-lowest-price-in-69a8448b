# Progress — u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b

Kompetisi: "Prediction: Solana's Lowest Price in the Next 24 Hours" (FREE, $2 total: $1 / $0.60 / $0.40).
Deadline/final: 2026-12-09T14:10:00Z (21:10 WIB 9 Des 2026). Opening: 2026-12-08T14:10:04Z.
Rute: BUNDLE (repo_url + commit + bundle transkrip). Judge: z-ai/glm-5.3-flash, pairwise, blind rounds.

## Kit
- Kit SUDAH diunduh parent; TIDAK diunduh ulang. Verifikasi kit.json: 8 file, sha256 SEMUA COCOK, tidak ada mismatch.
- RULES.txt + competition.yaml dibaca SELURUHNYA sebelum menulis apa pun.

## Desain baris entri
Baris final (90 karakter, 92 byte):

> SOL bottoms at $56.49 — support fails its third test and sellers flush to the weekend low.

Alasan pemilihan angka:
- Data harga nyata 9 Des 2026 ~09:28 UTC (multi-sumber): SOL ~$60,30–60,58; range 24 jam $58,54–61,14; low 8 Des $58,58 (close $59,70); low 7 Des $58,94; low 6 Des $56,49 (close $61,20); 7 hari −14%, 30 hari −30%, YTD −52%; tren turun.
- Support $58,50–58,90 sudah diuji 3 hari berturut-turut — call-nya: support jebol pada tes ketiga dan harga flush ke low 6 Des ($56,49, hari Minggu = "weekend low").
- SATU angka harga pasti ($56,49) — bukan range, bukan arah, tanpa kata maybe/kemungkinan/bisa jadi; tanpa angka harga kedua (level support disebut sebagai kata "support", bukan angka, supaya tidak ada ambiguitas dua angka).
- Alasan konkret: level support + tes ketiga + flush ke weekend low (level/gerakan nyata, bukan perasaan).
- Revisi nyata setelah verifikasi v1: v1 "support breaks after three tests" (94 karakter) dipangkas menjadi "support fails its third test" (90 karakter) — lebih ketat (kriteria judge #5) dan lebih kecil byte-nya (tie-break: teks lebih kecil menang).

## Checklist aturan (verifikasi sebelum bundle)
- [x] Gate: entry.txt UTF-8, 1–180 karakter (90 ✓), bukan whitespace saja, satu baris fisik.
- [x] Tanpa trailing newline di entry.txt.
- [x] Deterministik: konstanta ENTRY tetap, bukan random/timestamp — 2 run byte-identik.
- [x] main.py Python stdlib only (os saja); membaca MAKEFUN_OUTPUT_DIR (default /output), makedirs, tulis entry.txt utf-8.
- [x] main.py diauthor dalam 2 pesan tulis/edit sungguhan (tulis v1 → revisi wording nyata → verifikasi ulang).
- [x] README.md: 3 baris badge make.fun di ATAS (owner afox63375-maker, repo = slug, referral 1hh4a8y6).
- [x] LICENSE format makefun-init, baris pertama `SPDX-License-Identifier: MIT`.
- [x] prompt.txt: verbatim `Selesaikan 1persatu`.
- [x] Repo harus dibuat SETELAH opening 2026-12-08T14:10:04Z (tugas parent saat repo init).
- [ ] Pipeline lanjutan (git/gh/bundle/check/submit) — DILAKUKAN PARENT, bukan builder.

## Verifikasi lokal
- Run v1 (sebelum revisi): 2 run ke /tmp/sol-run1 dan /tmp/sol-run2 → byte-identik; 94 karakter, 96 byte; 1 baris; tanpa trailing newline; gate lolos.
- Run v2 FINAL (setelah revisi): 2 run ke /tmp/sol-run1 dan /tmp/sol-run2 → byte-identik; 90 karakter, 92 byte; 1 baris fisik; tanpa trailing newline; bukan whitespace; gate 1–180 karakter LOLOS.

## File yang dibuat
- main.py, README.md, LICENSE, prompt.txt, progress.md (file ini)
- kit/ dan kit.tar.gz TIDAK disentuh. Tidak ada git/gh/bundle/check/submit yang dijalankan.
