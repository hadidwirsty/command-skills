---
name: dispatching-parallel-agents
description: Gunakan saat menghadapi 2 atau lebih tugas/investigasi independen yang dapat dikerjakan secara bersamaan tanpa ketergantungan state atau urutan.
---

# Dispatching Parallel Agents

## Overview

Mendelegasikan investigasi atau tugas perbaikan ke beberapa sub-agent terspesialisasi secara bersamaan (paralel) menggunakan tool `invoke_subagent`.

**Prinsip Utama:** Setiap sub-agent menangani 1 domain masalah yang independen. Menginvestigasi 3 masalah terpisah secara sekuensial membuang waktu; jalankan secara paralel untuk efisiensi maksimum.

## Kapan Menggunakan

- **Gunakan jika:**
  - Terdapat 3+ file tes yang gagal dengan penyebab akar yang berbeda.
  - Beberapa subsistem rusak secara independen.
  - Setiap tugas dapat dipahami dan dikerjakan tanpa membutuhkan konteks dari tugas lainnya (tanpa *shared state*).

- **Jangan gunakan jika:**
  - Kegagalan saling berkaitan (memperbaiki satu masalah mungkin menyelesaikan masalah lain).
  - Sub-agent akan saling menimpa atau menginterferensi file yang sama.

## BAHASA
Seluruh output percakapan — laporan konsolidasi dan status — WAJIB menggunakan **Bahasa Indonesia**. Nama variabel, log terminal, dan payload subagent tetap asli.

## CONTEXT
- Standar Kepatuhan: `.agents/rules/project-standards.md`

## Pola Eksekusi Paralel

### 1. Identifikasi Domain Independen
Kelompokkan masalah berdasarkan area yang rusak:
- Agent A: Investigasi/Perbaiki File Tes A
- Agent B: Investigasi/Perbaiki File Tes B
- Agent C: Investigasi/Perbaiki File Tes C

### 2. Panggil Sub-Agent Paralel
Panggil `invoke_subagent` dengan array `Subagents` yang berisi beberapa agen sekaligus dalam 1 tool call:

```json
{
  "Subagents": [
    {
      "TypeName": "research",
      "Role": "Investigator Domain A",
      "Prompt": "Fokus pada perbaikan file test_a.py..."
    },
    {
      "TypeName": "research",
      "Role": "Investigator Domain B",
      "Prompt": "Fokus pada perbaikan file test_b.py..."
    }
  ]
}
```

### 3. Sintesis & Gabungkan Hasil
Setelah seluruh sub-agent selesai melaporkan hasilnya, konsolidasikan laporan dan verifikasi bahwa seluruh suite tes sekarang pas.
