# Project Standards

Rule ini dimuat sebagai aturan global pengguna (`user_global`) dan berlaku di semua workspace. Set aktivasinya ke **Always On** lewat panel Customization > Rules di Antigravity supaya selalu disertakan di setiap request.

## 1. Bahasa
### 1. Output Percakapan
Seluruh output percakapan — status, checkpoint, laporan, pertanyaan, dan pesan ke user — **WAJIB menggunakan Bahasa Indonesia**.

### 2. Wording Antarmuka Pengguna (UI Copywriting)
Untuk aplikasi berbahasa Indonesia, seluruh teks yang tampil di layar pengguna — judul halaman, label tombol, placeholder, modal, notifikasi toast, badge status, tooltip, dan teks deskripsi — **WAJIB menggunakan Bahasa Indonesia murni yang konsisten dan TIDAK BOLEH dicampur dengan Bahasa Inggris**.
Contoh penyesuaian wajib:
- *Dashboard* → *Dasbor* / *Beranda Operasional*
- *Due Soon* → *Segera Jatuh Tempo*
- *Draft* → *Draf* / *Konsep*

### 3. Kode & Identifier Teknis
Kode program, nama variabel, schema database, tipe TypeScript, rute API internal, path file, dan commit message tetap menggunakan **Bahasa Inggris**. Nama branch, SHA commit, log terminal, dan payload JSON tetap dalam bentuk aslinya.

## 2. Standar Integritas & Anti-AI Slop
- **Perubahan minimal.** Batasi perubahan pada hasil yang diminta. Gunakan pola, helper, dan dependensi yang sudah tersedia jika cocok. Tambahan abstraksi harus menyelesaikan kebutuhan nyata dalam perubahan ini.
- **Bukti dari workspace.** Anggap Context Memory sebagai peta awal. Konfirmasi path, simbol, kontrak, versi dependensi, dan perintah yang menentukan keputusan dari source, tipe, manifest, lockfile, atau konfigurasi aktif. Tandai asumsi yang masih memengaruhi keputusan.
- **Batas cakupan.** Jangan perluas tugas tanpa persetujuan pengguna. Periksa perubahan sendiri untuk kode mati, placeholder, fallback yang menyembunyikan error, dan komentar yang mengulang kode.
- **Klaim berdasarkan hasil.** Gunakan `verification-before-completion` untuk melaporkan hasil pemeriksaan aktual, kegagalan, dan keterbatasan.

## 3. Batasan Izin Operasional
- **Git Safety & Working Tree Protection:**
  - Perlakukan seluruh perubahan di working tree sebagai milik pengguna atau proses lain. Dilarang membatalkan, menghapus, atau menimpa perubahan yang belum di-commit hanya demi membuat working tree bersih (`git status` bersih bukan bukti bahwa tidak terjadi kehilangan perubahan).
  - Operasi Git destruktif (`git restore`, `git reset --hard`, `git clean`, `git checkout --`) DILARANG KERAS kecuali ada persetujuan spesifik dan terpisah dari pengguna setelah menampilkan daftar file terdampak dan konsekuensinya. Persetujuan menjalankan suatu workflow BUKAN persetujuan untuk tindakan destruktif.
  - Jangan jalankan `git commit` atau `git push` secara otomatis tanpa diminta atau disetujui eksplisit oleh user.
  - Jika terjadi perubahan konkuren di working tree selama tugas berlangsung, pertahankan perubahan tersebut dan laporkan kondisinya secara transparan.
- **System Package Safety:** Jangan install package sistem-level (Node, Python, Go, Docker, Homebrew) tanpa persetujuan eksplisit.
- **Dependency Safety:** Minta persetujuan eksplisit sebelum menambahkan library atau dependensi baru ke manifest project.
- **Secret Protection:** Jangan menaruh atau menampilkan nilai secret (API key, password, token kredensial) di kode, log, atau laporan percakapan — hanya sebut nama variabelnya.

## 4. Context Memory
Context lengkap project (tech stack, arsitektur, dev commands) disimpan di `.agents/rules/project-context.md`. Jalankan `/scaffold-onboard` sekali di awal untuk generate/perbarui file ini.

## 5. Pemicu Skill

Sebelum memulai tugas non-trivial atau berpindah fase kerja, rujuk `using-agent-skills` dan `using-superpowers` untuk memilih lalu membaca `SKILL.md` dari semua skill yang relevan (termasuk `antislop` untuk pekerjaan UI), kemudian sebutkan secara singkat daftar skill yang dimuat sebelum mengeksekusi langkah pertama.

Muat command yang diminta pengguna. Pilih skill pendukung dari tabel berdasarkan fase tugas dan perubahan yang nyata. Jika satu skill menyediakan tabel referensi, buka bagian yang relevan.

| Kondisi | Skill |
|---|---|
| Perlu memahami konvensi kode atau memeriksa temuan terkait konvensi | `clean-code-standards` |
| Menilai dampak arsitektur, error handling, konfigurasi, keamanan, atau keandalan | `technical-constitution` |
| Mengubah kontrak request/response API atau menemukan ketidaksinkronan kontrak | `api-contract-sync` |
| Mendesain, mengubah, atau meninjau skema, migrasi, atau indeks | `database-design` |
| Merancang tampilan visual atau UI copy | `frontend-design` |
| Mengimplementasikan perubahan perilaku dengan skenario yang bisa diuji otomatis | `test-driven-development` |
| Ada ketidakpastian dokumentasi, API pustaka, atau contoh implementasi | `knowledge-searching` |
| Memerlukan penalaran bertahap untuk keputusan kompleks dengan beberapa dependensi | `sequential-thinking` |
| Meminta review independen atau mengevaluasi feedback yang diterima | `requesting-code-review` saat meminta, `receiving-code-review` saat menerima |
| Akan melaporkan pekerjaan selesai, perbaikan berhasil, atau hasil pemeriksaan | `verification-before-completion` |

## 6. Skills & Slash Commands yang Tersedia
Ketik `/` di Agent chat untuk lihat daftar lengkap. Yang sering dipakai: `/scaffold-plan`, `/scaffold-execute`, `/scaffold-review`, `/scaffold-commit`, `/scaffold-debug`.

## 7. Hirarki Aturan & Referensi
1. **Antigravity System & Safety Instructions:** Batasan platform, izin akses, sandbox, dan proteksi kredensial.
2. **Instruksi Langsung User & Rule Global (`user_global`):** Menentukan arah tugas dan kebijakan pengguna.
3. **Project Standards (`.agents/rules/project-standards.md`):** Standar operasional workspace dan batas keselamatan eksekusi.
4. **Technical Constitution (`.agents/skills/technical-constitution/SKILL.md`):** Standar teknis arsitektur, testing, keamanan, dan keandalan kode.
5. **Clean Code Standards (`.agents/skills/clean-code-standards/SKILL.md`):** Standar konvensi penulisan kode, penamaan, dan struktur modul.
6. **Context Memory (`.agents/rules/project-context.md`):** Sumber kebenaran teknis dan dev commands spesifik project.
