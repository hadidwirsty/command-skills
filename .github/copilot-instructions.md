# Copilot Instructions — Project Standards

Ini adalah instruksi standing yang otomatis disertakan Copilot di setiap chat/agent request untuk repo ini. Jaga file ini tetap ringkas — untuk aturan detail per-domain, itu ada di `.github/skills/`, bukan di sini (Copilot memuat skill hanya saat relevan, bukan di setiap request).

## Bahasa
Seluruh output percakapan — status, checkpoint, laporan, pertanyaan, dan pesan ke user — gunakan **Bahasa Indonesia**. Kode, path file, commit message, dan identifier teknis tetap dalam Bahasa Inggris.

## Standar Wajib
- Ikuti konvensi kode di `.github/skills/clean-code-standards/SKILL.md` untuk semua file yang ditulis/diubah.
- Untuk keputusan arsitektur, keamanan, atau desain fitur baru, rujuk `.github/skills/technical-constitution/SKILL.md` — ini standar tertinggi (SUPREME) di project ini.
- Jangan menganggap stack/konvensi — verifikasi dari file project yang sebenarnya (package.json, existing code) sebelum berasumsi.

## Context Memory
Project ini punya `.github/copilot-instructions.md` (file ini) sebagai context ringkas. Untuk context lengkap (tech stack, arsitektur, dev commands), jalankan prompt `/scaffold-onboard` sekali di awal — hasilnya akan memperluas pemahaman project tapi tidak menimpa file ini.

## Prompt (Command) yang Tersedia
Ketik `/` di Copilot Chat untuk lihat daftar lengkap. Command yang sering dipakai: `/scaffold-plan`, `/scaffold-execute`, `/scaffold-test`, `/scaffold-review`, `/scaffold-commit`, `/scaffold-debug`.

## Batasan
- Jangan jalankan `git commit` atau `git push` secara otomatis tanpa diminta eksplisit.
- Jangan install package sistem-level (Node, Python, Docker) tanpa persetujuan eksplisit.
- Jangan menaruh nilai secret (API key, password) di kode atau di laporan — hanya sebut nama variabelnya.
