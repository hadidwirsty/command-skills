---
name: technical-constitution
description: "Technical constitution and engineering standard for architecture, testability, security, reliability, and anti-AI slop guardrails"
---

# Technical Constitution

Dokumen ini mendefinisikan standar teknis, arsitektur, keamanan, dan keandalan kode untuk mencegah *AI slop*, *over-engineering*, dan regresi fungsional.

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

## Concurrency and Threading Principles
- **Race Condition Prevention:** Operasi yang memodifikasi state bersama (*shared state*) wajib diproteksi menggunakan sinkronisasi yang tepat (mutex, transaksi atomik database, *optimistic locking*).
- **Timeouts Proposional:** Terapkan batas waktu tunggu (*timeout*) proporsional dengan jenis operasi dan risikonya (ketat untuk request interaktif klien; berbatas wajar untuk background batch/pipeline). Dilarang menggantung tanpa batas waktu.
- **Cancellation Propagation:** Hormati sinyal pembatalan (`AbortController`, `context.Context`, cancellation token). Hentikan pekerjaan yang sedang berjalan jika pemanggil sudah membatalkan request.
- **Safe Resource Lifecycle:** Pastikan alokasi konkurensi (goroutine, worker thread, background task) memiliki siklus hidup yang terbatas dan dapat dihentikan (*clean exit*) untuk mencegah kebocoran resource atau thread.

---

## Resource and Memory Management Principles
- **Deterministic Cleanup:** Setiap resource yang dialokasikan (file handle, database connection, network socket, timer) wajib ditutup atau dilepaskan secara deterministik (`defer`, `finally`, `using`, *try-with-resources*).
- **Streaming over Buffering:** Untuk data berukuran besar atau bertumbuh (upload/download file besar, payload data masif), gunakan teknik streaming atau batching terukur daripada memuat seluruh payload ke memori.
- **Bounded Resource Limits:** Terapkan batasan wajar pada kapasitas antrean, buffer memori, dan ukuran payload maksimum untuk melindungi aplikasi dari kehabisan memori (*out of memory*).

---

## API Design Principles
- **Contract Compatibility:** Hormati kontrak API eksisting. Dilarang mengubah skema request/response publik tanpa kesepakatan versi baru.
- **Semantic Status & Methods:** Gunakan HTTP method (GET, POST, PUT, PATCH, DELETE) dan status code yang sesuai secara semantik, dengan tetap menghormati konvensi arsitektur API yang sudah mapan pada project.
- **URL Versioning:** Jika pembagian versi API diperlukan (misal: `/v1/`, `/v2/`), sinkronkan spesifikasi skema dengan versi URL yang bersangkutan tanpa mengubah kontrak versi lama secara diam-diam.
- **Strict Input Validation:** Seluruh input dari boundary luar (request body, query param, headers) wajib divalidasi terhadap skema tipe yang ketat sebelum diproses oleh domain logic.
- **Idempotency:** Operasi kritis (pembayaran, mutasi transaksi keuangan) harus mendukung mekanisme idempoten (misal: `Idempotency-Key`) untuk mencegah eksekusi ganda akibat retry jaringan.

---

## Testing Strategy
- **Evidence-Based Verification:** Pengujian harus diverifikasi dengan eksekusi nyata pada environment lokal. Dilarang mengasumsikan tes lulus tanpa menjalankan perintah test runner.
- **Proportional Risk-Based Testing:** Tulis tes yang sepadan dengan risiko dan cakupan perubahan. Prioritaskan jalur kritis bisnis (*happy path* transaksi utama) dan skenario batas (*edge cases*, input invalid, kegagalan jaringan).
- **Test Independence:** Setiap test case harus mandiri dan independen. Tidak boleh bergantung pada urutan eksekusi tes lain atau state global yang tertinggal.
- **Transparent Reporting:** Jika lingkungan lokal tidak memiliki test runner atau dependencies pengujian belum tersedia, laporkan secara transparan status tersebut tanpa mengarang hasil uji.

---

## Configuration Management Principles
- **Separation of Config and Code:** Konfigurasi dinamis (URL endpoint, kredensial, timeout, port) harus diambil dari variabel lingkungan (*environment variables*) atau config file, bukan di-hardcode ke dalam kode sumber.
- **Fail-Fast Validation:** Validasi keberadaan konfigurasi wajib saat inisialisasi aplikasi. Hentikan aplikasi secara eksplisit dengan pesan informatif jika konfigurasi penting tidak ditemukan.
- **Zero Hardcoded Secrets:** Jangan pernah menaruh password, secret key, API key, atau private certificate di dalam kode sumber maupun repository. Gunakan referensi env atau secret manager.

---

## Performance Optimization Principles
- **Measure First, Optimize Second:** Dilarang melakukan optimasi kode berdasarkan intuisi. Setiap perubahan performa harus didahului oleh pengukuran *baseline* yang objektif dan diverifikasi dengan pengukuran ulang.
- **Bounded Queries & Pagination:** Terapkan pembatasan dan paginasi (*limit/offset* atau *cursor-based*) berdasarkan volume data dan pola akses tabel. Dilarang menjalankan query tanpa batas pada tabel yang terus bertumbuh.
- **Avoid Premature Optimization:** Prioritaskan kejelasan kode, kebenaran fungsional, dan arsitektur yang mudah dipelihara sebelum melakukan optimasi mikro yang rumit.

---

## Data Serialization and Schema Evolution Principles
- **Additive Evolution:** Perubahan skema data (database, API payload, message queue) harus bersifat aditif (*additive*). Tambahkan field baru sebagai opsional untuk menjamin kompatibilitas mundur (*backward compatibility*).
- **Graceful Deserialization:** Parsing serialisasi harus toleran terhadap field yang tidak dikenal atau field opsional bernilai kosong (*null/undefined safety*).
- **Data Integrity Constraints:** Terapkan batasan integritas data pada tingkat database (tipe data yang tepat, foreign key, unique constraint, check constraint) sebagai pertahanan lapis utama.

---

## Logging and Observability Principles
- **Meaningful Log Context:** Setiap log error atau kejadian penting wajib menyertakan konteks yang cukup untuk penelusuran (ID entitas, nama operasi, status code, error message).
- **Appropriate Log Levels:** Gunakan level log secara proporsional (`DEBUG` untuk rincian dev, `INFO` untuk alur siklus hidup normal, `WARN` untuk anomali yang dapat pulih, `ERROR` untuk kegagalan operasi).
- **Sensitive Data Redaction:** Pastikan data sensitif pengguna (password, token auth, nomor kartu kredit, PII) disamarkan (*redacted*) sebelum dicatat ke log.
- **Follow Project Logging Conventions:** Gunakan mekanisme logging standar project yang sudah ada (jangan memaksa library logging baru jika sudah ada logger yang digunakan).

---

## Dependency Management Principles
- **Version Pinning & Reproducibility:** Kunci versi dependensi menggunakan lockfile (`package-lock.json`, `go.sum`, `poetry.lock`, dll.) untuk menjamin build yang deterministik dan konsisten antar-lingkungan.
- **Minimize Dependencies:** Minimalkan dependensi eksternal. Jangan menambahkan dependensi untuk fungsi-fungsi sepele yang dapat diimplementasikan dengan aman dalam pustaka standar (*vanilla standard library*).
- **Explicit Approval Required:** Wajib meminta konfirmasi pengguna sebelum menambahkan dependensi atau library baru ke dalam project.
- **Security & License Hygiene:** Pastikan dependensi yang diusulkan memiliki lisensi yang sesuai dan bebas dari kerentanan keamanan (*vulnerabilities*) yang diketahui.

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
