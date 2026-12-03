---
name: scaffold-execute
description: Gunakan saat diminta mengimplementasikan atau melanjutkan rencana tertulis dan memverifikasi hasilnya.
---

# Scaffold Execute

## Mulai atau lanjutkan

1. Baca plan yang diminta dan Context Memory jika tersedia. Periksa branch dan working tree sebelum mengubah kode. Pertahankan perubahan yang sudah ada. Jika plan dan workspace berbeda, periksa implementasi dan kontrak yang aktif. Catat penyesuaian yang memengaruhi hasil.
2. Baca status tugas dan bagian `## Progres` jika ada. Cocokkan bukti `[x]` yang akan diandalkan dengan repositori, branch, commit `HEAD`, dan perubahan lokal yang relevan di workspace saat ini. Jika bukti hilang, termasuk pada plan lama, atau keadaan kode berbeda, periksa ulang kriteria penerimaan dan prasyarat yang terdampak sebelum menganggapnya terpenuhi. Jika perubahan ternyata hilang atau pemeriksaannya gagal, buka kembali tugas terkait. Jika pemeriksaan terhalang, catat hambatan dan lanjutkan tugas independen yang siap.

## Kerjakan dan verifikasi

1. Gunakan tiga tugas per batch sebagai ukuran bawaan. Ikuti batas cakupan yang diminta. Jika pengguna meminta seluruh plan, lanjutkan ke batch berikutnya tanpa menunggu perintah ulang. Lanjutkan tugas independen yang masih bisa dikerjakan jika tugas lain tertahan.
2. Jika satu hasil melintasi UI, API, dan penyimpanan, selesaikan dan verifikasi jalur yang diperlukan untuk hasil itu sebelum memperluas fitur. Ikuti dependensi plan dan pemicu di Project Standards. Sebelum menulis pemanggilan atau impor baru, pastikan simbol tersedia pada kode, tipe, atau versi dependensi yang dipakai. Jika API belum terverifikasi, ikuti `knowledge-searching`. Gunakan helper yang sudah ada sebelum menambah lapisan baru. Pertimbangkan delegasi bila tersedia dan diizinkan, dengan cakupan tulis yang jelas.
3. Terapkan Red–Green–Refactor untuk perubahan perilaku yang dapat diuji otomatis. Untuk perubahan lain, gunakan pemeriksaan yang sesuai dari `verification-before-completion`. Rujuk `debugging-protocol` jika penyebab kegagalan berulang belum jelas. Pertahankan tujuan tes, validasi, dan tipe saat memperbaiki kegagalan. Jangan menghapus assertion, melonggarkan pemeriksaan tipe, atau menelan error demi membuat pemeriksaan lulus.
4. Tandai tugas `[x]` setelah kriteria penerimaan dan pemeriksaannya terpenuhi. Perbarui satu bagian `## Progres` di plan yang sama setelah verifikasi atau saat pekerjaan tertahan. Untuk tiap tugas yang terverifikasi, catat identitas repositori dan branch, commit `HEAD`, serta keadaan perubahan lokal yang memengaruhi pemeriksaan. Gunakan jalur dan hash isi file lokal yang relevan, termasuk file baru, atau catat jika bersih. Simpan perintah atau skenario beserta hasilnya. Catat juga hambatan dan langkah berikutnya di bagian yang sama.
5. Tinjau diff buatan sendiri terhadap plan dan kondisi awal. Hapus perubahan di luar cakupan yang Anda buat, debug log, dan placeholder yang tersisa. Laporkan hasil, bukti verifikasi, dan pekerjaan yang belum selesai beserta alasannya.
