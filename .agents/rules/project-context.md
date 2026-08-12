# Context Memory — command-skills
_Last updated: 2026-08-06_

## Project Overview
Repository **sumber master (template)** berisi custom commands, skills, workflows, dan prompt files untuk empat AI coding tool: Claude Code, GitHub Copilot (VS Code), Gemini CLI, dan Antigravity. Tidak ada kode program di sini — isinya murni file konfigurasi/instruksi AI agent. Developer meng-copy atau meng-symlink folder ini ke project development mereka untuk mendapatkan standar kerja, workflow, dan skill AI yang konsisten.

## Tech Stack

| Category | Tool / Format | Keterangan |
|---|---|---|
| Language | Markdown + TOML + YAML | Format file utama; tidak ada kode program |
| Claude Code commands | `.claude/commands/scaffold/*.md` | Frontmatter YAML + body Markdown; dipanggil `/scaffold:nama` |
| Claude Code skills | `.claude/skills/*/SKILL.md` | Frontmatter `name`/`description` + body instruksi |
| GitHub Copilot prompts | `.github/prompts/*.prompt.md` | Frontmatter `mode: agent` + `${input:args:...}` |
| GitHub Copilot skills | `.github/skills/*/SKILL.md` | Format identik dengan Claude Code skills |
| Copilot instructions | `.github/copilot-instructions.md` | Always-on standing instructions |
| Gemini CLI commands | `.gemini/commands/scaffold/*.toml` | TOML dengan key `description` dan `prompt`; dipanggil `/scaffold:nama` |
| Gemini CLI skills | `.gemini/skills/*/SKILL.md` | Format identik dengan Claude Code skills |
| Antigravity workflows | `.agents/workflows/*.md` | Markdown polos; dipanggil `/scaffold-nama` |
| Antigravity skills | `.agents/skills/*/SKILL.md` | Format identik dengan Claude Code skills |
| Antigravity rules | `.agents/rules/*.md` | Always-on standing rules per workspace |
| Version Control | Git | `.gitignore` meng-exclude `.claude/`, `.gemini/`, `.agents/` dari commit |

## Architecture

**Style:** Multi-tool configuration repository — satu sumber kebenaran (source of truth) untuk empat AI coding tool yang berbeda.

Setiap tool mendapat folder sendiri dengan format file yang sesuai konvensi tool tersebut. Isi instruksi (workflow, langkah kerja, constraint) **tidak diubah** antar tool — hanya pembungkus/sintaks-nya yang diadaptasi per ekosistem. 9 skill dan 14 workflow tersedia di semua empat tool secara paralel.

**Distribusi:** Developer meng-deploy template ini ke project target via:
- **Opsi A** — `cp -r` (salinan independen, bisa dikustomisasi per project)
- **Opsi B** — `ln -s` symlink (tetap sinkron dengan sumber master, tapi perubahan berdampak ke semua project)
- **Opsi C** — copy per-file selektif

## Directory Structure

```
command-skills/
├── .claude/                    → Claude Code (CLI & VS Code extension)
│   ├── commands/scaffold/      → 14 command (.md), format: frontmatter YAML + body Markdown
│   └── skills/                 → 9 skill (dir/SKILL.md), auto-trigger berbasis deskripsi
├── .gemini/                    → Gemini CLI (juga dibaca Antigravity IDE versi lama)
│   ├── commands/scaffold/      → 14 command (.toml), format: key `description` + `prompt`
│   └── skills/                 → 9 skill, format identik dengan .claude/skills/
├── .github/                    → GitHub Copilot (VS Code, Visual Studio, JetBrains)
│   ├── copilot-instructions.md → Always-on instructions (setara CLAUDE.md ringkas)
│   ├── prompts/                → 14 command (.prompt.md), frontmatter mode:agent
│   └── skills/                 → 9 skill, format identik dengan .claude/skills/
├── .agents/                    → Antigravity (IDE, 2.0 desktop, CLI)
│   ├── rules/                  → Standing rules per workspace
│   │   ├── project-standards.md → Always-on rule (bahasa, standar, batasan)
│   │   └── project-context.md  → Context Memory ini (ditulis oleh /scaffold-onboard)
│   ├── skills/                 → 9 skill, format identik dengan .claude/skills/
│   └── workflows/              → 14 workflow (.md), markdown polos tanpa frontmatter
├── PANDUAN-INSTALASI.md        → Cara deploy ke project baru (copy/symlink)
├── PANDUAN-PENGGUNAAN-HARIAN.md → Cara pakai command & skill sehari-hari
├── PANDUAN-GEMINI-ANTIGRAVITY.md → Setup khusus Gemini CLI & Antigravity
├── PANDUAN-COPILOT.md          → Setup khusus GitHub Copilot
├── PANDUAN-SETUP-GLOBAL-LOKAL.md → Panduan pasang global (sekali) vs lokal (per project)
├── PANDUAN-SKILLS-DI-COWORK.md → Cara upload skill ke Claude.ai (web/desktop)
└── .gitignore                  → Exclude .claude/, .gemini/, .agents/ (config personal)
```

## Code Conventions

- **File naming:** `kebab-case` untuk semua file (mis. `scaffold-plan.md`, `clean-code-standards/`)
- **Skill format:** Semua SKILL.md wajib punya frontmatter `name:` dan `description:` (YAML) — ini yang dibaca agent untuk auto-trigger
- **Command naming:** Prefix `scaffold-` untuk semua command/workflow (mis. `scaffold-plan`, `scaffold-commit`)
- **Konten instruksi:** Tidak diubah antar tool — hanya pembungkus/sintaks yang diadaptasi
- **Bahasa output:** Semua output percakapan agent dalam Bahasa Indonesia; kode & identifier teknis dalam Bahasa Inggris
- **Batas ukuran file Antigravity:** Maks 12.000 karakter per file Rules/Workflows — file terbesar (`scaffold-execute`) ~10.454 karakter
- **Argumen command:** Claude/Gemini pakai `$ARGUMENTS`/`{{args}}`; Copilot pakai `${input:args:...}`; Antigravity — argumen terbaca otomatis tanpa sintaks khusus

## External Integrations

| Service | Purpose | Integration Method |
|---|---|---|
| Claude Code | Target tool utama | File `.claude/commands/`, `.claude/skills/` |
| GitHub Copilot | Target tool kedua | File `.github/prompts/`, `.github/skills/`, `.github/copilot-instructions.md` |
| Gemini CLI | Target tool ketiga (enterprise/API) | File `.gemini/commands/`, `.gemini/skills/` |
| Antigravity | Target tool keempat (IDE, 2.0, CLI) | File `.agents/workflows/`, `.agents/skills/`, `.agents/rules/` |
| Claude.ai (Cowork/web) | Upload skill manual | ZIP folder skill → upload di Customize > Skills |

## Environment Variables

Tidak ada. Repository ini adalah koleksi file konfigurasi statis — tidak ada runtime, server, atau environment variables.

## Development Commands

| Action | Command |
|---|---|
| Deploy ke project baru (copy) | `cp -r .claude .gemini .github .agents /path/to/project/` |
| Deploy global Antigravity | `cp -r .agents/skills/* ~/.gemini/config/skills/ && cp .agents/workflows/*.md ~/.gemini/config/global_workflows/` |
| Deploy global Claude Code | `cp -r .claude/skills/* ~/.claude/skills/ && cp -r .claude/commands/scaffold ~/.claude/commands/` |
| Deploy global Gemini CLI | `cp -r .gemini/skills/* ~/.gemini/skills/ && cp -r .gemini/commands/scaffold ~/.gemini/commands/` |
| Lihat daftar workflow | Ketik `/` di Antigravity IDE agent chat |

## Key Files

- `.agents/rules/project-standards.md` — Standing rule workspace (bahasa, standar wajib, batasan); harus di-set **Always On** di panel Customization Antigravity
- `.agents/rules/project-context.md` — File ini; Context Memory ditulis oleh `/scaffold-onboard`
- `.agents/skills/technical-constitution/SKILL.md` — Standar tertinggi (SUPREME); dirujuk semua workflow lain
- `.agents/skills/clean-code-standards/SKILL.md` — Konvensi kode fullstack
- `.agents/workflows/scaffold-onboard.md` — Workflow pertama yang dijalankan di project baru
- `.gitignore` — Exclude `.claude/`, `.gemini/`, `.agents/`, `GEMINI.md`, `CLAUDE.md` dari commit

## Known Decisions & Constraints

- **Repo ini sendiri di-exclude dari git:** `.gitignore` meng-exclude `.claude/`, `.gemini/`, `.agents/` — jadi perubahan di folder-folder itu tidak akan ter-commit. Kalau mau track perubahan command/skill, hapus baris terkait dari `.gitignore`.
- **`GEMINI.md` adalah Global Rule Antigravity, bukan Context Memory:** Di ekosistem Antigravity, `GEMINI.md` di root project dibaca sebagai global rule (injected ke semua workspace). Context Memory per-workspace disimpan di `.agents/rules/project-context.md` (file ini).
- **Antigravity vs Gemini CLI:** Antigravity (produk baru Google per Juni 2026) berbeda dari Gemini CLI — lokasi folder berbeda, format command berbeda (`.md` vs `.toml`), sintaks namespace berbeda (`scaffold-nama` vs `scaffold:nama`). Keduanya didukung paralel di repo ini.
- **Tidak ada CI/CD:** Repo ini tidak perlu build, test, atau deploy pipeline — semua file statis.
- **Tidak ada dependency manager:** Tidak ada `package.json`, `go.mod`, atau sejenisnya — bukan project kode program.
- **Format skill identik di semua tool:** Isi `SKILL.md` sama persis di `.claude/`, `.github/`, `.gemini/`, dan `.agents/` — kalau update satu, update semua secara manual (tidak ada sinkronisasi otomatis kecuali pakai symlink).
