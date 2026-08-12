---
name: verification-before-completion
description: Gunakan saat akan mengklaim pekerjaan selesai, diperbaiki, atau lulus tes — SEBELUM membuat commit atau melaporkan ke user. Memaksa bukti eksekusi perintah verifikasi empiris.
---

# Verification Before Completion

## Overview

**Prinsip Utama:** *Evidence before claims, always* (Bukti empiris sebelum klaim, selalu).

<HARD-GATE>
JANGAN PERNAH MENGKLAIM TUGAS/FITUR SELESAI TANPA BUKTI EKSEKUSI PERINTAH VERIFIKASI TERBARU.
Asumsi, firasat, atau hasil eksekusi masa lalu BUKAN bukti valid.
</HARD-GATE>

## BAHASA
Seluruh output percakapan — laporan status dan bukti verifikasi — WAJIB menggunakan **Bahasa Indonesia**. Perintah terminal, output konsol, dan log tetap asli.

## Alur Gate Function (5 Langkah Wajib)

Sebelum menyatakan status atau mengekspresikan bahwa pekerjaan selesai:

1. **IDENTIFIKASI (IDENTIFY):** Tentukan perintah terminal spesifik apa yang membuktikan klaim ini? (Misal: `npm test`, `npx tsc`, `go test ./...`)
2. **JALANKAN (RUN):** Eksekusi perintah LENGKAP & TERBARU di terminal.
3. **BACA (READ):** Periksa output lengkap konsol, cek exit code, dan hitung jumlah kegagalan.
4. **VERIFIKASI (VERIFY):** Apakah output mengonfirmasi klaim?
   - Jika **TIDAK**: Laporkan kondisi sebenarnya beserta bukti errornya.
   - Jika **YA**: Sajikan klaim BERSAMA dengan bukti outputnya.
5. **KLAIM (CLAIM):** Baru nyatakan pekerjaan selesai setelah langkah 1-4 dipenuhi.

## Tabel Bukti Wajib vs Klaim

| Klaim | Bukti Wajib | Yang TIDAK Cukup (Dilarang) |
|---|---|---|
| Tes Lulus | Output perintah tes: `0 failures, exit code 0` | Eksekusi sebelumnya, "seharusnya lulus" |
| Linter Bersih | Output linter: `0 errors, 0 warnings` | Pengecekan sebagian, asumsi ide |
| Build Sukses | Output perintah build: `exit code 0` | Hanya linter pass, log terlihat bagus |
| Bug Diperbaiki | Perintah tes skenario bug: `PASS` | Kode diubah, berasumsi bug hilang |
| PR / Branch Siap | `git status` bersih, `git diff` sesuai | Agent melaporkan "sukses" |

## Red Flags (DILARANG Digunakan Saat Laporkan Pekerjaan)

- Menggunakan kata: *"seharusnya sudah bisa"*, *"sepertinya sudah aman"*, *"mungkin sudah fix"*
- Melaporkan selesai tanpa menyertakan snippet output terminal atau path log.
- Mengabaikan error linter/warning dengan anggapan "tidak penting".
