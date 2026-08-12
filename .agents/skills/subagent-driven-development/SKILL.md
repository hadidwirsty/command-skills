---
name: subagent-driven-development
description: Gunakan saat mengeksekusi rencana implementasi dengan tugas-tugas independen di dalam sesi saat ini menggunakan Antigravity 2.0 Native Subagent Engine.
---

# Subagent-Driven Development (SDD)

## Overview

Eksekusi rencana kerja (*plan*) dengan memanggil sub-agent terisolasi per tugas via tool `invoke_subagent`. Setiap tugas dikerjakan oleh sub-agent baru dengan instruksi terfokus, diikuti review spesifikasi dan kualitas kode.

**Mengapa Subagent:** Subagent bekerja dengan konteks terisolasi sehingga tidak mencemari memori/konteks utama sesi Anda. Ini menjaga performa koordinasi tetap cepat dan presisi.

**Prinsip Utama:** Fresh Subagent per task + Review Spesifikasi & Kualitas + Ledger Progress Tracking = Hasil Berkuantitas & Presisi Tinggi.

## BAHASA
Seluruh output percakapan — status, laporan, dan pesan ke user — WAJIB menggunakan **Bahasa Indonesia**. Nama fungsi, path file, dan payload JSON subagent tetap dalam Bahasa Inggris.

## CONTEXT
- Context Memory: `.agents/rules/project-context.md`
- Standar Teknis: `.agents/skills/technical-constitution/SKILL.md`

## Alur Kerja SDD

```
[Mulai Plan] ──→ Catat Ledger Progress di .superpowers/sdd/progress.md
      │
      ▼
┌────────────────────────────────────────────────────────┐
│ Loop Per Task:                                         │
│ 1. Panggil fresh subagent (invoke_subagent)            │
│ 2. Subagent eksekusi task, test, & commit              │
│ 3. Review hasil eksekusi (spec + code quality)         │
│ 4. Update ledger progress                              │
└────────────────────────────────────────────────────────┘
      │ (seluruh task selesai)
      ▼
Review Keseluruhan Branch ──→ Pembersihan Workspace
```

## Langkah-Langkah Detil

### 1. Setup & Ledger Initialisation
Sebelum memulai eksekusi task 1, buat file ledger untuk melacak progres yang bertahan meski terjadi perampingan konteks (*context compaction*):
- Path: `.superpowers/sdd/<nama-plan>/progress.md`
- Tulis baris pertama: `# SDD Ledger — Plan: <path-file-plan>`

### 2. Memanggil Implementer Subagent
Gunakan tool native `invoke_subagent` dengan menyertakan instruksi spesifik:
- **Role:** Implementer Engineer untuk Task N
- **Prompt:** Deskripsi tugas lengkap, path file target, kriteria sukses, dan perintah tes yang harus dijalankan.

### 3. Review & Verifikasi Task
Setelah subagent selesai mengerjakan tugas:
- Periksa diff kode dan hasil tes.
- Jika tes pass dan memenuhi spesifikasi, catat `Task N: Complete` di file ledger `progress.md`.
- Jika ada kekurangan, kirim instruksi perbaikan via `send_message` atau panggil subagent perbaikan.

### 4. Transisi ke Task Berikutnya
Lanjutkan ke task berikutnya secara kontinu tanpa memutus alur, sampai seluruh task dalam plan selesai dieksekusi.
