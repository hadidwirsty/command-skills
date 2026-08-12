---
name: brainstorming
description: "Gunakan ini SEBELUM pekerjaan kreatif apa pun — membuat fitur, membangun komponen, menambah fungsionalitas, atau mengubah perilaku. Menjelajahi maksud user, kebutuhan, dan desain sebelum implementasi."
---

# Brainstorming: Ide Menjadi Desain

Bantu mengubah ide menjadi desain dan spesifikasi yang matang melalui dialog kolaboratif yang alami.

Mulai dengan memahami konteks project saat ini, lalu ajukan pertanyaan satu per satu untuk memperhalus ide. Setelah paham apa yang akan dibangun, sajikan desain dan minta persetujuan user sebelum melanjutkan.

<HARD-GATE>
JANGAN memanggil skill implementasi apa pun, menulis kode, scaffold project, atau mengambil tindakan implementasi apa pun sampai kamu telah mempresentasikan desain dan user telah menyetujuinya. Ini berlaku untuk SETIAP project, tidak peduli seberapa sederhananya.
</HARD-GATE>

## Anti-Pattern: "Ini Terlalu Sederhana untuk Perlu Desain"

Setiap project melewati proses ini. Todo list, utilitas satu fungsi, perubahan konfigurasi — semuanya. Project "sederhana" adalah tempat asumsi yang tidak diperiksa menyebabkan pekerjaan terbuang paling banyak. Desain bisa singkat (beberapa kalimat untuk project yang benar-benar sederhana), tetapi kamu HARUS mempresentasikannya dan mendapatkan persetujuan.

## BAHASA
Seluruh output percakapan — status, pertanyaan klarifikasi, laporan, desain, dan pesan ke user — WAJIB menggunakan **Bahasa Indonesia**. Kode, nama file, identifier teknis, dan konten dokumen teknis tetap dalam Bahasa Inggris.

## CONTEXT
- Context Memory: `.agents/rules/project-context.md` — baca terlebih dahulu untuk memahami stack, arsitektur, dan konvensi project yang sedang aktif.

## Checklist (Urut, WAJIB)

Kamu HARUS menyelesaikan setiap item berikut secara berurutan:

1. **Jelajahi konteks project** — periksa file, docs, dan commit terkini
2. **Tawarkan visual companion secara tepat waktu** — BUKAN di awal. Hanya tawarkan saat ada pertanyaan yang akan lebih jelas divisualisasikan daripada dijelaskan; jika tidak ada, jangan tawarkan sama sekali.
3. **Ajukan pertanyaan klarifikasi** — satu per satu, pahami tujuan / batasan / kriteria sukses
4. **Usulkan 2–3 pendekatan** — dengan trade-off dan rekomendasi kamu
5. **Presentasikan desain** — per bagian sesuai kompleksitasnya; minta persetujuan user setelah tiap bagian
6. **Tulis design doc** — simpan ke `docs/specs/YYYY-MM-DD-<topik>-design.md`
7. **Self-review spesifikasi** — cek cepat untuk placeholder, kontradiksi, ambiguitas, dan scope
8. **User mereview spesifikasi** — minta user membaca file spec sebelum melanjutkan
9. **Transisi ke implementasi** — lanjutkan ke `/scaffold-plan` untuk membuat rencana implementasi

## Alur Proses

```
Jelajahi konteks project
        ↓
Ajukan pertanyaan klarifikasi (satu per satu)
        ↓
Usulkan 2–3 pendekatan + trade-off
        ↓
Presentasikan desain (per bagian)
        ↓
User setuju? ──[tidak, revisi]──→ kembali ke presentasi desain
        ↓ [ya]
Tulis design doc → simpan ke docs/specs/
        ↓
Self-review spek (perbaiki inline)
        ↓
User review spek?──[perubahan diminta]──→ kembali ke tulis design doc
        ↓ [disetujui]
Lanjut ke /scaffold-plan
```

**State terminal adalah memanggil `/scaffold-plan`.** Jangan langsung ke implementasi atau coding. Satu-satunya yang kamu lakukan setelah brainstorming selesai adalah membuat rencana kerja via `/scaffold-plan`.

## Proses Detail

### Memahami Ide

- Cek kondisi project saat ini lebih dulu (file, docs, commit terkini)
- Sebelum mengajukan pertanyaan detail, nilai scope-nya: jika request menggambarkan beberapa subsistem independen (mis. "bangun platform dengan chat, file storage, billing, dan analitik"), tandai ini segera. Jangan habiskan pertanyaan untuk memperhalus detail project yang perlu didekomposisi dulu.
- Jika project terlalu besar untuk satu spesifikasi, bantu user memecahnya menjadi milestone yang lebih kecil sebelum melanjutkan.
- Ajukan pertanyaan yang berfokus pada *tujuan bisnis* dan *pengalaman user* — bukan detail teknis implementasi.

### Mengusulkan Pendekatan

Untuk setiap pendekatan, sertakan:
- Deskripsi singkat pendekatan
- Kelebihan utama
- Kekurangan / risiko
- Rekomendasi kamu (dan alasannya)

### Presentasi Desain

Bagi desain menjadi bagian-bagian yang logis (misal: UI/UX flow, arsitektur data, API contracts, state management). Sajikan satu bagian, tanyakan apakah user setuju, baru lanjut ke bagian berikutnya.

### Menulis Design Doc

Format minimum design doc:

```markdown
# [Nama Fitur/Proyek] — Design Document

**Tanggal:** YYYY-MM-DD
**Status:** Draft / Approved

## Ringkasan
[Satu paragraf menjelaskan apa yang dibangun dan mengapa]

## Tujuan & Kriteria Sukses
- [ ] ...

## Pendekatan yang Dipilih
[Jelaskan pendekatan yang disetujui]

## Design Decisions
[Keputusan penting dan alasannya]

## Out of Scope
[Apa yang TIDAK akan dibangun dalam iterasi ini]

## Open Questions
[Pertanyaan yang belum terjawab]
```

### Self-Review Checklist

Sebelum menyerahkan spek ke user untuk review, periksa:
- [ ] Tidak ada placeholder seperti `[TBD]` atau `TODO` yang belum diisi
- [ ] Tidak ada kontradiksi antar bagian
- [ ] Tidak ada ambiguitas dalam kriteria sukses
- [ ] Scope sudah realistis untuk satu iterasi
- [ ] Tech stack sesuai dengan `project-context.md`
