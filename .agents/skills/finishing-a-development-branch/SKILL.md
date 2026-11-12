---
name: finishing-a-development-branch
description: Gunakan saat implementasi fitur selesai, semua pengujian berhasil, dan Anda perlu memutuskan cara mengintegrasikan hasil pekerjaan (Merge lokal / PR / simpan branch).
---

# Finishing a Development Branch

## Overview

**Prinsip Utama:** Verifikasi tes ──→ Deteksi environment ──→ Tampilkan opsi ──→ Eksekusi pilihan ──→ Bersihkan (Cleanup).

## BAHASA
Seluruh output percakapan — status, pilihan menu, dan pertanyaan ke user — WAJIB menggunakan **Bahasa Indonesia**. Perintah git, nama branch, dan output konsol tetap asli.

## CONTEXT
- Context Memory: `.agents/rules/project-context.md`
- Standar Kepatuhan: `.agents/rules/project-standards.md`

## Alur 6 Langkah Penutupan Branch

### Langkah 1: Verifikasi Pengujian (MANDATORY)
Jalankan test suite penuh dari project (misal: `npm test` / `pytest` / `go test ./...`).
- Jika tes **GAGAL**: Laporkan daftar kegagalan dan **BERHENTI**. Menu penyelesaian hanya disajikan setelah seluruh suite hijau (*green*).
- Jika tes **LULUS**: Lanjutkan ke Langkah 2.

### Langkah 2: Deteksi Environment
```bash
GIT_DIR=$(cd "$(git rev-parse --git-dir)" 2>/dev/null && pwd -P)
GIT_COMMON=$(cd "$(git rev-parse --git-common-dir)" 2>/dev/null && pwd -P)
WORKTREE_PATH=$(git rev-parse --show-toplevel)
```

### Langkah 3: Tentukan Base Branch
Tentukan base branch asal (misal: `main` atau `master`). Jika belum pasti, tanyakan ke user: *"Fitur ini berasal dari branch <base-branch> - apakah benar?"*

### Langkah 4: Tampilkan Opsi ke User
Sajikan menu pilihan:

```
Implementasi selesai dan seluruh tes lulus. Apa yang ingin Anda lakukan selanjutnya?

1. Merge lokal kembali ke <base-branch>
2. Push branch dan buat Pull/Merge Request
3. Biarkan branch tetap seperti ini (saya akan mengurusnya nanti)
4. Batalkan perubahan (DESTRUKTIF - butuh konfirmasi eksplisit terpisah)

Pilihan Anda? (1/2/3/4)
```

### Langkah 5: Eksekusi Pilihan User

- **Opsi 1 (Merge Lokal):**
  1. Berpindah ke root repo utama.
  2. `git checkout <base-branch>`
  3. `git merge <feature-branch>`
  4. Jalankan verifikasi tes singkat di base branch.

- **Opsi 2 (Push & Pull Request):**
  1. `git push -u origin <feature-branch>`
  2. Rekomendasikan pemicuan `/scaffold-merge` untuk meng-generate judul & deskripsi PR yang rapi.

- **Opsi 3 (Simpan Branch):**
  1. Biarkan branch dan worktree tetap utuh.

- **Opsi 4 (Batalkan Perubahan - Guarded):**
  1. Tampilkan ringkasan commit dan diff yang akan dibuang.
  2. Peringatkan user tentang risiko kehilangan pekerjaan secara permanen.
  3. Minta user mengetik konfirmasi eksplisit sebelum menjalankan pembatalan. Dilarang menjalankan `git reset --hard` atau `git clean -fd` tanpa persetujuan spesifik.

### Langkah 6: Pembersihan (Cleanup Worktree)
Jika pekerjaan dilakukan di dalam Git Worktree terpisah dan sudah di-merge atau di-push:
```bash
git worktree remove "$WORKTREE_PATH"
```
Laporkan status akhir ke user.
