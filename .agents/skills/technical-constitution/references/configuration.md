## Configuration Management Principles
- **Separation of Config and Code:** Konfigurasi dinamis (URL endpoint, kredensial, timeout, port) harus diambil dari variabel lingkungan (*environment variables*) atau config file, bukan di-hardcode ke dalam kode sumber.
- **Fail-Fast Validation:** Validasi keberadaan konfigurasi wajib saat inisialisasi aplikasi. Hentikan aplikasi secara eksplisit dengan pesan informatif jika konfigurasi penting tidak ditemukan.
- **Zero Hardcoded Secrets:** Jangan pernah menaruh password, secret key, API key, atau private certificate di dalam kode sumber maupun repository. Gunakan referensi env atau secret manager.
