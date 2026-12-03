# 📘 Tutorial Lengkap Penggunaan Seluruh Skills — Antigravity 2.0

Panduan ini adalah referensi operasional master untuk seluruh **33 Skills di repositori `command-skills`** (+ 2 skills analisis olahraga global) yang terpasang pada lingkungan **Antigravity IDE & CLI**.

---

## 🧭 Daftar Isi
1. [Arsitektur & Prinsip Zero Manual Invocation](#1-arsitektur--prinsip-zero-manual-invocation)
2. [Alur Siklus Hidup Standar (SDLC Flow)](#2-alur-siklus-hidup-standar-sdlc-flow)
3. [Panduan Operasional 11 Alur Kerja (`scaffold-*` Skills)](#3-panduan-operasional-11-alur-kerja-scaffold--skills)
4. [Panduan 10 Process & Discipline Skills](#4-panduan-10-process--discipline-skills)
5. [Panduan 12 Technical Foundation Skills](#5-panduan-12-technical-foundation-skills)
6. [Panduan 2 Domain Sports Coaching Skills](#6-panduan-2-domain-sports-coaching-skills)
7. [Strategi Duet Model AI (Gemini Flash & Claude Thinking)](#7-strategi-duet-model-ai)

---

## 🏛️ 1. Arsitektur dan Pemicu Skill

* **Single Source of Truth:** Seluruh skills bersumber dari [`.agents/skills/`](../.agents/skills).
* **Pemicu skill pendukung.** Panggil command yang sesuai. Agen memilih skill pendukung dari tabel pemicu di `.agents/rules/project-standards.md` sesuai jenis pekerjaan.
* **Bahasa Percakapan:** Seluruh interaksi, status, kuis, pertanyaan klarifikasi, dan laporan disajikan dalam **Bahasa Indonesia**. Kode dan nama file tetap dalam Bahasa Inggris.

---

## 🔄 2. Alur Siklus Hidup Standar (SDLC Flow)

Untuk setiap pengembangan fitur baru atau perbaikan besar, ikuti urutan 6 tahap standar:

```
[1. ONBOARDING]       ➜  /scaffold-onboard     (1x di awal proyek baru)
        ↓
[2. BRAINSTORMING]    ➜  /scaffold-brainstorm  (Eksplorasi ide ➔ docs/specs/YYYY-MM-DD-*-design.md)
        ↓
[3. PLANNING]         ➜  /scaffold-plan        (Uraikan desain ➔ docs/plans/YYYY-MM-DD-*-1.md)
        ↓
[4. EXECUTION]        ➜  /scaffold-execute     (Eksekusi batch dan verifikasi sesuai risiko)
        ↓
[5. CODE REVIEW]      ➜  /scaffold-review      (Tinjau regresi dan risiko pada diff)
        ↓
[6. FINISH & COMMIT]  ➜  /scaffold-finish      (Verifikasi Tes Akhir ➔ Merge / PR ➔ /scaffold-commit)
```

---

## 🛠️ 3. Panduan Operasional 11 Alur Kerja (`scaffold-*` Skills)

### 🟢 Tahap Inisialisasi & Perancangan

#### 1. `scaffold-onboard`
* **Fungsi:** Menjelajahi repositori baru secara mandiri dan membuat file Context Memory (`.agents/rules/project-context.md`).
* **Kapan Dipakai:** 1x saat pertama kali membuka repositori proyek baru.
* **Contoh Prompt:**
  ```text
  /scaffold-onboard
  ```
* **Skills Otomatis Dimuat:** `technical-constitution`, `using-superpowers`, `knowledge-searching`.
* **Deliverable:** `.agents/rules/project-context.md` (Peta arsitektur, dependencies, dev commands).

---

#### 2. `scaffold-brainstorm`
* **Fungsi:** Mendiskusikan ide fitur baru secara kolaboratif sebelum menulis kode. AI dilarang koding langsung (*hard-gate*) hingga dokumen desain disetujui.
* **Kapan Dipakai:** Sebelum memulai pekerjaan kreatif apa pun (fitur baru, desain UI, arsitektur baru).
* **Contoh Prompt Nyata:**
  ```text
  /scaffold-brainstorm Saya ingin menambahkan webhook sinkronisasi otomatis data aktivitas lari dari Intervals.icu ke database lokal kita.
  ```
* **Skills Otomatis Dimuat:** `brainstorming`, `sequential-thinking`, `clean-code-standards`.
* **Deliverable:** Dokumen spesifikasi desain disetujui di `docs/specs/YYYY-MM-DD-<fitur>-design.md`.

---

#### 3. `scaffold-plan`
* **Fungsi:** Mengurai desain menjadi tugas dengan hasil yang bisa diamati, area kode, dependensi, dan cara verifikasi. Untuk fitur fullstack, satu tugas bisa mencakup jalur UI, API, dan penyimpanan yang menghasilkan satu perilaku.
* **Kapan Dipakai:** Setelah dokumen desain dari `/scaffold-brainstorm` disetujui.
* **Contoh Prompt:**
  ```text
  /scaffold-plan
  ```
* **Skill pendukung.** Gunakan panduan kontrak atau database jika area tersebut berubah. Gunakan panduan riset saat ada ketidakpastian.
* **Deliverable:** File rencana implementasi di `docs/plans/YYYY-MM-DD-<fitur>-1.md`.

---

### 🔵 Tahap Eksekusi & Pengujian

#### 4. `scaffold-execute`
* **Fungsi:** Melanjutkan rencana dari tugas pertama yang siap dikerjakan. Ukuran bawaan batch adalah tiga tugas. Jika Anda meminta seluruh plan, agen melanjutkan antarbatch tanpa perintah ulang.
* **Kapan Dipakai:** Ketika file plan di `docs/plans/` sudah siap dieksekusi.
* **Contoh Prompt:**
  ```text
  /scaffold-execute Lanjutkan docs/plans/2026-09-12-sync-intervals-1.md sampai selesai.
  ```
* **Verifikasi.** Pilih pemeriksaan sesuai dampak. Untuk dialog, cek keyboard dan fokus. Untuk layout, gunakan viewport yang terkait. Untuk perubahan API, cek handler dan consumer.
* **Deliverable.** Tugas ditandai `[x]` setelah kriteria penerimaannya terpenuhi. Bukti pemeriksaan, hambatan, dan langkah berikutnya dicatat pada bagian `## Progres` di plan yang sama.

---

### 🟡 Tahap Peninjauan Kualitas & Keamanan

#### 5. `scaffold-review`
* **Kapan Dipakai:** Sebelum merge ke branch utama atau setelah menyelesaikan batch implementasi major.
* **Contoh Prompt:**
  ```text
  /scaffold-review
  ```
* **Cakupan.** Tinjau PR terhadap merge base atau periksa perubahan lokal staged, unstaged, dan file baru yang relevan. Muat panduan domain sesuai temuan.
* **Deliverable.** Temuan terurut berdasarkan dampak, dengan lokasi, skenario pemicu, arah perbaikan, dan apakah perlu diperbaiki sebelum merge. Jika ada plan atau spesifikasi, gunakan kriteria penerimaannya sebagai dasar review.

---

#### 6. `scaffold-security-review`
* **Fungsi:** Melakukan audit keamanan terstruktur terhadap git diff atau file terpilih berdasarkan OWASP Top 10.
* **Kapan Dipakai:** Sebelum merilis fitur yang menangani input user, autentikasi, token, atau data sensitif.
* **Contoh Prompt:**
  ```text
  /scaffold-security-review
  ```
* **Skills Otomatis Dimuat:** `technical-constitution`.
* **Deliverable:** Laporan audit keamanan (SQL injection check, sanitasi input, token leakage check).

---

#### 7. `scaffold-deps-audit`
* **Fungsi:** Memindai paket dependensi pihak ketiga untuk mendeteksi kerentanan keamanan (*vulnerabilities*) dan versi usang.
* **Kapan Dipakai:** Pemeliharaan rutin dependencies bulanan.
* **Contoh Prompt:**
  ```text
  /scaffold-deps-audit
  ```
* **Skills Otomatis Dimuat:** `technical-constitution`.
* **Deliverable:** Laporan kesehatan package manager dan rekomendasi patch bertahap.

---

#### 8. `scaffold-profile`
* **Fungsi:** Menganalisis bottleneck performa, alokasi memori, query N+1, atau pemborosan siklus CPU.
* **Kapan Dipakai:** Saat aplikasi terasa lambat, lag, atau menghasilkan konsumsi memori tinggi.
* **Contoh Prompt:**
  ```text
  /scaffold-profile src/workers/data-exporter.ts
  ```
* **Skills Otomatis Dimuat:** `technical-constitution`.
* **Deliverable:** Laporan profiling performa dan langkah optimasi konkret.

---

### 🟣 Tahap Finalisasi Branch & Integrasi Git

#### 9. `scaffold-finish`
* **Fungsi:** Mengakhiri siklus pengerjaan branch secara aman: verifikasi seluruh test suite lulus, menyajikan menu pilihan integrasi, dan merapikan workspace.
* **Kapan Dipakai:** Ketika seluruh fitur selesai dan siap diintegrasikan.
* **Contoh Prompt:**
  ```text
  /scaffold-finish
  ```
* **Skills Otomatis Dimuat:** `finishing-a-development-branch`, `verification-before-completion`.
* **Deliverable:** Eksekusi integrasi (Merge lokal / Buat Pull Request / Simpan branch) dan pembersihan worktree.

---

#### 10. `scaffold-commit`
* **Fungsi:** Memeriksa perubahan di git staging dan menghasilkan pesan commit sesuai standar Conventional Commits.
* **Kapan Dipakai:** Sebelum membuat git commit.
* **Contoh Prompt:**
  ```text
  /scaffold-commit
  ```
* **Skills Otomatis Dimuat:** `clean-code-standards`, `verification-before-completion`.
* **Deliverable:** Pesan commit presisi (contoh: `feat(auth): add refresh token rotation mechanism`).

---

### 🔴 Investigasi, Edukasi, & Manajemen Harian

#### 11. `scaffold-debug`
* **Fungsi:** Menyelidiki akar masalah bug sulit (*race condition*, *memory leak*, *flaky test*) secara ilmiah tanpa tebak-tebakan.
* **Kapan Dipakai:** Saat terjadi bug rumit di sistem.
* **Contoh Prompt:**
  ```text
  /scaffold-debug Mengapa kalkulasi TSS mingguan di dashboard berbeda 15 poin dari data Intervals.icu?
  ```
* **Skills Otomatis Dimuat:** `debugging-protocol`, `sequential-thinking`, `test-driven-development`, `verification-before-completion`, `technical-constitution`.
* **Deliverable:** Dokumen investigasi hipotesis, tes reproduksi kegagalan (RED), dan perbaikan terverifikasi (GREEN).

---


## 🛡️ 4. Panduan 10 Process & Discipline Skills

Skill-skill ini adalah **aturan perilaku dan kedisiplinan otomatis** yang menjaga AI tetap bekerja seperti software engineer senior:

1. **`test-driven-development`** — Memaksa siklus Red ➔ Green ➔ Refactor. Menolak menulis kode sebelum ada unit test yang gagal.
2. **`verification-before-completion`** — Melarang AI menyatakan "selesai" tanpa melampirkan bukti output terminal (exit code 0).
3. **`brainstorming`** — Menahan AI agar tidak langsung menulis kode sebelum use case dan desain disepakati bersama user.
4. **`finishing-a-development-branch`** — Prosedur 6 langkah standar untuk integrasi cabang (verifikasi tes, pilihan merge/PR, dan pembersihan).
5. **`subagent-driven-development`** — Menugaskan pekerjaan independen ke Subagent Engine bawaan Antigravity.
6. **`requesting-code-review`** — Panduan meminta peninjauan kode berbasis commit SHA diff yang jelas.
7. **`receiving-code-review`** — Protokol menerima masukan review secara objektif dan berbasis bukti teknis tanpa basa-basi.
8. **`executing-plans`** — Panduan mengeksekusi rencana teknis dalam batch bertahap dengan review checkpoint.
9. **`using-superpowers`** — Aturan bootstrap yang memastikan skill yang tepat selalu aktif sebelum tindakan diambil.
10. **`writing-skills`** — Standar TDD untuk penulisan dan pengujian skill baru dalam format Antigravity 2.0.

---

## 🏛️ 5. Panduan 12 Technical Foundation Skills

Skill-skill ini menetapkan **standar mutu teknis, keamanan, dan arsitektur** pada kode yang dihasilkan:

1. **`clean-code-standards`** — Konvensi penamaan, urutan import, dan struktur internal (core + 14 `references/`: per ekosistem, frontend, mobile, INP, a11y, dan kebersihan komentar).
2. **`technical-constitution`** — Standar arsitektur, ketahanan error, testing, keamanan, dan anti-AI slop (core + 8 `references/`: konkurensi, resource, API, config, performa, serialisasi, logging, dependensi).
3. **`database-design`** — Konvensi skema basis data: strategi indeks, skrip migrasi aman, dan pola *expand-contract*.
4. **`api-contract-sync`** — Menjaga keselarasan tipe antara frontend dan backend berbasis OpenAPI/JSON Schema.
5. **`frontend-design`** — Panduan estetika antarmuka modern (tipografi unik, mikro-animasi, tanpa placeholder), dilengkapi `references/ui-antislop.md` dan `references/copywriting-antislop.md`.
6. **`debugging-protocol`** — Metodologi pembuktian hipotesis akar masalah sebelum menyentuh kode produksi, dilengkapi `references/root-cause-tracing.md`.
7. **`knowledge-searching`** — Mekanisme penelusuran dokumentasi resmi dan best practices pustaka eksternal.
8. **`sequential-thinking`** — Penalaran reflektif berantai untuk membedah masalah multi-langkah dan trade-off rumit.
9. **`opensource-readme-generator`** — Template pembuatan dokumen README.md kelas dunia untuk repositori open-source.
10. **`study`** — Mesin pembelajaran interaktif berbasis active-recall, kuis bertahap, dan pembuat cheat sheet Markdown.
11. **`unvibe`** — Mesin kepemilikan kode: wawancara logika kode AI dan latihan rekonstruksi mandiri.
12. **`fullstack-mentor`** — Pendamping belajar Backend/Full-Stack (Go, Node/TS, Python) dengan active-recall, latihan bertingkat, anti vibe-coding, dan 6 `references/` (roadmap M1–M8, Go, passkey & sanitasi XSS).

---

## 🏃 6. Panduan 2 Domain Sports Coaching Skills

Skill khusus yang terhubung ke server **Intervals.icu MCP** untuk menganalisis atlet:

1. **`running-coach-analysis`** — Menganalisis aktivitas lari atlet (pace, heart rate zones, cadence, cardiac drift) dan menghasilkan laporan coaching profesional berbasis sains.
   * *Cara pemicuan:* Cukup minta: *"Tolong buatkan analisis coaching untuk aktivitas lari saya kemarin."*
2. **`training-load-analysis`** — Menghitung beban latihan atlet (CTL, ATL, TSB, Ramp Rate, ACWR, Weekly Budget) untuk mencegah overtraining dan mengoptimalkan tapering sebelum lomba.
   * *Cara pemicuan:* Cukup minta: *"Tolong periksa status fitness dan beban latihan saya minggu ini."*

---

## 🤖 7. Strategi Duet Model AI

Untuk efisiensi kuota dan hasil coding terbaik di Antigravity IDE:

```
[Tahap 1: Desain & Rencana]  ➔  Gunakan CLAUDE SONNET 4.6 (Thinking)
                                (/scaffold-brainstorm & /scaffold-plan)
                                (Fallback: Gemini 3.8 Flash High jika kuota habis)
                                       ↓
[Tahap 2: Eksekusi Cepat]   ➔  Ganti ke GEMINI 3.8 FLASH (High)
                                (/scaffold-execute, /scaffold-commit)
                                       ↓
[Tahap 3: Review Akhir]      ➔  (Opsional) Kembali ke CLAUDE SONNET 4.6
                                (/scaffold-review, /scaffold-debug)
```

Dengan alur ini, Anda mendapatkan **daya penalaran arsitektur tertinggi dari Claude** serta **kecepatan eksekusi coding instan dari Gemini**! 🚀
