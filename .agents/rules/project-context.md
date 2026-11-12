# Context Memory — command-skills
_Last updated: 2026-09-12_

## Project Overview
Repository **sumber master (Single Source of Truth)** berisi skills, custom commands, dan prompt files untuk ekosistem AI coding: Antigravity IDE/CLI dan Gemini CLI. Tidak ada kode program produksi di sini — isinya murni file konfigurasi dan instruksi AI agent. Seluruh legacy workflow telah dimigrasikan menjadi standar modern **Antigravity 2.0 Skills** dengan dukungan first-class slash commands (`/<skill-name>`).

## Tech Stack

| Category | Tool / Format | Keterangan |
|---|---|---|
| Language | Markdown + TOML + YAML | Format file utama; tidak ada kode program |
| Antigravity Skills | `.agents/skills/*/SKILL.md` | Standar utama; 41 skills (23 foundation + 18 scaffold); auto-trigger & slash commands |
| Antigravity Rules | `.agents/rules/*.md` | Always-on standing rules per workspace |
| Gemini CLI commands | `.gemini/commands/scaffold/*.toml` | TOML dengan key `description` dan `prompt`; dipanggil `/scaffold:nama` |
| Gemini CLI skills | `.gemini/skills/*/SKILL.md` | Format identik dengan Antigravity skills |
| Version Control | Git | Dilacak di GitHub Private (`https://github.com/hadidwirsty/command-skills.git`) |

## Architecture

**Style:** Unified Skills Architecture — satu standar tunggal berbasis direktori skill Antigravity 2.0.
Seluruh kemampuan (perencanaan, eksekusi, audit, testing, edukasi) dikemas dalam bentuk direktori `.agents/skills/<name>/` yang memuat `SKILL.md`.

**Distribusi:** Skills di-deploy ke sistem global via Symbolic Link:
- `~/.gemini/config/skills/` (Antigravity Global)
- `~/.agents/skills/` (Global Fallback)
- `~/.gemini/skills/` (Gemini CLI)

## Directory Structure

```
command-skills/
├── .agents/                    → Antigravity (IDE, 2.0 desktop, CLI)
│   ├── rules/                  → Standing rules per workspace
│   │   ├── project-standards.md → Always-on rule (bahasa, standar wajib, batasan)
│   │   └── project-context.md  → Context Memory ini (ditulis/diperbarui berkala)
│   └── skills/                 → 41 Skills (23 Foundation + 18 Scaffold)
├── .gemini/                    → Gemini CLI
│   ├── commands/scaffold/      → Custom commands (.toml)
│   └── skills/                 → Skills symlinks
├── .github/                    → Template & workflow actions
├── README.md                   → Dokumentasi master repositori
└── .gitignore                  → Git configuration
```

## Code Conventions

- **File naming:** `kebab-case` untuk semua folder skill (mis. `scaffold-plan`, `clean-code-standards/`)
- **Skill format:** Semua `SKILL.md` wajib punya frontmatter `name:` dan `description:` (YAML) — dibaca agent untuk auto-trigger dan slash commands
- **Command naming:** Prefix `scaffold-` untuk skills yang berperan sebagai perintah alur kerja (mis. `scaffold-plan`, `scaffold-commit`)
- **Bahasa output:** Semua output percakapan agent dalam Bahasa Indonesia; kode & identifier teknis dalam Bahasa Inggris
- **TDD Mandatory:** Siklus Red-Green-Refactor wajib di setiap pembuatan fitur atau perbaikan kode

## External Integrations

| Service | Purpose | Integration Method |
|---|---|---|
| Antigravity IDE & CLI | Platform AI utama | File `.agents/skills/`, `.agents/rules/` |
| Gemini CLI | Target tool CLI sekunder | File `.gemini/commands/`, `.gemini/skills/` |
| Intervals.icu | Integrasi MCP sports coaching | Tools MCP `intervals-icu` |

## Environment Variables

Tidak ada. Repository ini adalah koleksi file konfigurasi statis — tidak ada runtime, server, atau environment variables.

## Key Files

- `.agents/rules/project-standards.md` — Standing rule workspace (bahasa, standar wajib, batasan); di-set **Always On**
- `.agents/rules/project-context.md` — File ini (Context Memory)
- `.agents/skills/technical-constitution/SKILL.md` — Standar teknis arsitektur, testing, keamanan, dan keandalan kode; dirujuk oleh semua skill eksekusi
- `.agents/skills/clean-code-standards/SKILL.md` — Konvensi kode fullstack universal
- `.agents/skills/scaffold-onboard/SKILL.md` — Skill onboarding yang dijalankan pertama kali di project baru

## Known Decisions & Constraints

- **Single Source of Truth:** Folder `command-skills/.agents/skills/` adalah sumber kebenaran mutlak. Direktori global sistem (`~/.gemini/config/skills/`) dihubungkan melalui symlink.
- **Depresiasi Workflows:** Antigravity 2.0 tidak lagi menggunakan format `.agents/workflows/*.md`. Seluruh kemampuan telah diintegrasikan menjadi Skills.
- **Git Tracking:** Repositori dilacak secara privat di GitHub dengan konfigurasi identitas personal (`hadidwirsty` / `m.hadid.2001@gmail.com`).
