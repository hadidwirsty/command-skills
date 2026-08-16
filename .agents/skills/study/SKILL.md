---
name: study
description: Sesi pembelajaran interaktif berbasis active-recall dan pembuatan cheat sheet. Menjelaskan konsep teknis/RFC/pola kode dengan analogi & grounding resmi, menguji pemahaman user lewat kuis bertahap (maks 5 soal), memvalidasi jawaban, dan merangkum intisari ke dalam catatan Markdown.
---

# Study (Active-Recall Learning & Note Distillation)

## Overview

Sesi pembelajaran aktif (*active-recall*) yang mengubah konsep teknis yang rumit, pola arsitektur kode, dan RFC/standar resmi menjadi catatan basis pengetahuan pribadi (*personal cheat sheet*) yang terstruktur dan dipahami secara mendalam.

## BAHASA
Seluruh output percakapan — penjelasan konsep, pertanyaan kuis, umpan balik evaluasi, dan catatan belajar — WAJIB menggunakan **Bahasa Indonesia**. Nama fungsi, istilah teknis, RFC, dan kode tetap dalam Bahasa Inggris.

## CONTEXT
- Standar Kepatuhan: `.agents/rules/project-standards.md`

## Cara Pemanggilan

```text
/scaffold-study                         # Tanya topik atau file apa yang ingin dipelajari
/scaffold-study <topik>                 # Pelajari konsep spesifik (contoh: /scaffold-study cgnat, /scaffold-study select-case)
/scaffold-study <file_path>             # Pelajari logika/pola arsitektur dari file tertentu di codebase
```

---

## Konfigurasi Direktori Catatan

1. **Deteksi Lokasi Catatan:**
   - Cek lokasi catatan umum di workspace atau sistem:
     - `./docs/notes/` atau `./notes/` di dalam workspace saat ini.
     - `~/Documents/notes` di direktori home user.
   - Jika belum ada atau ambigu pada pemanggilan pertama, tanyakan kepada user:
     > *"Di mana Anda ingin menyimpan file catatan hasil belajar ini? (contoh: `./docs/notes`, `~/Documents/notes`, atau path kustom)"*

2. **Pengorganisasian Kategori:**
   - Simpan catatan ke dalam subdirektori kategori yang sesuai (contoh: `<target_notes_dir>/<kategori>/<slug-topik>.md`).
   - Buat direktori kategori secara otomatis jika belum ada.

3. **Git Persistence (Opsional & Aman):**
   - Periksa apakah folder catatan berada di dalam git repository (`git rev-parse --is-inside-work-tree`).
   - Jika ada git: Lakukan commit catatan secara aman (`git add` + `git commit`).
   - Jika tidak ada git: Cukup simpan file Markdown tanpa menjalankan perintah git.

---

## Alur Kerja 4 Tahap (4-Step Workflow)

### Tahap 1 — Grounding & Penjelasan Konsep
1. **Pahami Topik Target:**
   - Jika berupa file kode: Baca dengan `view_file` atau `grep_search`.
   - Jika berupa konsep teknis umum: Cari dokumentasi resmi atau IETF RFC dengan `search_web`.
2. **Jelaskan Secara Presisi & Menarik:**
   - Uraikan teori menggunakan analogi sederhana, diagram ASCII / Mermaid, tabel perbandingan, dan cuplikan kode.
   - **Grounding Rule:** Selalu rujuk dokumentasi resmi (IETF RFC, Docker Specs, Go Standard Library, React Docs, dll).
3. **Eksperimen CLI Praktis (Opsional):**
   - Jika konsep melibatkan terminal/jaringan/sistem, berikan langkah perintah CLI sederhana untuk dicoba user.

### Tahap 2 — Active Recall Drills (Kuis Interaktif)
1. **Batasan Pertanyaan:** Berikan 3 sampai maksimal 5 pertanyaan kuis secara bertahap (satu per satu atau sekaligus).
2. **Fokus Pertanyaan:** Tanyakan *mengapa*, *bagaimana alur kerjanya*, dan *apa implikasinya*, bukan sekadar hafalan sintaks.
3. Tunggu respon dan jawaban dari user sebelum melanjutkan.

### Tahap 3 — Evaluasi & Validasi Jawaban
1. **Evaluasi Objektif:**
   - Jika jawaban user tepat: Berikan penguatan teknis singkat.
   - Jika ada kesalahpahaman: Berikan koreksi ramah, jelaskan celah logikanya, dan minta user mencoba menjawab kembali (*re-attempt*).

### Tahap 4 — Distilasi Catatan (Markdown Cheat Sheet)
1. Rangkum seluruh intisari konsep, poin kunci, diagram, dan jawaban yang telah divalidasi ke dalam file Markdown terstruktur di folder catatan yang dipilih.
2. Format catatan mencakup:
   - Metadata (Judul, Kategori, Tanggal, Referensi Resmi).
   - Ringkasan Konsep & Diagram.
   - Poin-poin Kritis (*Key Takeaways & Gotchas*).
   - Contoh Kode / Perintah Praktis.
