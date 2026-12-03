---
name: executing-plans
description: Gunakan saat Anda memiliki rencana implementasi tertulis (plan) yang perlu dieksekusi di dalam sesi kerja saat ini dengan titik tinjauan (checkpoint).
---

# Executing Plans

## Overview

Muat rencana kerja (*plan*), tinjau secara kritis, eksekusi setiap tugas dalam batch, dan laporkan bukti verifikasi ketika selesai.

**Prinsip Utama:** Eksekusi yang presisi, verifikasi per tugas, dan transparansi progres.

## CONTEXT
- Standar Eksekusi: `.agents/skills/technical-constitution/SKILL.md`
- Standar Kualitas Kode: `.agents/skills/clean-code-standards/SKILL.md`

## Alur Eksekusi

### Langkah 1: Muat & Tinjau Rencana Kerja
1. Pastikan bekerja di workspace yang aman/terisolasi.
2. Baca file rencana implementasi (`docs/plans/YYYY-MM-DD-*.md`). Untuk melanjutkan, gunakan penanda tugas dan catatan progres yang dijelaskan di `scaffold-execute`.
3. Lakukan peninjauan kritis: identifikasi apakah ada ketergantungan yang hilang atau ketidakjelasan.

### Langkah 2: Eksekusi Tugas Bertahap (Batching)
Untuk setiap tugas dalam batch:
1. Tandai status task sebagai `in_progress`.
2. Lakukan *Pattern Discovery* pada kode yang ada.
3. Terapkan Red–Green–Refactor untuk perubahan perilaku yang dapat diuji otomatis. Untuk perubahan lain, gunakan pemeriksaan yang sesuai dari `verification-before-completion`.
4. Lakukan verifikasi empiris (`verification-before-completion`).
5. Tandai status task sebagai `completed` `[x]`.

### Langkah 3: Laporan & Checkpoint
Catat hasil verifikasi, hambatan, dan langkah berikutnya di plan. Lanjutkan sesuai cakupan yang diminta. Untuk permintaan seluruh plan, perpindahan batch tidak membutuhkan konfirmasi ulang.
