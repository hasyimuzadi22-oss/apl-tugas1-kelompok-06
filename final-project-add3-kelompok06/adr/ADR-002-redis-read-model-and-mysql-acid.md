# ADR-002: Pemisahan Read-Model (Redis) dan Transaksi RDBMS (MySQL ACID)
- **Status:** Accepted
- **Tanggal:** 2026-12-23
- **Konteks:** Akses dasbor jadwal pribadi memerlukan respons cepat (< 1,5 dtk) tanpa membebani basis data utama, sementara transaksi dan *audit log* butuh ketahanan tinggi (QA-02, QA-03).
- **Alternatif:**
  1. Kueri *join* langsung ke MySQL (selalu segar, berat saat puncak).
  2. Redis *read-model cache* + *event-driven invalidation* berdampingan dengan MySQL ACID (dipilih).
- **Keputusan:** Memakai Redis untuk pembacaan dasbor dan MySQL Cluster ACID untuk validasi, alokasi ruang, serta *audit log*.
- **Konsekuensi:** Baca lebih cepat, tetapi membutuhkan *invalidation* presisi untuk mencegah *stale data*.
- **Rujukan:** UTS Kelompok 6 (U3, U7), Sharma & Kumar (2024).
