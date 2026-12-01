## Concurrency and Threading Principles
- **Race Condition Prevention:** Operasi yang memodifikasi state bersama (*shared state*) wajib diproteksi menggunakan sinkronisasi yang tepat (mutex, transaksi atomik database, *optimistic locking*).
- **Timeouts Proposional:** Terapkan batas waktu tunggu (*timeout*) proporsional dengan jenis operasi dan risikonya (ketat untuk request interaktif klien; berbatas wajar untuk background batch/pipeline). Dilarang menggantung tanpa batas waktu.
- **Cancellation Propagation:** Hormati sinyal pembatalan (`AbortController`, `context.Context`, cancellation token). Hentikan pekerjaan yang sedang berjalan jika pemanggil sudah membatalkan request.
- **Safe Resource Lifecycle:** Pastikan alokasi konkurensi (goroutine, worker thread, background task) memiliki siklus hidup yang terbatas dan dapat dihentikan (*clean exit*) untuk mencegah kebocoran resource atau thread.
