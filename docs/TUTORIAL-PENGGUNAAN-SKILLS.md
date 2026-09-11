# 📘 Tutorial Lengkap Penggunaan Seluruh Skills — Antigravity 2.0

Panduan ini adalah referensi operasional master untuk seluruh **41 Skills di repositori `command-skills`** (+ 2 skills analisis olahraga global) yang terpasang pada lingkungan **Antigravity IDE & CLI**.

---

## 🧭 Daftar Isi
1. [Arsitektur & Prinsip Zero Manual Invocation](#1-arsitektur--prinsip-zero-manual-invocation)
2. [Alur Siklus Hidup Standar (SDLC Flow)](#2-alur-siklus-hidup-standar-sdlc-flow)
3. [Panduan Operasional 18 Alur Kerja (`scaffold-*` Skills)](#3-panduan-operasional-18-alur-kerja-scaffold--skills)
4. [Panduan 12 Process & Discipline Skills](#4-panduan-12-process--discipline-skills)
5. [Panduan 11 Technical Foundation Skills](#5-panduan-11-technical-foundation-skills)
6. [Panduan 2 Domain Sports Coaching Skills](#6-panduan-2-domain-sports-coaching-skills)
7. [Strategi Duet Model AI (Gemini Flash & Claude Thinking)](#7-strategi-duet-model-ai)

---

## 🏛️ 1. Arsitektur & Prinsip Zero Manual Invocation

* **Single Source of Truth:** Seluruh skills bersumber dari [`/Users/hadidwirsty/Project/command-skills/.agents/skills/`](file:///Users/hadidwirsty/Project/command-skills/.agents/skills).
* **Zero Manual Invocation:** Anda **TIDAK PERLU** memanggil skill pendukung (seperti TDD, Clean Code, atau Verification) secara manual. Cukup panggil alur kerja tingkat tinggi (`/scaffold-*`), maka seluruh skill terkait akan **otomatis aktif dan terkunci di balik layar**.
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
[4. EXECUTION]        ➜  /scaffold-execute     (Eksekusi Batch ➔ TDD ➔ Verifikasi Empiris)
        ↓
[5. CODE REVIEW]      ➜  /scaffold-review      (Audit Standar Kode, Konvensi, & OWASP)
        ↓
[6. FINISH & COMMIT]  ➜  /scaffold-finish      (Verifikasi Tes Akhir ➔ Merge / PR ➔ /scaffold-commit)
```

---

## 🛠️ 3. Panduan Operasional 18 Alur Kerja (`scaffold-*` Skills)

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

#### 2. `scaffold-setup`
* **Fungsi:** Mendeteksi stack teknologi proyek dan menyiapkan environment development lokal end-to-end.
* **Kapan Dipakai:** Setelah clone repositori baru untuk menjalankan server lokal dan migrasi database.
* **Contoh Prompt:**
  ```text
  /scaffold-setup
  ```
* **Skills Otomatis Dimuat:** `technical-constitution`, `database-design`.
* **Deliverable:** Dependensi terinstal, database siap, dan aplikasi berjalan di local server.

---

#### 3. `scaffold-brainstorm`
* **Fungsi:** Mendiskusikan ide fitur baru secara kolaboratif sebelum menulis kode. AI dilarang koding langsung (*hard-gate*) hingga dokumen desain disetujui.
* **Kapan Dipakai:** Sebelum memulai pekerjaan kreatif apa pun (fitur baru, desain UI, arsitektur baru).
* **Contoh Prompt Nyata:**
  ```text
  /scaffold-brainstorm Saya ingin menambahkan webhook sinkronisasi otomatis data aktivitas lari dari Intervals.icu ke database lokal kita.
  ```
* **Skills Otomatis Dimuat:** `brainstorming`, `sequential-thinking`, `clean-code-standards`.
* **Deliverable:** Dokumen spesifikasi desain disetujui di `docs/specs/YYYY-MM-DD-<fitur>-design.md`.

---

#### 4. `scaffold-plan`
* **Fungsi:** Mengurai dokumen desain menjadi tugas-tugas teknis atomik (*bite-sized*, 2–5 menit per task) dengan alur pengujian TDD 4 langkah.
* **Kapan Dipakai:** Setelah dokumen desain dari `/scaffold-brainstorm` disetujui.
* **Contoh Prompt:**
  ```text
  /scaffold-plan
  ```
* **Skills Otomatis Dimuat:** `technical-constitution`, `test-driven-development`, `sequential-thinking`, `knowledge-searching`, `database-design`, `api-contract-sync`, `using-git-worktrees`.
* **Deliverable:** File rencana implementasi di `docs/plans/YYYY-MM-DD-<fitur>-1.md`.

---

### 🔵 Tahap Eksekusi & Pengujian

#### 5. `scaffold-execute`
* **Fungsi:** Mengeksekusi tugas-tugas dari rencana kerja dalam batch terkontrol (default: 3 task per batch) dengan penegakan TDD ketat dan verifikasi terminal empiris.
* **Kapan Dipakai:** Ketika file plan di `docs/plans/` sudah siap dieksekusi.
* **Contoh Prompt:**
  ```text
  /scaffold-execute untuk Plan: docs/plans/2026-09-12-sync-intervals-1.md
  ```
* **Skills Otomatis Dimuat:** `executing-plans`, `test-driven-development`, `verification-before-completion`, `clean-code-standards`, `technical-constitution`, `database-design`, `api-contract-sync`, `frontend-design`, `subagent-driven-development`, `dispatching-parallel-agents`.
* **Deliverable:** Kode produksi terverifikasi dengan unit tests pass (exit code 0), dan task plan dicentang `[x]`.

---

#### 6. `scaffold-test`
* **Fungsi:** Membangun atau melengkapi test suite mengikuti piramida pengujian dan standar Red-Green-Refactor.
* **Kapan Dipakai:** Menambah cakupan unit test atau integration test pada fungsi yang ada.
* **Contoh Prompt:**
  ```text
  /scaffold-test src/services/auth.service.ts
  ```
* **Skills Otomatis Dimuat:** `technical-constitution`, `clean-code-standards`, `test-driven-development`, `verification-before-completion`.
* **Deliverable:** File pengujian baru (`*.test.ts` / `*_test.go` / `test_*.py`) yang lulus 100%.

---

### 🟡 Tahap Peninjauan Kualitas & Keamanan

#### 7. `scaffold-review`
* **Kapan Dipakai:** Sebelum merge ke branch utama atau setelah menyelesaikan batch implementasi major.
* **Contoh Prompt:**
  ```text
  /scaffold-review
  ```
* **Skills Otomatis Dimuat:** `clean-code-standards`, `technical-constitution`, `requesting-code-review`, `receiving-code-review`, `verification-before-completion`.
* **Deliverable:** Laporan Code Review berbobot: Critical 🔴, Warning 🟡, Info 🔵, dengan rekomendasi Approve atau Request Changes.

---

#### 8. `scaffold-security-review`
* **Fungsi:** Melakukan audit keamanan terstruktur terhadap git diff atau file terpilih berdasarkan OWASP Top 10.
* **Kapan Dipakai:** Sebelum merilis fitur yang menangani input user, autentikasi, token, atau data sensitif.
* **Contoh Prompt:**
  ```text
  /scaffold-security-review
  ```
* **Skills Otomatis Dimuat:** `technical-constitution`.
* **Deliverable:** Laporan audit keamanan (SQL injection check, sanitasi input, token leakage check).

---

#### 9. `scaffold-a11y-audit`
* **Fungsi:** Mengaudit aksesibilitas antarmuka frontend berdasarkan standar WCAG 2.1 AA.
* **Kapan Dipakai:** Setelah membangun halaman web, modal dialog, atau form input baru.
* **Contoh Prompt:**
  ```text
  /scaffold-a11y-audit src/components/ActivityCard.tsx
  ```
* **Skills Otomatis Dimuat:** `clean-code-standards`.
* **Deliverable:** Laporan aksesibilitas (rasio kontras, navigasi keyboard, atribut ARIA, fokus layar).

---

#### 10. `scaffold-deps-audit`
* **Fungsi:** Memindai paket dependensi pihak ketiga untuk mendeteksi kerentanan keamanan (*vulnerabilities*) dan versi usang.
* **Kapan Dipakai:** Pemeliharaan rutin dependencies bulanan.
* **Contoh Prompt:**
  ```text
  /scaffold-deps-audit
  ```
* **Skills Otomatis Dimuat:** `technical-constitution`.
* **Deliverable:** Laporan kesehatan package manager dan rekomendasi patch bertahap.

---

#### 11. `scaffold-profile`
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

#### 12. `scaffold-finish`
* **Fungsi:** Mengakhiri siklus pengerjaan branch secara aman: verifikasi seluruh test suite lulus, menyajikan menu pilihan integrasi, dan merapikan workspace.
* **Kapan Dipakai:** Ketika seluruh fitur selesai dan siap diintegrasikan.
* **Contoh Prompt:**
  ```text
  /scaffold-finish
  ```
* **Skills Otomatis Dimuat:** `finishing-a-development-branch`, `verification-before-completion`, `using-git-worktrees`.
* **Deliverable:** Eksekusi integrasi (Merge lokal / Buat Pull Request / Simpan branch) dan pembersihan worktree.

---

#### 13. `scaffold-commit`
* **Fungsi:** Memeriksa perubahan di git staging dan menghasilkan pesan commit sesuai standar Conventional Commits.
* **Kapan Dipakai:** Sebelum membuat git commit.
* **Contoh Prompt:**
  ```text
  /scaffold-commit
  ```
* **Skills Otomatis Dimuat:** `clean-code-standards`, `verification-before-completion`.
* **Deliverable:** Pesan commit presisi (contoh: `feat(auth): add refresh token rotation mechanism`).

---

#### 14. `scaffold-merge`
* **Fungsi:** Menganalisis git diff cabang terhadap base branch dan membuat judul serta deskripsi Pull Request yang profesional.
* **Kapan Dipakai:** Saat membuka PR baru di GitHub atau GitLab.
* **Contoh Prompt:**
  ```text
  /scaffold-merge
  ```
* **Deliverable:** Markdown deskripsi Pull Request lengkap dengan ringkasan perubahan, pengujian yang dilakukan, dan checklist verifikasi.

---

### 🔴 Investigasi, Edukasi, & Manajemen Harian

#### 15. `scaffold-debug`
* **Fungsi:** Menyelidiki akar masalah bug sulit (*race condition*, *memory leak*, *flaky test*) secara ilmiah tanpa tebak-tebakan.
* **Kapan Dipakai:** Saat terjadi bug rumit di sistem.
* **Contoh Prompt:**
  ```text
  /scaffold-debug Mengapa kalkulasi TSS mingguan di dashboard berbeda 15 poin dari data Intervals.icu?
  ```
* **Skills Otomatis Dimuat:** `debugging-protocol`, `sequential-thinking`, `test-driven-development`, `verification-before-completion`, `technical-constitution`.
* **Deliverable:** Dokumen investigasi hipotesis, tes reproduksi kegagalan (RED), dan perbaikan terverifikasi (GREEN).

---

#### 16. `scaffold-study`
* **Fungsi:** Sesi belajar aktif (*active-recall*) mengenai konsep teknis, RFC standar, atau file kode rumit.
* **Kapan Dipakai:** Ingin menguasai topik baru atau memahami arsitektur kode tim lain.
* **Contoh Prompt:**
  ```text
  /scaffold-study cgnat
  /scaffold-study src/middleware/rate-limiter.ts
  ```
* **Skills Otomatis Dimuat:** `study`, `clean-code-standards`.
* **Deliverable:** Sesi kuis interaktif (3–5 soal) dan catatan cheat sheet tersimpan di `./docs/notes/`.

---

#### 17. `scaffold-unvibe`
* **Fungsi:** Sesi *Code Ownership* untuk merebut kembali penguasaan atas kode yang ditulis oleh AI (*Anti Vibe-Coding*).
* **Kapan Dipakai:** Setelah sesi coding panjang dengan AI, sebelum merge kode ke production.
* **Contoh Prompt:**
  ```text
  /scaffold-unvibe
  /scaffold-unvibe src/lib/calculator.ts
  ```
* **Skills Otomatis Dimuat:** `unvibe`, `clean-code-standards`.
* **Deliverable:** Latihan reimplementasi fungsi LeetCode-style di folder `.unvibe/` dan log bukti kepemilikan kode.

---

#### 18. `scaffold-daily-report`
* **Fungsi:** Merangkum hasil kerja harian menjadi poin-poin padat dan jelas (<900 karakter).
* **Kapan Dipakai:** Di akhir hari kerja atau saat diminta update progres singkat.
* **Contoh Prompt:**
  ```text
  /scaffold-daily-report
  ```
* **Deliverable:** Pesan laporan kerja harian siap kirim ke Slack, WhatsApp, atau email tim.

---

## 🛡️ 4. Panduan 12 Process & Discipline Skills

Skill-skill ini adalah **aturan perilaku dan kedisiplinan otomatis** yang menjaga AI tetap bekerja seperti software engineer senior:

1. **`test-driven-development`** — Memaksa siklus Red ➔ Green ➔ Refactor. Menolak menulis kode sebelum ada unit test yang gagal.
2. **`verification-before-completion`** — Melarang AI menyatakan "selesai" tanpa melampirkan bukti output terminal (exit code 0).
3. **`brainstorming`** — Menahan AI agar tidak langsung menulis kode sebelum use case dan desain disepakati bersama user.
4. **`using-git-worktrees`** — Mengelola isolasi workspace di `.worktrees/<branch>` agar branch utama tidak terganggu.
5. **`finishing-a-development-branch`** — Prosedur 6 langkah standar untuk integrasi cabang (verifikasi tes, pilihan merge/PR, dan pembersihan).
6. **`subagent-driven-development`** — Menugaskan pekerjaan independen ke Subagent Engine bawaan Antigravity.
7. **`dispatching-parallel-agents`** — Menjalankan beberapa subagent secara paralel dalam satu perintah untuk riset atau tugas independen.
8. **`requesting-code-review`** — Panduan meminta peninjauan kode berbasis commit SHA diff yang jelas.
9. **`receiving-code-review`** — Protokol menerima masukan review secara objektif dan berbasis bukti teknis tanpa basa-basi.
10. **`executing-plans`** — Panduan mengeksekusi rencana teknis dalam batch bertahap dengan review checkpoint.
11. **`using-superpowers`** — Aturan bootstrap yang memastikan skill yang tepat selalu aktif sebelum tindakan diambil.
12. **`writing-skills`** — Standar TDD untuk penulisan dan pengujian skill baru dalam format Antigravity 2.0.

---

## 🏛️ 5. Panduan 11 Technical Foundation Skills

Skill-skill ini menetapkan **standar mutu teknis, keamanan, dan arsitektur** pada kode yang dihasilkan:

1. **`clean-code-standards`** — Konvensi penamaan, urutan import, dan struktur internal komponen/modul (TypeScript, Go, Python, Java).
2. **`technical-constitution`** — Standar arsitektur tertinggi (SUPREME): ketahanan sistem, penanganan error, dan *testability-first*.
3. **`database-design`** — Konvensi skema basis data: strategi indeks, skrip migrasi aman, dan pola *expand-contract*.
4. **`api-contract-sync`** — Menjaga keselarasan tipe antara frontend dan backend berbasis OpenAPI/JSON Schema.
5. **`frontend-design`** — Panduan estetika antarmuka modern: tipografi unik, mikro-animasi, dan larangan memakai placeholder.
6. **`debugging-protocol`** — Metodologi pembuktian hipotesis akar masalah sebelum menyentuh kode produksi.
7. **`knowledge-searching`** — Mekanisme penelusuran dokumentasi resmi dan best practices pustaka eksternal.
8. **`sequential-thinking`** — Penalaran reflektif berantai untuk membedah masalah multi-langkah dan trade-off rumit.
9. **`opensource-readme-generator`** — Template pembuatan dokumen README.md kelas dunia untuk repositori open-source.
10. **`study`** — Mesin pembelajaran interaktif berbasis active-recall, kuis bertahap, dan pembuat cheat sheet Markdown.
11. **`unvibe`** — Mesin kepemilikan kode: wawancara logika kode AI dan latihan rekonstruksi mandiri.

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
                                (/scaffold-execute, /scaffold-test, /scaffold-commit)
                                       ↓
[Tahap 3: Review Akhir]      ➔  (Opsional) Kembali ke CLAUDE SONNET 4.6
                                (/scaffold-review, /scaffold-debug)
```

Dengan alur ini, Anda mendapatkan **daya penalaran arsitektur tertinggi dari Claude** serta **kecepatan eksekusi coding instan dari Gemini**! 🚀
