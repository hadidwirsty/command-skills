# Verifikasi di Browser

Gunakan panduan ini untuk perubahan yang perlu diamati pada UI yang dirender, seperti layout responsif, keyboard, fokus, atau form yang berinteraksi dengan API.

1. Gunakan browser Antigravity jika tersedia dan diizinkan, atau runner browser yang sudah dipakai proyek. Gunakan server pengembangan atau lingkungan uji yang diizinkan. Jika server belum berjalan, gunakan perintah proyek dan pastikan halaman target siap sebelum menjalankan skenario.
2. Pilih rute, data uji, viewport, dan keadaan UI yang diperlukan untuk melihat perubahan. Periksa DOM yang sudah dirender dan tunggu tanda kesiapan yang spesifik, seperti kontrol yang bisa digunakan atau hasil yang muncul. Gunakan kontrol yang sama dengan pengguna, termasuk keyboard jika relevan.
3. Bandingkan hasil dengan kriteria penerimaan. Laporkan rute atau komponen, skenario, hasil yang diamati, dan detail seperti viewport jika berpengaruh. Ambil tangkapan layar bila menjadi bukti visual yang berguna. Jika pemeriksaan terhalang, gunakan pemeriksaan yang tersedia dan sebutkan skenario yang belum terverifikasi.

| Perubahan | Skenario terarah |
|---|---|
| Dialog atau navigasi keyboard | Buka dialog dengan keyboard, periksa fokus awal dan urutan tab, lalu periksa pengembalian fokus ke pemicu setelah ditutup. Jika dialog modal, periksa bahwa fokus tetap di dalam selama terbuka. |
| Layout responsif | Periksa lebar layar terdampak dan ukuran di sekitar breakpoint yang diubah. Cek overflow, elemen yang terpotong, dan apakah kontrol tetap dapat digunakan. |
| Form yang memanggil API | Gunakan data uji untuk memeriksa alur berhasil dan satu alur gagal yang relevan. Periksa tampilan status dan apakah pengguna dapat memperbaiki input atau mencoba lagi sesuai rancangan. |
