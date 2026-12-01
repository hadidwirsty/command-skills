## Data Serialization and Schema Evolution Principles
- **Additive Evolution:** Perubahan skema data (database, API payload, message queue) harus bersifat aditif (*additive*). Tambahkan field baru sebagai opsional untuk menjamin kompatibilitas mundur (*backward compatibility*).
- **Graceful Deserialization:** Parsing serialisasi harus toleran terhadap field yang tidak dikenal atau field opsional bernilai kosong (*null/undefined safety*).
- **Data Integrity Constraints:** Terapkan batasan integritas data pada tingkat database (tipe data yang tepat, foreign key, unique constraint, check constraint) sebagai pertahanan lapis utama.
