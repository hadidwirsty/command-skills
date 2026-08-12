# 🚀 Command Skills — Panduan Lengkap Skills & Workflows Global

Repositori ini adalah **Single Source of Truth** untuk seluruh **Skills** (23 Skills) dan **Workflows** (16 Workflows) yang terpasang secara global di **Antigravity IDE/CLI**, **Claude Code**, dan **Gemini CLI**.

---

## 🧭 Alur Kerja Utama (Standard SDLC Flow)

Setiap pengembangan fitur atau proyek baru mengikuti alur 5 tahap terstruktur:

```
[1. BRAINSTORMING]       ➜  /scaffold-brainstorm  (Ide ➔ Docs Spesifikasi di docs/specs/*.md)
        ↓
[2. PLANNING]           ➜  /scaffold-plan        (Spesifikasi ➔ Tugas Bite-sized di docs/plans/*.md)
        ↓
[3. EXECUTION & TDD]    ➜  /scaffold-execute     (Eksekusi Batch ➔ TDD ➔ Verifikasi Empiris)
        ↓
[4. CODE REVIEW]        ➜  /scaffold-review      (Audit Standar Kode & Kepatuhan Arsitektur)
        ↓
[5. FINISH & COMMIT]    ➜  /scaffold-finish      (Verifikasi Tes Akhir ➔ Local Merge / PR ➔ Commit)
```

---

## 📑 Daftar Perintah Workflows Global (16 Workflows)

Semua workflow dapat dipicu dengan mengtik `/` di chat Antigravity IDE atau terminal CLI:

| Perintah Workflow | Deskripsi Singkat | Kapan Digunakan |
|---|---|---|
| **`/scaffold-onboard`** | Analisis project baru & buat Context Memory (`.agents/rules/project-context.md`). | Dijalankan **1x di awal** saat membuka proyek baru. |
| **`/scaffold-brainstorm`** | Eksplorasi ide, klarifikasi kebutuhan, dan buat dokumen desain. | **Sebelum pekerjaan kreatif apa pun** (fitur/komponen baru). |
| **`/scaffold-plan`** | Uraikan spesifikasi/desain menjadi tugas teknis *bite-sized* berbasis TDD. | Setelah dokumen desain disetujui di `/scaffold-brainstorm`. |
| **`/scaffold-execute`** | Eksekusi tugas dari rencana kerja dalam batch terkontrol. | Ketika dokumen rencana kerja (`docs/plans/*.md`) sudah siap. |
| **`/scaffold-test`** | Buat atau tambahkan unit/integration test mengikuti piramida pengujian. | Untuk menambah cakupan tes pada kode yang sudah ada. |
| **`/scaffold-review`** | Audit kualitas kode, konvensi penamaan, dan kepatuhan arsitektur. | Sebelum mengklaim fitur selesai atau sebelum merge. |
| **`/scaffold-finish`** | Verifikasi tes akhir, integrasi branch (Local merge / PR), dan perapian. | Ketika implementasi fitur selesai dan seluruh tes lulus. |
| **`/scaffold-commit`** | Hasilkan pesan commit yang mematuhi standar *Conventional Commits*. | Sebelum membuat git commit untuk perubahan di staging. |
| **`/scaffold-merge`** | Hasilkan judul & deskripsi Pull/Merge Request otomatis dari git diff. | Saat hendak membuka PR di GitHub/GitLab. |
| **`/scaffold-debug`** | Sesi debugging hipotesis-terstruktur untuk bug sulit atau flaky test. | Saat terjadi bug misterius atau kegagalan sistemik. |
| **`/scaffold-setup`** | Deteksi stack teknis & jalankan lingkungan dev lokal dari nol. | Saat pertama kali meng-clone repositori baru. |
| **`/scaffold-security-review`** | Audit keamanan OWASP (injeksi, autentikasi, sanitasi input, secret). | Sebelum merilis fitur yang menyentuh data sensitif/API. |
| **`/scaffold-a11y-audit`** | Audit aksesibilitas UI (WCAG 2.1 AA, keyboard nav, screen reader). | Setelah membangun atau mengubah komponen frontend. |
| **`/scaffold-deps-audit`** | Audit dependensi out-of-date atau rentan (*vulnerability*). | Pemeliharaan berkala paket/package manager. |
| **`/scaffold-profile`** | Audit performa, analisis bottleneck, dan profil memori/CPU. | Saat aplikasi terasa lambat atau butuh optimasi. |
| **`/scaffold-daily-report`** | Generate laporan kerja harian ringkas (maksimal 900 karakter). | Di akhir hari kerja atau saat diminta update progres. |

---

## 🛠️ Panduan Skills Global (23 Skills)

Skills terbagi menjadi 2 kategori utama:

### A. Process & Discipline Skills (Aturan Kedisiplinan AI)

1. **`brainstorming`**
   - *Fungsi:* Melarang AI langsung menulis kode sebelum ide didiskusikan, didesain, dan disetujui user.
2. **`test-driven-development`**
   - *Fungsi:* Memaksa alur **Red-Green-Refactor**. Dilarang menulis kode produksi tanpa unit test yang gagal terlebih dahulu.
3. **`verification-before-completion`**
   - *Fungsi:* Melarang AI berkata "sukses/selesai" tanpa menyertakan **bukti eksekusi perintah terminal** (build exit 0, test pass).
4. **`using-git-worktrees`**
   - *Fungsi:* Memandu pembuatan workspace terisolasi di `.worktrees/<branch>` agar perubahan tidak merusak branch utama.
5. **`finishing-a-development-branch`**
   - *Fungsi:* Memandu 6 langkah penutupan branch (verifikasi tes ➔ opsi menu merge/PR ➔ cleanup).
6. **`subagent-driven-development`**
   - *Fungsi:* Memicu sub-agent terisolasi per tugas via Antigravity Native Subagent Engine (`invoke_subagent`).
7. **`dispatching-parallel-agents`**
   - *Fungsi:* Memanggil beberapa sub-agent secara paralel untuk tugas-tugas independen dalam 1 tool call.
8. **`requesting-code-review`**
   - *Fungsi:* Panduan meminta code review terstruktur menggunakan git commit SHA diff.
9. **`receiving-code-review`**
   - *Fungsi:* Panduan merespon masukan code review secara obyektif (tanpa basa-basi emosional).
10. **`writing-skills`**
    - *Fungsi:* Panduan membuat skill baru berstandar tinggi dengan TDD dokumentasi & SDO.
11. **`executing-plans`**
    - *Fungsi:* Pedoman mengeksekusi rencana implementasi dalam batch terkontrol.
12. **`using-superpowers`**
    - *Fungsi:* Aturan utama memicu skill yang relevan sebelum melakukan respon/tindakan apapun.

### B. Technical & Architecture Skills (Standar Koding & Domain)

13. **`clean-code-standards`**
    - *Fungsi:* Standar koding universal (TS/React, Vue, Python, Go, Java) untuk import ordering, naming convention, dan struktur internal file.
14. **`technical-constitution`**
    - *Fungsi:* Konstitusi teknis tertinggi project untuk arsitektur, ketahanan error, dan TDD.
15. **`database-design`**
    - *Fungsi:* Konvensi migrasi DB, strategi indeks, dan pola expand-contract schema.
16. **`api-contract-sync`**
    - *Fungsi:* Menjaga sinkronisasi tipe API frontend & backend berbasis OpenAPI / JSON Schema.
17. **`frontend-design`**
    - *Fungsi:* Pengarah estetika UI modern (typography, warna, mikro-animasi) tanpa placeholder.
18. **`knowledge-searching`**
    - *Fungsi:* Pencarian dokumentasi & contoh kode untuk pustaka/framework luar.
19. **`debugging-protocol`**
    - *Fungsi:* Protokol pelacakan bug sistematis berbasis hipotesis empiris.
20. **`opensource-readme-generator`**
    - *Fungsi:* Template penulisan README.md kelas dunia untuk repositori open-source.
21. **`sequential-thinking`**
    - *Fungsi:* Penalaran reflektif bertahap untuk pemecahan masalah yang sangat rumit.
22. **`running-coach-analysis`**
    - *Fungsi:* Analisis coaching lari profesional berbasis data Intervals.icu MCP.
23. **`training-load-analysis`**
    - *Fungsi:* Interpretasi beban latihan atlet (CTL, ATL, TSB, Ramp Rate).

---

## 💡 Tutorial Penggunaan Praktis Harian

### Skenario 1: Membangun Fitur Baru Dari Nol

1. **Langkah 1 (Brainstorming):**
   ```text
   /scaffold-brainstorm Saya ingin membuat fitur sistem notifikasi pengingat latihan otomatis
   ```
   *Agent akan berdiskusi satu per satu, mengusulkan 2-3 pendekatan, dan membuat dokumen `docs/specs/YYYY-MM-DD-notifikasi-latihan-design.md`.*

2. **Langkah 2 (Planning):**
   ```text
   /scaffold-plan
   ```
   *Agent akan membaca dokumen desain tadi dan menguraikannya menjadi daftar tugas teknis di `docs/plans/YYYY-MM-DD-notifikasi-latihan-1.md`.*

3. **Langkah 3 (Execution):**
   ```text
   /scaffold-execute
   ```
   *Agent akan mengeksekusi tugas-tugas tersebut dalam batch dengan alur TDD dan verifikasi empiris.*

4. **Langkah 4 (Review & Finish):**
   ```text
   /scaffold-review
   /scaffold-finish
   ```
   *Agent melakukan audit kode, memastikan tes lulus 100%, lalu menawarkan opsi merge ke `main` atau push ke PR.*

---

## 🔒 Lokasi Pemasangan Global

Seluruh skill di repositori ini terhubung ke direktori global sistem via **Symlink**:
- **Antigravity IDE & CLI:** `~/.gemini/config/skills/`
- **Claude Code:** `~/.claude/skills/`
- **Gemini CLI:** `~/.gemini/skills/`
- **Global Fallback:** `~/.agents/skills/`

Setiap kali Anda mengubah file `.agents/skills/<nama-skill>/SKILL.md` di repositori ini, seluruh tools AI di sistem Anda akan secara otomatis menggunakan versi terbaru tanpa perlu copy-paste!
