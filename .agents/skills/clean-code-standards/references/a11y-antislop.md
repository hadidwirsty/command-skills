> **Sumber:** https://github.com/miqdadbadjuber/anti-slop/blob/6437589dbe16b664f2f4e09ec93d66ab3452b3b5/skills/antislop-human/SKILL.md
> **Lisensi:** MIT, Copyright (c) 2026 Miqdad Badjuber (antislop) (lihat THIRD_PARTY_NOTICES.md di root repo) | **Perubahan:** adaptasi ringkas (kontras, keyboard, focus, zoom/mobile, affordance, dan checklist) tanpa skrip Python dan tanpa rujukan antislop.md

# Anti-Slop Accessibility & Interaction Reference

Melengkapi `frontend-practices.md` dan `accessible-error-announcement.md` dengan pola kegagalan aksesibilitas praktis yang sering muncul pada antarmuka buatan AI.

## 1. Warna & Kontras
- **Kontras teks & non-teks:** teks normal wajib memenuhi WCAG AA `4.5:1` (`3:1` untuk teks besar); batas komponen interaktif (input, tombol, indikator status, ikon penting) wajib minimal `3:1` terhadap latar belakangnya.
- **Hindari halusinasi abu-abu di atas abu-abu:** jangan menempatkan teks abu-abu muda di atas latar abu-abu/kartu lembut tanpa memverifikasi rasio kontras di mode terang maupun gelap.
- **Teks di atas foto atau gradien:** wajib menggunakan *scrim*/overlay gelap atau latar solid yang menjamin keterbacaan di seluruh area teks.

## 2. Keyboard, Fokus, & State
- **Jangan pernah menghapus outline fokus tanpa pengganti:** dilarang menulis `outline: none` / `focus:outline-none` kecuali diganti indikator fokus ber-kontras tinggi (`focus-visible:ring-*`).
- **Operabel penuh lewat keyboard:** urutan `Tab` harus logis, dialog/modal/popover wajib bisa ditutup dengan tombol `Escape`, dan tidak boleh ada pola yang hanya bekerja dengan mouse (*hover-only*).
- **Jangan mengandalkan warna saja:** state *error*, *success*, *loading*, dan *empty* harus disertai ikon atau teks yang jelas.

## 3. Zoom & Penggunaan Mobile
- **Teks dapat diperbesar hingga 200%:** hindari tinggi kontainer tetap (`height` piksel kaku + `overflow: hidden`) yang memotong teks saat pengguna memperbesar ukuran huruf browser.
- **Keyboard mobile tidak menutupi input aktif:** pastikan input yang sedang fokus tetap terlihat dan form dapat digulir saat keyboard virtual muncul.

## 4. Interaction Affordances & Semantik
- **Gunakan elemen native:** jangan memakai `<div>` atau `<span>` dengan `onClick` sebagai pengganti `<button>` atau `<a>`.
- **Kursor & state interaktif:** setiap kontrol aktif menampilkan `cursor: pointer` serta state `hover`, `active`, dan `disabled` yang jelas.
- **Nama aksesibel & label nyata:** tombol ikon-saja wajib memiliki `aria-label` (atau teks `sr-only`); setiap field form wajib memiliki `<label>` yang terhubung, bukan hanya `placeholder`.
- **Hormati preferensi gerak:** nonaktifkan atau kurangi animasi saat `@media (prefers-reduced-motion: reduce)` aktif.
- **Semantik dokumen penuh** *(khusus halaman utuh, bukan komponen tunggal)*: `<html lang>`, satu `<main>` bersama `<header>`/`<nav>`/`<footer>`, satu `<h1>` tanpa melompati level heading, dan `<title>` yang unik.

## Human & A11y Checklist
- [ ] Kontras teks (`4.5:1`) dan komponen non-teks (`3:1`) terpenuhi di semua tema, termasuk di atas foto/gradien
- [ ] Indikator fokus terlihat jelas pada tiap elemen interaktif; tidak ada `outline: none` tanpa pengganti
- [ ] Semua aksi dapat diakses lewat keyboard; dialog dapat ditutup dengan `Escape`
- [ ] State *empty*, *loading*, dan *error* tidak bergantung pada warna saja
- [ ] Teks aman diperbesar 200% tanpa terpotong; keyboard mobile tidak menutup input aktif
- [ ] Kontrol memakai elemen native, `cursor: pointer`, label/`aria-label` lengkap, dan menghormati `prefers-reduced-motion`
