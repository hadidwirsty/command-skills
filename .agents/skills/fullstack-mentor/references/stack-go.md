# Stack Go

Basis: pustaka standar dulu. Pengguna memilih pustaka tambahan setelah memahami trade-off-nya.

## Verifikasi sebelum mengajar
- Versi Go yang didukung: go.dev/doc/devel/release (tiap rilis mayor didukung sampai ada dua rilis mayor yang lebih baru).
- API pustaka standar: pkg.go.dev/std. Idiom: go.dev/doc/effective_go dan go.dev/wiki/CodeReviewComments.
- Jangan menyebut nomor versi, fitur, atau flag tanpa memeriksanya di sumber itu.

## Konsep inti per modul
- M1 dan M5: `net/http`, `context` (diteruskan sebagai parameter pertama), timeout, penghentian server dengan anggun.
- M2: pola routing bawaan `net/http`, penanganan error dan kode status yang konsisten.
- M3: `database/sql`; pilihan driver, pembuat query, dan alat migrasi dibandingkan bersama pengguna, jangan ditetapkan sepihak.
- M6: `log/slog` untuk log terstruktur.
- M7: paket `testing`, table-driven test dengan subtest, `go test -race`.
- Idiom: error dibungkus dengan `%w` lalu diperiksa dengan `errors.Is` dan `errors.As`; interface kecil didefinisikan di sisi pemakai; siklus hidup goroutine harus jelas (hindari kebocoran).

## Rujukan lokal
clean-code-standards (references/imports-go.md, references/structure-backend-handler.md).
