> **Sumber:** https://github.com/miqdadbadjuber/anti-slop/blob/6437589dbe16b664f2f4e09ec93d66ab3452b3b5/skills/antislop-ui/SKILL.md
> **Lisensi:** MIT, Copyright (c) 2026 Miqdad Badjuber (antislop) (lihat THIRD_PARTY_NOTICES.md di root repo) | **Perubahan:** adaptasi ringkas (pola inti UI, App/Dashboard, motion, performa, dan checklist) tanpa rujukan antislop.md

# Anti-Slop UI & Dashboard Reference

Gunakan panduan ini untuk menghindari pola antarmuka generik khas AI pada landing page, aplikasi web, maupun dashboard.

## 1. Visual, Warna, & Dekorasi
- **Hindari palet & efek bawaan AI:** jangan memakai gradien biru-ungu generik, *glassmorphism* di seluruh halaman, *border-radius* berlebihan di semua elemen, bayangan terlalu kabur, *glow* dekoratif, grid latar kosong, atau mode gelap tanpa alasan konteks.
- **Satu aksen yang disengaja:** gunakan warna aksen hanya pada momen kunci (CTA utama, status aktif), bukan disebar ke setiap komponen.
- **Hindari dekorasi klise:** tanpa emoji dekoratif di heading/tombol/bullet, tanpa panah kecil di setiap tombol, tanpa garis warna di tepi kiri kartu tanpa makna semantik, tanpa *capsule/eyebrow pill badge* di atas `<h1>` yang hanya mengulang judul, tanpa titik status berkedip tanpa status nyata, dan tanpa jendela terminal palsu.

## 2. Layout, Komponen, & Alur
- **Variasikan ritme seksi:** jangan mengulang susunan kartu seragam (*copy-paste feature cards*), *bento grid* generik, bagian "How It Works" yang selalu 3 langkah, baris logo "Trusted By" fiktif, 3 kolom pricing dengan satu kartu "Most Popular", atau footer 4 kolom template.
- **Semua kontrol harus hidup:** setiap tautan navigasi dan tombol wajib punya tujuan/aksi nyata atau label eksplisit (*Segera hadir* / *Coming soon*). Tidak boleh ada tombol atau tautan mati.

## 3. App & Dashboard (Krusial untuk Aplikasi Bisnis)
- **Desain sekitar keputusan pengguna:** jangan otomatis memakai kerangka *sidebar + baris stat card + grafik + tabel* jika alur kerja pengguna membutuhkan tata letak lain.
- **Navigasi terdesain penuh:** kelompokkan menu dengan jelas, pastikan penanda halaman aktif tetap terlihat saat sidebar diciutkan maupun di mobile, dan pastikan pemicu mobile bekerja.
- **Nol data rekaan:** setiap angka KPI, delta persentase, *activity feed*, dan baris tabel harus data nyata atau placeholder berlabel jujur. Untuk input form, pakai placeholder jujur (mis. `nama@domain.com`), bukan data seolah nyata (`John Doe`).
- **Grafik harus menjawab pertanyaan nyata:** jangan menaruh grafik hiasan tanpa keputusan yang didukung.
- **State informatif:** state *empty*, *loading*, dan *error* harus menyebut penyebab dan aksi berikutnya, bukan sekadar teks kosong `"Tidak ada data"`.

## 4. Motion & Performa Halaman
- **Motion bertujuan:** hindari animasi loop/pulse tanpa henti dan tumpukan animasi template. Hormati `prefers-reduced-motion`.
- **Media & skrip sehat:** beri dimensi eksplisit pada gambar/media untuk mencegah *layout shift* (CLS), muat gambar hero dengan `fetchpriority="high"` (jangan *lazy-load*), dan hindari skrip pihak ketiga yang memblokir render.

## UI Anti-Slop Checklist
- [ ] Palet berasal dari arah desain/identitas proyek, bukan gradien bawaan AI; aksen hanya di titik kunci
- [ ] Bebas emoji dekoratif, *eyebrow pill* pengulang judul, *glow*/glass berlebihan, dan titik status palsu
- [ ] Ritme seksi bervariasi; bebas *bento grid* generik, terminal palsu, dan template 3-langkah/pricing klise
- [ ] Seluruh navigasi dan kontrol interaktif berfungsi nyata atau berlabel eksplisit
- [ ] Layar app/dashboard disusun sesuai keputusan pengguna dengan navigasi mobile & collapse yang bekerja
- [ ] Nol metrik/angka/feed rekaan; state *empty*/*loading*/*error* menyebut penyebab & aksi berikutnya
- [ ] Media berukuran eksplisit, hero memakai `fetchpriority="high"`, tanpa loop animasi tak berujung
