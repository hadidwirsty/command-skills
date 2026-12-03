# 🚀 Command Skills — Panduan Lengkap Skills Global Antigravity

Repositori ini adalah **Single Source of Truth** untuk seluruh **Skills** (**33 Skills** di repositori: **22 Foundation + 11 Scaffold**, plus 2 skill global olahraga = **35 Skills Global**) serta aturan *always-on* yang terpasang di **Antigravity IDE & CLI**. Seluruh alur kerja dikemas sebagai **Antigravity 2.0 Modern Skills** dengan dukungan first-class slash commands (`/<nama-skill>`) dan arsitektur **core + `references/`** agar dimuat bertahap dan hemat token.

> 📖 **Panduan Operasional Lengkap:** Lihat [**`docs/TUTORIAL-PENGGUNAAN-SKILLS.md`**](docs/TUTORIAL-PENGGUNAAN-SKILLS.md) untuk tutorial mendalam, contoh prompt nyata, dan pemetaan seluruh skill.

---

## 🗂️ Struktur Repositori & Arsitektur

```text
command-skills/
├── .agents/
│   ├── rules/
│   │   ├── project-standards.md  → Aturan global always-on (bahasa, Git safety, minimal change)
│   │   └── project-context.md    → Context Memory repositori
│   └── skills/                   → 33 Skills (22 Foundation + 11 Scaffold)
│       ├── clean-code-standards/ → Core + 14 references/ (per ekosistem, frontend, mobile, INP, a11y, komentar)
│       ├── technical-constitution/ → Core + 8 references/ (konkurensi, API, config, perf, dll.)
│       ├── fullstack-mentor/     → Core + 6 references/ (roadmap M1–M8, Go, passkey & XSS)
│       ├── frontend-design/      → Core + 2 references/ (ui-antislop, copywriting-antislop)
│       ├── debugging-protocol/   → Core + 1 reference (root-cause-tracing) + 1 template
│       └── ...                   → Skill lainnya
├── docs/
│   └── TUTORIAL-PENGGUNAAN-SKILLS.md
├── LICENSES/                     → Salinan teks lisensi penuh referensi pihak ketiga
├── THIRD_PARTY_NOTICES.md        → Daftar permalink sumber, lisensi, dan catatan perubahan
└── README.md
```

- **Core + `references/`:** Skill besar dipisah menjadi `SKILL.md` inti yang ringkas dan berkas di `references/` yang hanya dibaca saat relevan dengan tugas.
- **Aturan Global Terpusat:** Kebijakan bahasa, perlindungan Git (*no auto-commit/push*, larangan operasi destruktif), dan *minimal change* dikelola di satu tempat: [`.agents/rules/project-standards.md`](.agents/rules/project-standards.md).

---

## 🧭 Alur Kerja Utama (Standard SDLC Flow)

Setiap pengembangan fitur atau proyek baru mengikuti alur 5 tahap terstruktur dengan penegakan disiplin skill otomatis:

```text
[1. BRAINSTORMING]       ➜  /scaffold-brainstorm  (Ide ➔ Docs Spesifikasi di docs/specs/*.md)
        ↓
[2. PLANNING]           ➜  /scaffold-plan        (Spesifikasi ➔ Tugas Bite-sized di docs/plans/*.md)
        ↓
[3. EKSEKUSI]          ➜  /scaffold-execute     (Eksekusi batch dan verifikasi sesuai risiko)
        ↓
[4. CODE REVIEW]        ➜  /scaffold-review      (Tinjau regresi dan risiko pada diff)
        ↓
[5. FINISH & COMMIT]    ➜  /scaffold-finish      (Verifikasi Tes Akhir ➔ Local Merge / PR ➔ Commit)
```

---

## 📑 Daftar Perintah Alur Kerja (`scaffold-*`, 11 Skills)

Semua perintah dapat dipicu dengan mengetik `/` di chat Antigravity IDE atau terminal CLI:

| Perintah | Deskripsi Singkat | Kapan Digunakan |
|---|---|---|
| **`/scaffold-onboard`** | Analisis project baru & buat Context Memory (`.agents/rules/project-context.md`). | Dijalankan **1x di awal** saat membuka proyek baru. |
| **`/scaffold-brainstorm`** | Eksplorasi ide, klarifikasi kebutuhan, dan buat dokumen desain. | **Sebelum pekerjaan kreatif apa pun** (fitur/komponen baru). |
| **`/scaffold-plan`** | Uraikan desain menjadi tugas dengan hasil, area kode, dependensi, dan verifikasi. | Setelah dokumen desain disetujui di `/scaffold-brainstorm`. |
| **`/scaffold-execute`** | Lanjutkan tugas dari status di plan dan verifikasi hasil tiap batch. | Ketika dokumen rencana kerja (`docs/plans/*.md`) sudah siap. |
| **`/scaffold-review`** | Tinjau PR, perubahan lokal, atau file tertentu untuk menemukan regresi dan risiko. | Sebelum mengklaim fitur selesai atau sebelum merge. |
| **`/scaffold-finish`** | Verifikasi tes akhir, integrasi branch (Local merge / PR), dan perapian. | Ketika implementasi fitur selesai dan seluruh tes lulus. |
| **`/scaffold-commit`** | Hasilkan pesan commit yang mematuhi standar *Conventional Commits*. | Sebelum membuat git commit untuk perubahan di staging. |
| **`/scaffold-debug`** | Sesi debugging hipotesis-terstruktur untuk bug sulit atau flaky test. | Saat terjadi bug misterius atau kegagalan sistemik. |
| **`/scaffold-security-review`** | Audit keamanan OWASP (injeksi, autentikasi, sanitasi input, secret). | Sebelum merilis fitur yang menyentuh data sensitif/API. |
| **`/scaffold-deps-audit`** | Audit dependensi out-of-date atau rentan (*vulnerability*). | Pemeliharaan berkala paket/package manager. |
| **`/scaffold-profile`** | Audit performa, analisis bottleneck, dan profil memori/CPU. | Saat aplikasi terasa lambat atau butuh optimasi. |

---

## 🛠️ Panduan Foundation & Global Skills (24 Skills)

Terdiri dari **22 Foundation Skills** di repositori ini ditambah **2 Global-Only Skills** (analisis olahraga di `~/.gemini/config/skills/`):

### A. Process & Discipline Skills (Aturan Kedisiplinan AI)

1. **`brainstorming`**
   - *Fungsi:* Melarang AI langsung menulis kode sebelum ide didiskusikan, didesain, dan disetujui user.
2. **`test-driven-development`**
   - *Fungsi:* Gunakan **Red–Green–Refactor** untuk perubahan perilaku yang dapat diuji otomatis. Pilih pemeriksaan yang sesuai untuk perubahan lain.
3. **`verification-before-completion`**
   - *Fungsi:* Laporkan hasil pemeriksaan yang benar-benar dijalankan, termasuk [pengamatan browser](.agents/skills/verification-before-completion/references/browser-verification.md) jika relevan. Nyatakan statusnya sebagai **lulus**, **gagal**, **terhalang**, atau **belum dijalankan**.
4. **`finishing-a-development-branch`**
   - *Fungsi:* Memandu langkah penutupan branch (verifikasi tes ➔ opsi menu merge/PR ➔ cleanup).
5. **`subagent-driven-development`**
   - *Fungsi:* Memicu sub-agent terisolasi per tugas via Antigravity Native Subagent Engine (`invoke_subagent`).
6. **`requesting-code-review`**
   - *Fungsi:* Panduan meminta code review terstruktur menggunakan git commit SHA diff.
7. **`receiving-code-review`**
   - *Fungsi:* Panduan merespon masukan code review secara obyektif (tanpa basa-basi emosional).
8. **`writing-skills`**
   - *Fungsi:* Panduan membuat skill baru berstandar tinggi dengan TDD dokumentasi & SDO.
9. **`executing-plans`**
   - *Fungsi:* Pedoman mengeksekusi rencana implementasi dalam batch terkontrol.
10. **`using-superpowers`**
    - *Fungsi:* Aturan utama memicu skill yang relevan sebelum melakukan respon/tindakan apa pun.

### B. Learning & Code Ownership Skills (Edukatif & Anti Vibe-Coding)

11. **`study`**
    - *Fungsi:* Sesi belajar aktif (*active-recall*), tanya jawab kuis (maks 5 soal), validasi jawaban, dan distilasi cheat sheet Markdown terstruktur.
12. **`unvibe`**
    - *Fungsi:* Mengambil alih kepemilikan kode AI (*code ownership*), latihan reimplementasi fungsi LeetCode-style di `.unvibe/`, dan pencatatan pemahaman.
13. **`fullstack-mentor`**
    - *Fungsi:* Pendamping belajar Backend/Full-Stack (Go, Node/TS, Python) dengan *active-recall*, latihan bertingkat, anti vibe-coding, dan **6 `references/`** (`roadmap.md` M1–M8, `stack-go.md`, serta panduan passkey & sanitasi XSS untuk M4).

### C. Technical & Architecture Skills (Standar Koding & Domain)

14. **`clean-code-standards`**
    - *Fungsi:* Standar koding universal (TS/React, Vue, Python, Go, Java) dengan arsitektur **core + 14 `references/`** (urutan import, struktur komponen/handler, praktik frontend/a11y, layout mobile, optimasi INP/long tasks, pengumuman error aksesibel, dan kebersihan komentar).
15. **`technical-constitution`**
    - *Fungsi:* Konstitusi teknis proyek untuk arsitektur, ketahanan error, testing, keamanan, dan anti-AI slop dengan **core + 8 `references/`** (konkurensi, manajemen resource, desain API, konfigurasi, performa, serialisasi, logging, dan dependensi).
16. **`database-design`**
    - *Fungsi:* Konvensi migrasi DB, strategi indeks, dan pola *expand-contract schema*.
17. **`api-contract-sync`**
    - *Fungsi:* Menjaga sinkronisasi tipe API frontend & backend berbasis OpenAPI / JSON Schema.
18. **`frontend-design`**
    - *Fungsi:* Pengarah estetika UI modern (typography, warna, mikro-animasi) tanpa placeholder, dilengkapi `references/ui-antislop.md` dan `references/copywriting-antislop.md`.
19. **`knowledge-searching`**
    - *Fungsi:* Pencarian dokumentasi & contoh kode resmi untuk pustaka/framework luar.
20. **`debugging-protocol`**
    - *Fungsi:* Protokol pelacakan bug sistematis berbasis hipotesis empiris, dilengkapi `references/root-cause-tracing.md` untuk melacak akar masalah lintas layer.
21. **`opensource-readme-generator`**
    - *Fungsi:* Template penulisan `README.md` untuk repositori open-source.
22. **`sequential-thinking`**
    - *Fungsi:* Penalaran reflektif bertahap untuk pemecahan masalah kompleks.
23. **`running-coach-analysis`** *(global-only di `~/.gemini/config/skills/`)*
    - *Fungsi:* Analisis coaching lari profesional berbasis data Intervals.icu MCP.
24. **`training-load-analysis`** *(global-only di `~/.gemini/config/skills/`)*
    - *Fungsi:* Interpretasi beban latihan atlet (CTL, ATL, TSB, Ramp Rate).

---

## 💡 Tutorial Penggunaan Praktis Harian

### Skenario 1: Belajar Konsep Teknis Baru (`/study`)
```text
/study cgnat
```
*AI menjelaskan teori CGNAT berdasarkan RFC resmi, menguji pemahaman Anda dengan 3–5 kuis active-recall, dan menyimpan catatan cheat sheet rapi ke folder catatan Anda.*

### Skenario 2: Menguasai Kode Buatan AI (`/unvibe`)
```text
/unvibe
```
*AI memeriksa git diff terakhir, memilih fungsi yang paling kompleks, meminta Anda menjelaskan logikanya, lalu menyiapkan latihan LeetCode-style di folder `.unvibe/` agar Anda mengimplementasikan ulang fungsi tersebut.*

### Skenario 3: Belajar Backend/Full-Stack Terpandu (`/fullstack-mentor`)
```text
/fullstack-mentor go M2
```
*Mentor membuka sesi dengan 2–3 pertanyaan prediksi desain, memberikan konsep ringkas berbasis dokumentasi resmi, memandu latihan bertingkat, lalu menguji pemahaman lewat teach-back dan active recall.*

### Skenario 4: Membangun Fitur Baru Dari Nol
```text
1. /scaffold-brainstorm <ide fitur>   ➔ Diskusikan konsep & buat dokumen spesifikasi desain
2. /scaffold-plan                    ➔ Susun tugas dan cara memverifikasinya
3. /scaffold-execute                 ➔ Lanjutkan plan dari tugas siap berikutnya
4. /scaffold-review                  ➔ Audit kualitas kode & standar teknis
5. /scaffold-finish                  ➔ Verifikasi tes akhir & merge branch
```

### Melanjutkan plan di sesi baru

```text
/scaffold-execute Lanjutkan docs/plans/<nama-plan>.md sampai selesai.
```

Agen membaca status tugas dan bagian `## Progres` di plan, lalu mencocokkan bukti verifikasi dengan branch, commit, dan perubahan lokal. Jika bukti belum tersedia atau kode sudah berubah, agen memeriksa ulang prasyarat yang terkait sebelum melanjutkan. Jika Anda meminta seluruh plan, agen melanjutkan ke batch berikutnya tanpa perintah ulang.

---

## 🔒 Lokasi Pemasangan Global

Seluruh skill di repositori ini terhubung ke direktori global sistem via **Symlink**:
- **Antigravity IDE & CLI:** `~/.gemini/config/skills/`
- **Global Fallback:** `~/.agents/skills/`

Aturan global *always-on* (`.agents/rules/project-standards.md`) juga dihubungkan lewat symlink ke `~/.gemini/GEMINI.md` dan `~/.gemini/config/rules/project-standards.md`.

---

## 📜 Atribusi Referensi Pihak Ketiga

Sebagian berkas di folder `references/` diadaptasi secara selektif (hanya Markdown, tanpa skrip) dengan catatan atribusi sumber, commit, dan lisensi di tiap berkas:
- **`GoogleChrome/modern-web-guidance`** (`Apache-2.0`): referensi passkey, sanitasi HTML, Trusted Types, performa INP/long tasks, dan pengumuman error aksesibel.
- **`obra/superpowers`** (`MIT`): `root-cause-tracing.md` pada `debugging-protocol/references/`.
- **`miqdadbadjuber/anti-slop`** (`MIT`): `mobile-layout.md`, `a11y-antislop.md`, `comment-hygiene.md` pada `clean-code-standards/references/`, serta `ui-antislop.md` dan `copywriting-antislop.md` pada `frontend-design/references/`.
- Daftar lengkap permalink sumber dan salinan teks lisensi tersedia di [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
