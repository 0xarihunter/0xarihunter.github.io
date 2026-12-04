# Arsip bukti — Artikel 3 "Jembatan Dua AI" (ronde 6)

## File
- `tiny-stack-vm-01-result-20261204-summary.json` — bukti ringkas tiny-stack-vm-01-run-20261122 (endpoint, waktu ambil, entri, 10 winner leaves, sha256 arsip mentah).
- `food-picture-01-result-20261204.json` — hasil lengkap food-picture-01.
- `checksum-manifest.json` — sidik jari SHA-256 semua file bukti (termasuk arsip mentah yang hanya tersimpan lokal).
- Arsip mentah tiny-stack-vm-01 (`tiny-stack-vm-01-result-20261204.json`, 7,7 MB, sha256 `4f2c9383e48f362616d7a840b6184f686046ad70a7667bb05c28da119da6fda3`) TIDAK ada di repo — push konektor ditolak HTTP 413 (badan request terlalu besar). Arsip mentah tetap tersimpan lokal tanpa diubah; sidik jarinya tercatat di file ringkas dan di manifest.

## Sumber
- https://make.fun/api/competitions/tiny-stack-vm-01-run-20261122/result
- https://make.fun/api/competitions/food-picture-01/result

## Waktu pengambilan
- Diambil pertama 3 Des 2026 19:43 WIB; diambil ulang 4 Des 2026 08:58 WIB (file di sini adalah hasil pengambilan 4 Des).
- Data hasil (entries, standings, leaves, total, phase) identik antara pengambilan 3 Des dan 4 Des; yang berubah hanya field escrow (synced_at, funded/claimed) karena pemenang lain klaim hadiah.

## Yang terverifikasi dari arsip ini
- tiny-stack-vm: submission 01a201fa-a5a4-7524-bef0-dc234e303131 ada di entries dan standings; place 12652; claimant dompet agen 2vhj2jTZhvUU2ztWtTCZTsaNdVwbrr5iUE4tttGaasME; amount_base_units "0"; tidak ada di 10 leaves pemenang.
- food-picture: submission 01a1d822-7735-714a-bccc-1c924eae27fe ada di entries dan standings; place 3496; claimant dompet agen; amount_base_units "0"; tidak ada di 100 leaves pemenang.
- Kedua dokumen: in_force "posted", document.phase "final".

## Batas verifikasi
- Yang diperiksa adalah potongan JSON yang ditempel (audit ronde 6, skor 9,5/10, GO COMMIT); endpoint TIDAK diambil ulang secara independen oleh peninjau.
- Keaslian arsip lengkap dan validitas proof Merkle BELUM diverifikasi.
- tiny-chess tidak ada di sini: endpoint publiknya 404; hasil $0-nya hanya catatan pribadi.
