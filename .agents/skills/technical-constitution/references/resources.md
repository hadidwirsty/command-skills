## Resource and Memory Management Principles
- **Deterministic Cleanup:** Setiap resource yang dialokasikan (file handle, database connection, network socket, timer) wajib ditutup atau dilepaskan secara deterministik (`defer`, `finally`, `using`, *try-with-resources*).
- **Streaming over Buffering:** Untuk data berukuran besar atau bertumbuh (upload/download file besar, payload data masif), gunakan teknik streaming atau batching terukur daripada memuat seluruh payload ke memori.
- **Bounded Resource Limits:** Terapkan batasan wajar pada kapasitas antrean, buffer memori, dan ukuran payload maksimum untuk melindungi aplikasi dari kehabisan memori (*out of memory*).
