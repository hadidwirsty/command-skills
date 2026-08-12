---
name: using-git-worktrees
description: Gunakan saat memulai pekerjaan fitur baru yang membutuhkan isolasi workspace dari main branch atau sebelum mengeksekusi rencana implementasi besar.
---

# Using Git Worktrees

## Overview

Memastikan pekerjaan fitur dilakukan di dalam workspace terisolasi (Git Worktree). 

**Prinsip Utama:** Deteksi isolasi yang ada terlebih dahulu. Gunakan tool native jika tersedia. Gunakan `git worktree` fallback jika tidak ada tool native. Jangan pernah merusak working directory utama user.

## Kapan Menggunakan

- Sebelum memulai fitur baru yang berisiko mengubah banyak file.
- Sebelum memicu rencana kerja multi-step.
- Ketika ingin mengerjakan bugfix darurat tanpa menyentuh perubahan yang sedang berjalan di branch utama.

## BAHASA
Seluruh output percakapan — status, pertanyaan konfirmasi, dan laporan — WAJIB menggunakan **Bahasa Indonesia**. Perintah shell `git`, path file, dan nama branch tetap dalam Bahasa Inggris.

## CONTEXT
- Context Memory: `.agents/rules/project-context.md`

## Langkah 0: Deteksi Isolasi Saat Ini

**Sebelum membuat apapun, periksa apakah kamu sudah berada di dalam worktree terisolasi:**

```bash
GIT_DIR=$(cd "$(git rev-parse --git-dir)" 2>/dev/null && pwd -P)
GIT_COMMON=$(cd "$(git rev-parse --git-common-dir)" 2>/dev/null && pwd -P)
BRANCH=$(git branch --show-current)
```

**Perlindungan Submodule:**
Verifikasi bahwa ini bukan submodule:
```bash
git rev-parse --show-superproject-working-tree 2>/dev/null
```
Jika perintah di atas mengembalikan path, kamu berada di submodule (bukan worktree terpisah).

**Evaluasi Status:**
- Jika `GIT_DIR != GIT_COMMON` (dan bukan submodule): Kamu **SUDAH** berada di worktree terisolasi. JANGAN buat worktree baru lagi. Laporkan ke user: *"Sudah berada di isolated workspace di <path> pada branch <name>."*
- Jika `GIT_DIR == GIT_COMMON`: Kamu berada di checkout repository normal.

## Langkah 1: Buat Isolated Workspace

Jika belum berada di worktree terisolasi, ajukan konfirmasi ke user:
> *"Apakah Anda ingin saya membuatkan isolated Git Worktree di `.worktrees/<nama-branch>`? Ini akan melindungi branch utama Anda dari perubahan sementara."*

Jika user menyetujui:

```bash
BRANCH_NAME="feature/<nama-fitur>"
WORKTREE_PATH=".worktrees/<nama-fitur>"

# Buat branch dan worktree terpisah
git worktree add -b "$BRANCH_NAME" "$WORKTREE_PATH"
```

## Langkah 2: Pindah & Setup Environment

1. Berpindah kerja ke direktori worktree baru: `cd .worktrees/<nama-fitur>`
2. Pastikan file konfigurasi lokal/env (seperti `.env.local` jika diperlukan) disalin atau siap digunakan.
3. Lanjutkan pekerjaan dengan aman di direktori terisolasi tersebut.
