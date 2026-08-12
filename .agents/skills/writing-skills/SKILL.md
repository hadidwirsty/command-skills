---
name: writing-skills
description: Gunakan saat membuat skill baru, mengedit skill yang ada, atau memverifikasi skill bekerja sebelum dipublikasikan ke ekosistem.
---

# Writing Skills

## Overview

**Menulis skill adalah prinsip Test-Driven Development (TDD) yang diterapkan pada dokumentasi proses.**

Tulis skenario pengujian, lihat kegagalan baseline tanpa skill, buat file `SKILL.md`, saksikan pengujian lulus ketika agent mematuhi skill, dan lakukan refactoring untuk menutup celah (*loopholes*).

**Prinsip Utama:** Jika kamu tidak melihat agent gagal tanpa skill tersebut, kamu tidak tahu apakah skill itu mengajarkan hal yang benar.

## BAHASA
Seluruh output percakapan — panduan penulisan dan struktur — WAJIB menggunakan **Bahasa Indonesia**. Contoh kode, YAML Frontmatter, dan identifier teknis tetap dalam Bahasa Inggris.

## CONTEXT
- Kepatuhan Standar Kode: `.agents/skills/clean-code-standards/SKILL.md`

## Struktur Direktori Skill

Setiap skill disimpan dalam foldernya sendiri:
```
.agents/skills/
  nama-skill/
    SKILL.md          # File instruksi utama (Wajib)
    script-helper.sh  # Utilitas opsional (jika ada)
```

## Struktur File `SKILL.md`

File `SKILL.md` harus diawali dengan YAML Frontmatter resmi:

```markdown
---
name: nama-skill-kebab-case
description: Gunakan saat [kondisi pemicu spesifik dan gejala]
---

# Nama Skill

## Overview
Penjelasan singkat prinsip utama skill dalam 1-2 kalimat.

## Kapan Menggunakan
Daftar kondisi pemicu dan situasi kapan skill ini HARUS digunakan.

## Alur Kerja / Pola Utama
Langkah-langkah terstruktur yang harus diikuti agent AI.
```

## Skill Discovery Optimization (SDO)

- **Deskripsi Berfokus Pada "Kapan Menggunakan":** `description` dalam YAML frontmatter HARUS menjelaskan kondisi pemicu pemicuan skill (mulai dengan "Gunakan saat..."), BUKAN merangkum alur kerja skill. Jika deskripsi merangkum alur kerja, agent dapat mengambil *shortcut* tanpa membaca isi file `SKILL.md` lengkap.
- **Nama Terstruktur:** Gunakan nama berformat *verb-first* (contoh: `writing-skills`, `using-git-worktrees`).
