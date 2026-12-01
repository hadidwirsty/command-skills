## API Design Principles
- **Contract Compatibility:** Hormati kontrak API eksisting. Dilarang mengubah skema request/response publik tanpa kesepakatan versi baru.
- **Semantic Status & Methods:** Gunakan HTTP method (GET, POST, PUT, PATCH, DELETE) dan status code yang sesuai secara semantik, dengan tetap menghormati konvensi arsitektur API yang sudah mapan pada project.
- **URL Versioning:** Jika pembagian versi API diperlukan (misal: `/v1/`, `/v2/`), sinkronkan spesifikasi skema dengan versi URL yang bersangkutan tanpa mengubah kontrak versi lama secara diam-diam.
- **Strict Input Validation:** Seluruh input dari boundary luar (request body, query param, headers) wajib divalidasi terhadap skema tipe yang ketat sebelum diproses oleh domain logic.
- **Idempotency:** Operasi kritis (pembayaran, mutasi transaksi keuangan) harus mendukung mekanisme idempoten (misal: `Idempotency-Key`) untuk mencegah eksekusi ganda akibat retry jaringan.
