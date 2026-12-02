> **Sumber:** https://github.com/miqdadbadjuber/anti-slop/blob/6437589dbe16b664f2f4e09ec93d66ab3452b3b5/skills/antislop-code/SKILL.md
> **Lisensi:** MIT, Copyright (c) 2026 Miqdad Badjuber (antislop) (lihat THIRD_PARTY_NOTICES.md di root repo) | **Perubahan:** adaptasi ringkas (anti-pattern komentar AI, daftar komentar yang dipertahankan, dan checklist) tanpa rujukan antislop.md

# Anti-Slop Code Comment Hygiene Reference

Gunakan panduan ini saat menulis, meninjau, atau membersihkan komentar kode. Fokus hanya pada komentar yang memberi informasi baru; jangan mengubah logika kode saat tugas hanya membersihkan komentar.

## 1. Komentar yang Harus Dihapus (Tidak Menambah Nilai)
- **Pemisah dekoratif & banner:** `// === HELPERS ===`, kotak ASCII, atau header ALL-CAPS untuk membagi file pendek.
- **Mengulang hal yang sudah jelas:** `// increment counter` di atas `count++`, atau *signature echo* yang hanya menyalin nama parameter/return.
- **Narasi alur langkah demi langkah:** `// Step 1: validate input`, `// Step 2: save to DB` pada setiap baris fungsi pendek.
- **Label kosong & TODO kabur:** `// TODO: fix later` tanpa tugas/konteks konkret.
- **Emoji dekoratif & penanda akhir blok:** `// 🚀 init` atau `// end if` / `// end function`.
- **Penjelasan berlebihan & nada kaku:** paragraf panjang untuk sesuatu yang cukup satu baris singkat bergaya *sentence case*.

## 2. Bukan Larangan Total (Wajib Dipertahankan)
Jangan hapus komentar yang menjelaskan **alasan (*why*)** atau batasan yang tidak terlihat dari sintaks kode:
- Logika bisnis dan intensi non-trivial
- Keputusan arsitektur dan *trade-off* performa
- Pertimbangan keamanan dan perilaku konkurensi
- Detail protokol, kontrak API eksternal, dan *workaround* bug pihak ketiga
- *Edge case*, asumsi penting, serta catatan lisensi/hukum

*(Tetap jaga keringkasan: satu baris untuk satu fakta, maksimal dua baris bila baris kedua membawa fakta baru.)*

## Code Comment Checklist
- [ ] Setiap komentar menambah informasi (*why*/batasan) yang tidak sudah dijelaskan oleh kode itu sendiri
- [ ] Bebas pemisah dekoratif, banner ALL-CAPS, emoji hiasan, dan penanda akhir blok
- [ ] Bebas pengulangan kode yang jelas, *signature echo*, narasi langkah per baris, dan TODO kabur
- [ ] Kepadatan maksimal satu komentar per blok logis (bukan per baris), 1–2 baris singkat bergaya *sentence case*
- [ ] Saat membersihkan komentar, logika kode tidak ikut diubah
