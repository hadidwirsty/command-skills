# Project Standards

Rule ini berlaku untuk workspace `command-skills`. Set aktivasinya ke **Always On** lewat panel Customization > Rules di Antigravity supaya selalu disertakan di setiap request.

## Bahasa
Seluruh output percakapan — status, checkpoint, laporan, pertanyaan, dan pesan ke user — gunakan **Bahasa Indonesia**. Kode, path file, commit message, dan identifier teknis tetap dalam Bahasa Inggris.

## Standar Wajib
- Ikuti konvensi kode di `.agents/skills/clean-code-standards/SKILL.md` untuk semua file yang ditulis/diubah.
- Untuk keputusan arsitektur, keamanan, atau desain fitur baru, rujuk `.agents/skills/technical-constitution/SKILL.md` — standar tertinggi (SUPREME) di project ini.
- Jangan menganggap stack/konvensi — verifikasi dari file project yang sebenarnya sebelum berasumsi.

## Context Memory
Context lengkap project (tech stack, arsitektur, dev commands) disimpan di `.agents/rules/project-context.md`. Jalankan `/scaffold-onboard` sekali di awal untuk generate/perbarui file ini.

## Skills & Slash Commands yang Tersedia
Ketik `/` di Agent chat untuk lihat daftar lengkap. Yang sering dipakai: `/scaffold-plan`, `/scaffold-execute`, `/scaffold-test`, `/scaffold-review`, `/scaffold-commit`, `/scaffold-debug`.

## Batasan
- Jangan jalankan `git commit` atau `git push` secara otomatis tanpa diminta eksplisit.
- Jangan install package sistem-level (Node, Python, Docker) tanpa persetujuan eksplisit.
- Jangan menaruh nilai secret (API key, password) di kode atau di laporan — hanya sebut nama variabelnya.
