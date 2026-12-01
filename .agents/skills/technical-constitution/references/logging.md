## Logging and Observability Principles
- **Meaningful Log Context:** Setiap log error atau kejadian penting wajib menyertakan konteks yang cukup untuk penelusuran (ID entitas, nama operasi, status code, error message).
- **Appropriate Log Levels:** Gunakan level log secara proporsional (`DEBUG` untuk rincian dev, `INFO` untuk alur siklus hidup normal, `WARN` untuk anomali yang dapat pulih, `ERROR` untuk kegagalan operasi).
- **Sensitive Data Redaction:** Pastikan data sensitif pengguna (password, token auth, nomor kartu kredit, PII) disamarkan (*redacted*) sebelum dicatat ke log.
- **Follow Project Logging Conventions:** Gunakan mekanisme logging standar project yang sudah ada (jangan memaksa library logging baru jika sudah ada logger yang digunakan).
