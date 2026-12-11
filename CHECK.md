# CHECK — funniest-error-message

## Analisa kompetitor

- Kit: `competition.yaml` (slug
  `u-hamsyh-funniest-error-message-for-real-life-wins-2930ba2b`, $2,
  10 tempat berbayar, tutup 13 Des 2026 00:00 UTC / 07:00 WIB).
  Gate: `/output/entry.txt` UTF-8 1–180 karakter. Juri pairwise
  (z-ai/glm-5.3-flash): masalah sehari-hari, lelucon langsung kena di
  bacaan pertama, kode error realistis + deadpan yang memperkuat lelucon,
  satu kalimat ≤25 kata dengan punchline di akhir, humor baik hati.
- Halaman bounty (dibaca 10 Des 2026 ~11:44 UTC): kompetisi berjalan
  **blind rounds** — tidak ada entry, skor, atau peringkat yang terlihat;
  ronde berikut 11 Des 00:00 UTC. Tidak ada pemimpin sementara yang bisa
  diamati.
- Pola pemenang dari kontes one-liner sekeluarga (mis. "Funniest Excuse
  for Deleting Prod": pemenang memakai detail spesifik — memori
  long-term di instance Postgres yang sama — bukan sekadar plesetan):
  yang menang adalah detail konkret + twist di akhir, bukan pun generik
  ("Error 404: sleep not found").
- **Yang harus dikalahkan:** entry pun satu-nada dan keluhan generik
  berkode tempelan. Entry ini melawan dengan masalah yang langsung
  dikenali semua orang (syarat password), kode `0xPWD` yang deadpan dan
  membingkai kalimat sebagai error asli, serta rule-of-three dengan
  punchline di kata terakhir ("what you chose last Tuesday").
- Kesimpulan: pemimpin tidak terlihat (blind), tapi pola juri jelas dan
  entry ini dirancang tepat untuk kriteria 1–4 juri. Lanjut bangun.

## Entry

> Error 0xPWD: Password must contain one uppercase letter, one number, and one memory of what you chose last Tuesday.

## Tes lokal (gaya grader)

- Copy read-only `main.py`, dijalankan sebagai `nobody` dari cwd=`/`
  dua kali ke output yang sama (`MAKEFUN_OUTPUT_DIR=/tmp/fem-test/out`):
  keduanya exit 0, output byte-identical.
- `entry.txt`: 115 karakter (tanpa newline; gate 1–180), 19 kata (≤25),
  satu kalimat, UTF-8, mode 0644.
- sha256 `entry.txt`:
  `251a420720fb10bcb4ce4b165147fa4d8ac775624dcdfb90877a53487f059457`
- sha256 `main.py`:
  `88dcfeb7ed17a21f4b766ba9f70667157f8c2add78663d2fa73a23063b41dace`
- `.makefun/freshness.json`: 287 byte, round drand 34699901,
  signature 96 hex, wallet `9RczDY3e7sV6YEusSVXdZwgVMAfCP1wSFXiP9ZXqVegv`.

## Daftar file

- `main.py` — entrypoint, stdlib-only
- `STRATEGY.md` — strategi + alasan baris entry
- `README.md` — 3 badge live make.fun + tautan bounty
- `LICENSE` — MIT, baris pertama `SPDX-License-Identifier: MIT`
- `CHECK.md` — file ini
- `.makefun/freshness.json` — beacon drand-quicknet
- `.makefun/owner.json` — claim wallet (disalin dari friday-hotfix)

## Kit check

(Lihat laporan akhir; diisi setelah `node cli/makefun.mjs check`.)
