# Context Memory — command-skills
_Last updated: 2026-12-03_

## Gambaran Proyek

Repositori ini adalah sumber utama definisi skill dan aturan untuk Antigravity IDE dan CLI. Alur kerja lama di `.agents/workflows/` telah dipindahkan ke skill Antigravity 2.0. Pengguna dapat memanggil skill secara eksplisit dengan `/<nama-skill>`, dan agen dapat memuat skill berdasarkan tugas serta pemicu di `project-standards.md`.

## Stack dan Dependensi

| Komponen | Peran |
|---|---|
| Markdown dengan frontmatter YAML | Definisi 33 skill (22 foundation dan 11 `scaffold-*`), aturan, serta dokumentasi |
| Bash dan Python 3 | Utilitas `unvibe`. Skrip Python memakai pustaka standar |
| Git | Kontrol versi dengan remote `origin` di repositori GitHub `hadidwirsty/command-skills` |

Repositori ini tidak memiliki frontend, backend, database, ORM, manifest paket, lockfile, atau konfigurasi CI. Contoh dan templat untuk Go, TypeScript, dan Python dipakai di proyek tempat skill dijalankan.

## Arsitektur dan Titik Masuk

Setiap skill berdiri sendiri di `.agents/skills/<nama>/`. Agen membaca `SKILL.md` sebagai titik masuk, lalu membuka berkas pendukung yang relevan sesuai rujukan di dalamnya. Direktori `references/` memuat panduan tambahan, `assets/` menyimpan templat dan runner latihan, dan `scripts/` pada `unvibe` berisi utilitas latihan. `sequential-thinking` menyimpan contoh di `resources/`.

`.agents/rules/project-standards.md` menetapkan aturan global **Always On**, termasuk bahasa percakapan, batasan Git, dan pemicu skill otomatis. `.agents/rules/project-context.md` menyimpan konteks repositori dan diperbarui lewat `/scaffold-onboard`.

### Distribusi global

- Skill didistribusikan melalui symlink di `~/.gemini/config/skills/` (Antigravity IDE dan CLI) serta `~/.agents/skills/` (cadangan global).
- `~/.gemini/GEMINI.md` dan `~/.gemini/config/rules/project-standards.md` menunjuk ke `.agents/rules/project-standards.md`.
- Context Memory ini disimpan di repositori. Konfigurasi yang diperiksa tidak mendefinisikan mirror untuk file ini.

## Struktur Direktori

```text
command-skills/
├── .agents/
│   ├── rules/                       Aturan global dan Context Memory
│   └── skills/                      33 definisi skill dengan berkas pendukung sesuai kebutuhan
├── docs/
│   └── TUTORIAL-PENGGUNAAN-SKILLS.md  Panduan alur kerja dan contoh pemanggilan
├── LICENSES/                        Teks lisensi referensi pihak ketiga
├── THIRD_PARTY_NOTICES.md           Atribusi, sumber, dan lisensi referensi
├── README.md                        Indeks skill dan panduan pemasangan
└── .gitignore                       Artefak lokal yang diabaikan Git
```

## Konvensi

- Nama direktori skill memakai `kebab-case`. Skill untuk perintah alur kerja memakai awalan `scaffold-`.
- `SKILL.md` diawali frontmatter YAML dengan `name` yang sesuai dengan direktori dan `description` yang menjelaskan kapan skill dipakai.
- Percakapan agen memakai Bahasa Indonesia. Kode, identifier teknis, dan pesan commit memakai Bahasa Inggris.
- `technical-constitution/SKILL.md` memuat standar arsitektur, pengujian, keamanan, dan keandalan. `clean-code-standards/SKILL.md` memuat konvensi penulisan kode lintas ekosistem. Keduanya berada di `.agents/skills/`.
- Pembuatan fitur dan perbaikan kode mengikuti siklus Red–Green–Refactor. `verification-before-completion` menetapkan pemeriksaan yang mendukung klaim hasil.
- `.agents/rules/project-standards.md` mengatur perlindungan perubahan pengguna dan persetujuan untuk commit atau push.

## Perintah Pengembangan

Tidak ada perintah dev server, build, lint, typecheck, atau test suite di tingkat repositori. Jalankan `git diff --check` untuk memeriksa spasi pada perubahan yang belum masuk staging.

Utilitas berikut dijalankan dari root repositori untuk latihan `unvibe`. Ganti argumen dalam huruf kapital dengan jalur file atau direktori latihan.

| Perintah | Fungsi |
|---|---|
| `bash .agents/skills/unvibe/scripts/quick_validate.sh DIREKTORI_LATIHAN` | Periksa struktur latihan tunggal atau bertahap. |
| `python3 .agents/skills/unvibe/scripts/render_notes.py --config KONFIG_JSON` | Tulis Markdown ke stdout. Arahkan hasilnya ke `notes.md` di direktori latihan. |
| `python3 .agents/skills/unvibe/scripts/update_index.py --notes JALUR_NOTES_MD` | Buat atau perbarui `.unvibe/INDEX.md` dari frontmatter `notes.md`. Gunakan `--index` untuk menentukan lokasi indeks. |

Dari direktori latihan yang sudah dibuat, `./run.sh` menjalankan pengujian dengan runner latihan yang sesuai (Vitest, `go test`, atau pytest). Dependensi runner mengikuti lingkungan proyek tempat latihan dibuat.

## Lingkungan dan Integrasi

Repositori tidak memerlukan variabel lingkungan. `.gitignore` mengecualikan `.env`, `.env.*`, `.mentor/`, `docs/plans/`, dan `docs/debugging/`.

README mencatat `running-coach-analysis` dan `training-load-analysis` sebagai skill global yang memakai MCP Intervals.icu. Keduanya berada di instalasi Antigravity global, di luar 33 skill yang dilacak di repositori.

Catatan dari Context Memory sebelumnya menyebut identitas Git personal `hadidwirsty`. Identitas commit berasal dari konfigurasi Git lokal.
