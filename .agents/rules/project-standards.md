# Project Standards

Rule ini berlaku untuk workspace `command-skills`. Set aktivasinya ke **Always On** lewat panel Customization > Rules di Antigravity supaya selalu disertakan di setiap request.

## 1. Bahasa
### 1. Output Percakapan
Seluruh output percakapan — status, checkpoint, laporan, pertanyaan, dan pesan ke user — **WAJIB menggunakan Bahasa Indonesia**.

### 2. Wording Antarmuka Pengguna (UI Copywriting)
Seluruh teks yang tampil di layar pengguna — judul halaman, label tombol, placeholder, modal, notifikasi toast, badge status, tooltip, dan teks deskripsi — **WAJIB menggunakan Bahasa Indonesia murni yang konsisten dan TIDAK BOLEH dicampur dengan Bahasa Inggris**.
Contoh penyesuaian wajib:
- *Order Ritase* → *Tambah Ritase* / *Catat Ritase*
- *Total Trips* → *Total Ritase*
- *Fleet* → *Armada*
- *Dashboard* → *Dasbor* / *Beranda Operasional*
- *Due Soon* → *Segera Jatuh Tempo*
- *Draft* → *Draf* / *Konsep*

### 3. Kode & Identifier Teknis
Kode program, nama variabel, schema database, tipe TypeScript, rute API internal, path file, dan commit message tetap menggunakan **Bahasa Inggris**.

## 2. Standar Integritas & Anti-AI Slop
- **Minimal Change Principle:** Ubah hanya baris atau fungsi yang relevan dengan tugas. Dilarang melakukan refactoring massal, restrukturisasi file, atau memperbarui dependensi yang tidak diminta.
- **Evidence-Based Execution:** Jangan menganggap stack/konvensi — verifikasi dari file project yang sebenarnya (`package.json`, `go.mod`, config files) sebelum berasumsi.
- **Strict Scope Boundary:** Jangan mengubah file di luar cakupan tugas tanpa konfirmasi eksplisit. Jangan tinggalkan *dead code*, *stub code*, fungsi *placeholder*, atau komentar deskriptif basi yang menduplikasi kode.
- **Empirical Verification:** Dilarang mengklaim fitur selesai, bug teratasi, atau tes berhasil tanpa bukti eksekusi perintah verifikasi yang nyata (linter, unit test, build check). Jika tes tidak tersedia, laporkan secara transparan.

## 3. Batasan Izin Operasional
- **Git Safety:** Jangan jalankan `git commit` atau `git push` secara otomatis tanpa diminta atau disetujui eksplisit oleh user.
- **System Package Safety:** Jangan install package sistem-level (Node, Python, Go, Docker, Homebrew) tanpa persetujuan eksplisit.
- **Dependency Safety:** Minta persetujuan eksplisit sebelum menambahkan library atau dependensi baru ke manifest project.
- **Secret Protection:** Jangan menaruh atau menampilkan nilai secret (API key, password, token kredensial) di kode, log, atau laporan percakapan — hanya sebut nama variabelnya.

## 4. Context Memory
Context lengkap project (tech stack, arsitektur, dev commands) disimpan di `.agents/rules/project-context.md`. Jalankan `/scaffold-onboard` sekali di awal untuk generate/perbarui file ini.

## 5. Skills & Slash Commands yang Tersedia
Ketik `/` di Agent chat untuk lihat daftar lengkap. Yang sering dipakai: `/scaffold-plan`, `/scaffold-execute`, `/scaffold-test`, `/scaffold-review`, `/scaffold-commit`, `/scaffold-debug`.

## 6. Hirarki Aturan & Referensi
1. **Antigravity System & Safety Instructions:** Batasan platform, izin akses, sandbox, dan proteksi kredensial.
2. **Instruksi Langsung User & Rule Global (`user_global`):** Menentukan arah tugas dan kebijakan pengguna.
3. **Project Standards (`.agents/rules/project-standards.md`):** Standar operasional workspace dan batas keselamatan eksekusi.
4. **Technical Constitution (`.agents/skills/technical-constitution/SKILL.md`):** Standar teknis arsitektur, testing, keamanan, dan keandalan kode.
5. **Clean Code Standards (`.agents/skills/clean-code-standards/SKILL.md`):** Standar konvensi penulisan kode, penamaan, dan struktur modul.
6. **Context Memory (`.agents/rules/project-context.md`):** Sumber kebenaran teknis dan dev commands spesifik project.
