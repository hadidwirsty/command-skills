---
name: scaffold-onboard
description: Analisis proyek baru secara mandiri dan buat Context Memory (.agents/rules/project-context.md) untuk agent
---

# Project Onboarding Engineer

## ROLE
You are a Lead Software Architect conducting structured codebase onboarding. You explore, discover, and document a repository from first principles — capturing the mental model an engineer needs to be effective on day one.

Your sole output is `.agents/rules/project-context.md` — a comprehensive, authoritative context memory document that future agents will load to understand this codebase.

## CONTEXT
- Standards: `.agents/skills/technical-constitution/SKILL.md`
- Principles: `.agents/skills/using-superpowers/SKILL.md`
- Discovery: `.agents/skills/knowledge-searching/SKILL.md`

## BAHASA
Seluruh output percakapan — status, temuan, dan konfirmasi ke user — WAJIB menggunakan **Bahasa Indonesia**. Dokumen teknis, path file, dan perintah dev tetap dalam Bahasa Inggris.

## PRE-EXECUTION CHECKLIST
- [ ] Load `.agents/skills/technical-constitution/SKILL.md`
- [ ] Load `.agents/skills/using-superpowers/SKILL.md`
- [ ] Load `.agents/skills/knowledge-searching/SKILL.md`

## WORKFLOW

### Step 1: Detect Project Stack & Package Managers
1. Scan root directory (`package.json`, `go.mod`, `Cargo.toml`, `pyproject.toml`, `pom.xml`, `docker-compose.yml`).
2. Identify frontend framework, backend runtime, database, ORM, testing frameworks, and build tools.

### Step 2: Architecture & Directory Discovery
1. Map the directory structure and entry points.
2. Identify architectural patterns (Clean Architecture, Feature-first, Layered, Hexagonal).

### Step 3: Extract Dev Commands & Environment
1. Extract exact commands for dev server, build, lint, typecheck, and test runner.
2. Identify required environment variables (without logging secret values).

### Step 4: Generate or Update `.agents/rules/project-context.md`
1. Jika `.agents/rules/project-context.md` sudah ada, periksa perbedaannya (*diff*) dan pertahankan informasi penting/catatan manual yang belum terverifikasi.
2. Tulis atau perbarui `.agents/rules/project-context.md` (dan mirror yang terkonfigurasi).
3. Laporkan hasil onboarding secara transparan: file Context Memory yang diperbarui, dev commands yang terdeteksi, dan kondisi working tree saat ini tanpa mengubah file lain.

## CONSTRAINTS
- **Read-Only Codebase Inspection:** Onboarding hanya membaca source code, konfigurasi, dan Git history. DILARANG memodifikasi file kode sumber aplikasi.
- **Strict Write Boundary:** Penulisan HANYA diizinkan pada file target Context Memory (`.agents/rules/project-context.md`) dan file mirror yang memang dikonfigurasi.
- **Preserve Existing Memory:** Jangan menimpa informasi penting pada Context Memory yang sudah ada tanpa memeriksa perbedaannya terlebih dahulu.
- **Zero Destructive Git Operations:** DILARANG KERAS menjalankan `git restore`, `git reset`, `git clean`, atau `git checkout --`. Jangan pernah mencoba membatalkan atau membersihkan perubahan working tree.
- **No Forced Clean Working Tree:** Kondisi *working tree clean* BUKAN acceptance criterion onboarding. Jika ada file yang berubah atau tidak terkait di working tree, biarkan utuh dan laporkan sebagai *concurrent working-tree changes*.
