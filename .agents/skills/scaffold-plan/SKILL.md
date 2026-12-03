---
name: scaffold-plan
description: Gunakan saat mengubah spesifikasi atau perbaikan bug menjadi rencana implementasi yang dapat diverifikasi.
---

# Scaffold Plan

1. Baca permintaan dan bagian Context Memory yang relevan jika tersedia. Periksa jalur kode, source kontrak, dan tes yang menentukan rencana. Konfirmasi jalur, simbol, dan perintah yang diklaim sudah ada. Tandai jalur baru sebagai usulan. Gunakan `knowledge-searching` bila API pustaka yang menentukan solusi belum terverifikasi.
2. Susun tugas dalam urutan dependensi. Kaitkan setiap kriteria penerimaan dengan tugas dan cara verifikasinya. Untuk fitur fullstack, kelompokkan pekerjaan menurut hasil yang bisa diverifikasi dari UI ke API dan penyimpanan yang diperlukan. Tempatkan prasyarat seperti kontrak bersama atau migrasi di depan tugas yang bergantung padanya. Catat asumsi yang memengaruhi implementasi beserta cara memeriksanya. Jika prasyarat belum diketahui, rencanakan pemeriksaannya sebelum implementasi yang bergantung padanya.
3. Gunakan pemicu di Project Standards untuk panduan domain. Saat kontrak API berubah, rencanakan perubahan sumber kontrak, handler, dan consumer terkait. Saat penyimpanan berubah, rencanakan kompatibilitas data dan migrasi sesuai risiko. Untuk perubahan perilaku yang bisa diuji otomatis, rencanakan skenario regresi dan hasil RED serta GREEN yang diharapkan. Pilih pemeriksaan lain sesuai jenis perubahan.
4. Simpan rencana ke `docs/plans/YYYY-MM-DD-<feature>-<sequence>.md`. Mulai nomor dari 1 atau lanjutkan nomor tertinggi untuk fitur tersebut. Tinjau cakupan kriteria penerimaan dan dependensi sebelum melaporkan rencana.

Untuk fitur pembuatan tugas, satu hasil yang dapat diuji adalah pengguna bisa menyimpan tugas dari form dan melihatnya di daftar. Rencanakan jalur UI, handler API, penyimpanan, dan pemeriksaan yang diperlukan untuk hasil itu. Tambahkan perilaku edit atau hapus sebagai tugas tersendiri jika diminta.

Gunakan struktur ini untuk tiap tugas. Tambahkan detail desain atau cuplikan kode jika diperlukan untuk menjelaskan keputusan yang sulit.

```markdown
### [ ] Hasil yang dapat diamati
- Area kode: jalur atau modul yang akan disentuh.
- Dependensi: tugas atau kontrak yang perlu tersedia, jika ada.
- Verifikasi: skenario, hasil yang diharapkan, serta perintah proyek yang sudah dikonfirmasi atau langkah pemeriksaan.
- Asumsi atau prasyarat yang belum terverifikasi, bila ada: cara memeriksanya.
```
