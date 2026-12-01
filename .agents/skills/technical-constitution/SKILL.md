---
name: technical-constitution
description: "Technical constitution and engineering standard for architecture, testability, security, reliability, and anti-AI slop guardrails"
---

# Technical Constitution

Dokumen ini mendefinisikan standar teknis, arsitektur, keamanan, dan keandalan kode untuk mencegah *AI slop*, *over-engineering*, dan regresi fungsional.

---

## Panduan Baca Referensi
Semua file referensi ada di folder `references/` yang berada di samping file `SKILL.md` ini (relatif terhadap lokasi file ini, bukan terhadap workspace). Sebelum menulis atau mengubah kode, baca file yang cocok dengan baris di bawah. Jangan menulis kode untuk kategori di bawah sebelum membaca file referensinya. Aturan domain khusus hanya ada di sana; jangan menebak dari memori.

| Kondisi tugas | Baca file referensi |
|---|---|
| Menyentuh async/goroutine/worker/mutex/timeout/pembatalan | `references/concurrency.md` |
| Menyentuh file handle/koneksi DB/socket/streaming/buffer memori | `references/resources.md` |
| Merancang atau mengubah endpoint/kontrak/versi/validasi/idempotensi API | `references/api-design.md` |
| Menyentuh env var/config file/secret/inisialisasi konfigurasi | `references/configuration.md` |
| Melakukan optimasi performa/query DB/paginasi/profiling | `references/performance.md` |
| Mengubah skema data/serialisasi/migrasi/constraint DB | `references/serialization.md` |
| Menambah atau mengubah logging/level log/redaction PII | `references/logging.md` |
| Menambah, memperbarui, atau mengaudit dependensi/lockfile | `references/dependencies.md` |

---

## Pattern Discovery Protocol
- **Inspeksi Pola Representatif:** Sebelum menulis kode baru, periksa minimal 2–3 implementasi yang setara pada modul yang sama atau berdekatan untuk memahami konvensi eksisting (struktur penamaan, penanganan error, validasi).
- **Evaluasi Kualitas Pola:** Ikuti pola eksisting hanya jika pola tersebut terbukti baik dan aman. Jangan menyalin pola *anti-pattern* legacy (misal: swallowing error, query tanpa paginasi). Jika pola eksisting bermasalah, usulkan perbaikan terarah tanpa melakukan refactoring massal.

---

## Architectural Patterns - Testability-First Design
- **Separation of Concerns:** Pisahkan logika bisnis murni (*domain logic*) dari mekanisme I/O (database, API eksternal, framework handler) agar dapat diuji secara terisolasi.
- **Pragmatic Abstraction (KISS & YAGNI):** Buat abstraksi atau antarmuka (*interface*) hanya jika ada kebutuhan nyata:
  1. Isolasi boundary pengujian (*mocking external dependencies*).
  2. Terdapat lebih dari satu implementasi nyata yang aktif.
  3. Memisahkan domain inti dari dependensi pihak ketiga yang rentan berubah.
  4. Mengurangi kompleksitas modul yang besar.
  *Jangan membuat wrapper atau layer arsitektur spekulatif jika fungsi langsung sederhana sudah mencukupi.*
- **Explicit Dependencies:** Komponen harus menerima dependensinya secara eksplisit melalui parameter atau konstruktor, bukan mengakses state global atau singleton yang tersembunyi.

---

## Error Handling Principles
- **No Silent Failure:** Dilarang keras menelan error (`catch (e) {}` kosong, `except: pass`, atau mengabaikan error). Setiap error wajib ditangani atau diteruskan dengan konteks.
- **Rich Context Preservation:** Saat membungkus (*wrapping*) error, sertakan konteks operasi (misal: "gagal mengambil order ID: 123") dan pertahankan error penyebab aslinya (*cause/stack trace*).
- **Graceful Degradation:** Kegagalan pada komponen non-kritis (misal: analitik sekunder, cache warmup, notifikasi opsional) harus terdegradasi secara aman sesuai kebutuhan keandalan bisnis tanpa menggagalkan transaksi inti.
- **Predictable Error Contracts:** Laporkan error ke lapisan antarmuka atau API menggunakan kode status dan tipe pesan error yang konsisten dan semantik.

---

## Testing Strategy
- **Evidence-Based Verification:** Pengujian harus diverifikasi dengan eksekusi nyata pada environment lokal. Dilarang mengasumsikan tes lulus tanpa menjalankan perintah test runner.
- **Proportional Risk-Based Testing:** Tulis tes yang sepadan dengan risiko dan cakupan perubahan. Prioritaskan jalur kritis bisnis (*happy path* transaksi utama) dan skenario batas (*edge cases*, input invalid, kegagalan jaringan).
- **Test Independence:** Setiap test case harus mandiri dan independen. Tidak boleh bergantung pada urutan eksekusi tes lain atau state global yang tertinggal.
- **Transparent Reporting:** Jika lingkungan lokal tidak memiliki test runner atau dependencies pengujian belum tersedia, laporkan secara transparan status tersebut tanpa mengarang hasil uji.

---

## Security Principles
- **Context-Specific Output Encoding:** Terapkan encoding yang sesuai konteks keluaran (HTML entity encoding, SQL parameterization, JSON escaping, URL encoding) untuk mencegah injeksi (SQLi, XSS, Command Injection).
- **Layered Defense:** Sanitasi dan validasi input di boundary terluar, namun tetap gunakan mekanisme keamanan terstruktur (seperti prepared statements/ORM) pada lapisan data.
- **Principle of Least Privilege:** Komponen dan akun layanan (*service account*) hanya boleh memiliki izin seminimal mungkin yang diperlukan untuk menjalankan fungsinya.
- **Security Tradeoff Priority:** Jika terdapat pertukaran (*tradeoff*) antara performa atau kenyamanan dengan keamanan, rekomendasi keamanan harus selalu diutamakan.

---

## Anti-AI Slop & Pragmatic Engineering Principles
- **Minimal Perturbation:** Jangan merombak kode di sekitar yang sedang berfungsi dengan baik (*don't fix what isn't broken*).
- **No Speculative Architecture:** Terapkan YAGNI (*You Aren't Gonna Need It*). Jangan menambahkan fitur, layer, atau konfigurasi untuk kebutuhan masa depan yang belum diminta.
- **No Code Pollution:** Bersihkan semua kode sementara, komentar debugging (`console.log`, `fmt.Println`, `print`), dan import yang tidak terpakai sebelum menyelesaikan pekerjaan.
- **Self-Documenting Code over Verbose Comments:** Tulis kode yang jelas dengan nama variabel dan fungsi yang deskriptif. Hindari komentar berlebihan yang hanya menjelaskan ulang apa yang dilakukan oleh sebaris sintaks kode.
