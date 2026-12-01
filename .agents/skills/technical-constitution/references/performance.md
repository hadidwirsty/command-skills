## Performance Optimization Principles
- **Measure First, Optimize Second:** Dilarang melakukan optimasi kode berdasarkan intuisi. Setiap perubahan performa harus didahului oleh pengukuran *baseline* yang objektif dan diverifikasi dengan pengukuran ulang.
- **Bounded Queries & Pagination:** Terapkan pembatasan dan paginasi (*limit/offset* atau *cursor-based*) berdasarkan volume data dan pola akses tabel. Dilarang menjalankan query tanpa batas pada tabel yang terus bertumbuh.
- **Avoid Premature Optimization:** Prioritaskan kejelasan kode, kebenaran fungsional, dan arsitektur yang mudah dipelihara sebelum melakukan optimasi mikro yang rumit.
