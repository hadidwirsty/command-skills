---
name: test-driven-development
description: Gunakan saat mengimplementasikan perubahan perilaku dengan skenario yang dapat diuji otomatis, sebelum mengubah kode produksi.
---

# Test-Driven Development (TDD)

## Overview

Tulis tes terlebih dahulu. Saksikan tes tersebut gagal (RED). Tulis kode minimal hingga tes berhasil (GREEN). Lakukan refactoring jika diperlukan (REFACTOR).

**Prinsip Utama:** Jika kamu tidak melihat tes tersebut gagal secara langsung, kamu tidak tahu apakah tes tersebut benar-benar menguji hal yang benar.

## Kapan Menggunakan

Gunakan Red–Green–Refactor untuk fitur, bug, atau perubahan perilaku yang memiliki skenario regresi otomatis. Jika perubahan sudah ditulis saat pemeriksaan dimulai, pertahankan perubahan tersebut dan buktikan tes akan gagal pada baseline yang aman jika tersedia.

Untuk refactoring yang mempertahankan perilaku, jalankan tes relevan sebelum dan sesudah perubahan. Tambahkan tes karakterisasi jika perilaku yang terdampak belum tercakup. Untuk dokumentasi, copy statis, layout, konfigurasi sederhana, dan file hasil codegen, pilih pemeriksaan yang sesuai dengan dampaknya melalui `verification-before-completion`. Jika tes otomatis tidak dapat dijalankan, verifikasi melalui pemeriksaan yang tersedia dan laporkan keterbatasannya.

## CONTEXT
- Context Memory: `.agents/rules/project-context.md`
- Standar Teknis: `.agents/skills/technical-constitution/SKILL.md`

## Siklus Red-Green-Refactor

```
[RED] Tulis Tes Gagal ──→ Verifikasi Tes Gagal (Wajib)
                              │ (ya)
                              ▼
                        [GREEN] Tulis Kode Minimal
                              │
                              ▼
                        Verifikasi Tes Pass (Wajib)
                              │
                              ▼
                        [REFACTOR] Rapikan Kode (Tetap Green)
```

### 1. RED — Tulis Tes Gagal
- Tulis satu unit test/integration test minimal yang menggambarkan perilaku yang diinginkan.
- Tes harus fokus pada satu perilaku spesifik dengan nama yang jelas.
- Gunakan data riil/fixture (hindari mocking berlebihan jika tidak terpaksa).

### 2. Verifikasi RED — Saksikan Tes Gagal (WAJIB)
- Jalankan perintah tes spesifik:
  ```bash
  npm test path/to/file.test.ts
  # atau
  pytest path/to/test_file.py
  ```
- Pastikan tes **GAGAL** karena fitur belum ada (bukan karena kesalahan sintaks/typo).

### 3. GREEN — Tulis Kode Minimal
- Tulis kode produksi **paling sederhana** yang cukup untuk membuat tes tersebut lulus.
- JANGAN tambahkan fitur tambahan, abstraksi berlebih, atau optimasi prematur (YAGNI - You Aren't Gonna Need It).

### 4. Verifikasi GREEN — Saksikan Tes Lulus (WAJIB)
- Jalankan kembali perintah tes:
  ```bash
  npm test path/to/file.test.ts
  ```
- Pastikan tes yang tadi dibuat lulus dan tes lainnya tidak ada yang rusak.

### 5. REFACTOR — Perbaiki & Rapikan
- Bersihkan duplikasi kode dan sesuaikan dengan `.agents/skills/clean-code-standards/SKILL.md`.
- Jalankan tes kembali untuk memastikan status tetap pass (GREEN).
