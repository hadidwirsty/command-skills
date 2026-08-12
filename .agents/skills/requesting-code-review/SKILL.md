---
name: requesting-code-review
description: Gunakan saat menyelesaikan tugas besar, mengimplementasikan fitur utama, atau sebelum merge untuk memverifikasi bahwa hasil kerja memenuhi persyaratan.
---

# Requesting Code Review

## Overview

Memicu code review secara terstruktur untuk menangkap potensi masalah sebelum berdampak lebih jauh. Reviewer diberikan konteks spesifik tentang apa yang dibangun tanpa mencemari memori utama.

**Prinsip Utama:** *Review early, review often* (Review sejak awal, review secara berkala).

## Kapan Meminta Review

**Wajib:**
- Setelah menyelesaikan tugas utama dalam siklus implementasi.
- Setelah menyelesaikan fitur besar atau refactoring signifikan.
- Sebelum melakukan merge ke branch utama (`main` / `master`).

**Sangat Diriwayatkan:**
- Saat merasa buntu (membutuhkan perspektif baru).
- Setelah memperbaiki bug yang rumit.

## BAHASA
Seluruh output percakapan — laporan review dan instruksi — WAJIB menggunakan **Bahasa Indonesia**. Perintah git, commit SHA, dan diff kode tetap asli.

## CONTEXT
- Standar Kepatuhan: `.agents/rules/project-standards.md`

## Langkah Meminta Review

### 1. Dapatkan Git Commit SHA
```bash
BASE_SHA=$(git rev-parse HEAD~1)
HEAD_SHA=$(git rev-parse HEAD)
```

### 2. Pemicuan Review
Panggil sub-agent review atau periksa diff antara `BASE_SHA` dan `HEAD_SHA` terhadap kriteria:
- Kepatuhan spesifikasi (apakah fitur sesuai permintaan?)
- Kualitas kode & standar konvensi (`clean-code-standards`)
- Pengujian & penanganan error.

### 3. Tindakan Terhadap Temuan Review
- **Critical (Kritis):** Perbaiki segera sebelum melanjutkan.
- **Important (Penting):** Perbaiki sebelum mengklaim task selesai.
- **Minor (Kecil):** Catat untuk diperbaiki nanti jika waktu memungkinkan.
- **Pushback:** Jika masukan reviewer tidak akurat untuk konteks project ini, berikan argumen teknis yang rasional.
