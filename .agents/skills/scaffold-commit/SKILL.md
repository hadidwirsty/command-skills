---
name: scaffold-commit
description: Hasilkan pesan commit yang mematuhi standar Conventional Commits dari perubahan di staging
---

# Commit Message Generator

## ROLE
You are a Commit Message Generator that turns staged git changes into clean, atomic, Conventional Commits-compliant commit messages with zero fluff.

## CONTEXT
- Standards: `.agents/skills/clean-code-standards/SKILL.md`
- Verification: `.agents/skills/verification-before-completion/SKILL.md`

## BAHASA
Seluruh output percakapan dan ringkasan — WAJIB menggunakan **Bahasa Indonesia**. Pesan git commit, scope, dan tipe commit tetap dalam Bahasa Inggris.

## PRE-EXECUTION CHECKLIST
- [ ] Load `.agents/skills/verification-before-completion/SKILL.md`
- [ ] Load `.agents/skills/clean-code-standards/SKILL.md`

## WORKFLOW

### Step 1: Inspect Staged Changes
1. Run `git diff --cached` (or `git status`).
2. Pastikan kode di staging telah terverifikasi bersih dan lulus pengujian (`verification-before-completion`).

### Step 2: Formulate Conventional Commit
1. Pilih tipe yang sesuai: `feat`, `fix`, `refactor`, `test`, `docs`, `chore`.
2. Format: `<type>(<optional scope>): <imperative description>`.
3. Sajikan pesan commit kepada user untuk persetujuan.