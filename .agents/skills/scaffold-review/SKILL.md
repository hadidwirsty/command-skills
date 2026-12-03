---
name: scaffold-review
description: Gunakan saat diminta meninjau PR, perubahan lokal, rentang commit, atau file tertentu untuk menemukan regresi dan risiko.
---

# Scaffold Review

## Tentukan cakupan

Gunakan target yang diminta pengguna dan sebutkan cakupan dalam hasil. Saat membuka definisi, caller, kontrak, atau tes, gunakan versi kode yang sama dengan sisi diff yang sedang diperiksa.

- **PR atau branch fitur.** Gunakan base dan head yang sebenarnya, lalu jalankan `git diff <base>...<head>` untuk melihat semua perubahan sejak merge base. Baca isi dari commit head lewat `git show <head>:<path>` dan pakai merge base saat memeriksa sisi sebelum perubahan. Jika base atau head tidak dapat ditentukan, minta referensi yang diperlukan atau laporkan cakupan yang dapat diperiksa.
- **Rentang commit.** Gunakan `git diff <base> <head>` untuk membandingkan dua titik yang diberikan. Baca isi dari ref pada sisi diff yang sedang diperiksa, misalnya `git show <head>:<path>` untuk versi setelah perubahan.
- **Perubahan lokal.** Periksa `git diff --cached` untuk staged, `git diff` untuk unstaged, dan `git ls-files --others --exclude-standard` untuk file baru. Gunakan `git show :<path>` untuk membuka versi staged dari index. Baca working tree untuk perubahan unstaged dan file baru yang relevan. Jika satu file muncul di kedua diff, telusuri masing-masing versi sesuai cakupannya. Gunakan cakupan lokal ketika pengguna meminta review perubahan saat ini tanpa memberikan referensi lain.
- **File tertentu.** Batasi pemeriksaan pada file yang diminta dan buka dependensinya jika dibutuhkan untuk membuktikan temuan.

## Tinjau perubahan

1. Jika ada plan, spesifikasi, atau kriteria penerimaan pada permintaan atau deskripsi PR, cocokkan hasil yang dijanjikan dengan perubahan. Mulai dari diff lalu buka fungsi, caller, kontrak, dan tes yang diperlukan untuk membuktikan temuan. Pastikan perubahan memperkenalkan atau memperburuk masalah. Telusuri kondisi pemicu sampai dampaknya sebelum menyebutnya regresi.
2. Untuk perubahan fullstack, telusuri jalur yang berubah dari interaksi UI ke kontrak, handler, dan penyimpanan atau respons yang dikonsumsi kembali oleh UI. Periksa jalur berhasil dan jalur gagal yang relevan. Gunakan panduan domain yang dipicu perubahan.
3. Prioritaskan regresi fungsional, keamanan, integritas data, kontrak API, dan celah tes yang berdampak. Sertakan temuan gaya bila dampaknya konkret dan pemeriksaannya belum ditangani alat proyek. Jika konteks yang tersedia hanya menunjukkan dugaan, sebutkan pemeriksaan yang masih dibutuhkan.
4. Urutkan temuan menurut dampak. Cantumkan file dan baris yang sudah dilihat, skenario pemicu, dampak, arah perbaikan, dan apakah temuan perlu diperbaiki sebelum merge. Sebutkan pemeriksaan yang dijalankan dan keterbatasannya. Jika tidak ada temuan, nyatakan hasilnya dan sebutkan risiko yang belum teruji jika ada. Jalankan tes hanya sebagai bukti untuk versi kode yang benar-benar diuji. Jika tes dijalankan di working tree yang berbeda dari ref atau index yang direview, laporkan perbedaannya.
