---
name: verification-before-completion
description: Gunakan sebelum melaporkan pekerjaan selesai, perbaikan berhasil, atau hasil pemeriksaan.
---

# Verification Before Completion

Pilih pemeriksaan berdasarkan perubahan dan perintah yang dipakai proyek. Jalankan pemeriksaan terarah selama iterasi, lalu perluas cakupan jika perubahan menyentuh modul bersama, beberapa consumer, atau jalur kritis.

| Perubahan | Pemeriksaan |
|---|---|
| Copy, dokumentasi, format, atau konfigurasi sederhana | Periksa diff dan gunakan pemeriksaan format, skema, atau konfigurasi yang relevan jika tersedia. |
| Perilaku UI atau logika bisnis | Jalankan tes regresi untuk skenario yang berubah, termasuk kegagalan yang relevan. |
| Layout, keyboard, fokus, atau interaksi UI yang perlu diamati di browser | Buka [verifikasi browser](references/browser-verification.md) bila alat tersedia dan penggunaannya diizinkan. |
| Kontrak API | Verifikasi perilaku handler dan consumer yang terdampak. Jalankan codegen, typecheck, atau tes integrasi sesuai mekanisme kontrak proyek. |
| Migrasi atau otorisasi | Uji data atau akses yang sah dan jalur gagal yang relevan. Untuk migrasi, periksa kompatibilitas dengan data lama dan strategi pemulihan yang ditetapkan proyek. |

## Bukti hasil

- Setelah perubahan terakhir yang relevan, jalankan pemeriksaan dari direktori proyek yang benar. Baca keluaran dan kode keluar, serta cek bahwa tes atau skenario yang dimaksud benar-benar dijalankan. Untuk browser, catat hasil yang diamati.
- Laporkan perintah atau skenario dan statusnya sebagai **lulus**, **gagal**, **terhalang**, atau **belum dijalankan**. Kode keluar nol dengan nol tes atau skenario yang dilewati tidak membuktikan perilaku lulus. Laporkan cakupan pemeriksaan yang benar-benar selesai.
- Jika pemeriksaan terhalang, jalankan pemeriksaan lain yang sah dan sebutkan perilaku yang belum terverifikasi. Tandai kegagalan sebagai masalah yang sudah ada hanya jika ada bukti dari baseline yang sebanding.
