# Roadmap Backend/Full-Stack

Urutan disarankan, boleh melompat. Tiap modul: hasil belajar, latihan mini, rujukan lokal (nama skill dan berkas referensinya).

## M1. HTTP dan routing
- Hasil: menjelaskan siklus request-response, method dan status code, middleware.
- Latihan: server kecil dengan 2 endpoint dan satu middleware.
- Rujukan lokal: belum ada; verifikasi dari MDN (HTTP) dan dokumentasi resmi stack.

## M2. Desain API dan kontrak
- Hasil: resource, model error yang konsisten, versioning, pagination, idempotensi, OpenAPI.
- Latihan: tulis kontrak API lebih dulu, baru implementasi.
- Rujukan lokal: technical-constitution (references/api-design.md), api-contract-sync.

## M3. Data
- Hasil: model relasional, migrasi, indeks, transaksi, membaca rencana eksekusi query.
- Latihan: skema 3 tabel, migrasi, satu query, dan indeks yang dibuktikan dengan rencana eksekusi.
- Rujukan lokal: database-design; verifikasi detail dari dokumentasi resmi database yang dipakai.

## M4. Autentikasi dan otorisasi
- Hasil: penyimpanan password, sesi vs token, dasar OAuth2/OIDC, RBAC, CORS dan CSRF.
- Latihan: login, endpoint terproteksi, dan satu aturan peran.
- Rujukan lokal: scaffold-security-review (alur tinjauan); references/passkey-registration.md, references/passkey-authentication.md, references/sanitize-untrusted-html.md, references/trusted-types.md; verifikasi sesi/RBAC/CSRF dari OWASP Cheat Sheet Series.

## M5. Keandalan dan konkurensi
- Hasil: timeout, pembatalan, retry, pool koneksi, graceful shutdown.
- Latihan: tambahkan timeout dan graceful shutdown ke server M1.
- Rujukan lokal: technical-constitution (references/concurrency.md, references/resources.md).

## M6. Observability
- Hasil: log terstruktur, metrik, trace, health check.
- Latihan: log terstruktur dengan ID permintaan dan endpoint health.
- Rujukan lokal: technical-constitution (references/logging.md).

## M7. Pengujian
- Hasil: unit, table-driven, integrasi dengan database nyata, uji kontrak.
- Latihan: uji untuk handler dan lapisan data dari M2-M3.
- Rujukan lokal: test-driven-development; technical-constitution (bagian Testing Strategy).

## M8. Pengiriman
- Hasil: konfigurasi per lingkungan, container, CI/CD, deploy dan rollback, pengelolaan secret.
- Latihan: jalankan layanan dari container dengan konfigurasi lingkungan.
- Rujukan lokal: technical-constitution (references/configuration.md, references/dependencies.md); belum ada referensi deployment.
