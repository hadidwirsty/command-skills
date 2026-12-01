## Dependency Management Principles
- **Version Pinning & Reproducibility:** Kunci versi dependensi menggunakan lockfile (`package-lock.json`, `go.sum`, `poetry.lock`, dll.) untuk menjamin build yang deterministik dan konsisten antar-lingkungan.
- **Minimize Dependencies:** Minimalkan dependensi eksternal. Jangan menambahkan dependensi untuk fungsi-fungsi sepele yang dapat diimplementasikan dengan aman dalam pustaka standar (*vanilla standard library*).
- **Explicit Approval Required:** Wajib meminta konfirmasi pengguna sebelum menambahkan dependensi atau library baru ke dalam project.
- **Security & License Hygiene:** Pastikan dependensi yang diusulkan memiliki lisensi yang sesuai dan bebas dari kerentanan keamanan (*vulnerabilities*) yang diketahui.
