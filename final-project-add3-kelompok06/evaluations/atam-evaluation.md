# Evaluasi Arsitektur — ATAM Tereduksi (Sub-Modul Jadwal Kuliah & Ruang SIAKAD UMI)

- **Metode & Alasan:** ATAM tereduksi dipilih karena dokumen berupa artefak desain berbasis UTS Kelompok 6 tanpa lingkungan produksi aktual; keterbatasan: belum ada pengukuran *load test* atau *chaos test* riil.
- **Ruang Lingkup:** Validasi bentrok sinkron (`QA-01`), dasbor & notifikasi (`QA-02`), sinkronisasi lintas modul & audit (`QA-03`), dan kontrol akses (`QA-04`).
- **Peserta / Tanggal:** Kelompok 6 (Fajar, Hasyim Muzadi, Ashadul Muslihun, Dwi Andhika Putra) — 23/12/2026.
- **Artefak Dinilai:** `ADR-001`, `ADR-002`, diagram 4+1 views, matriks pelacakan.

## Analisis Skenario
| Skenario | Pendekatan | Sensitivitas / Trade-off | Risiko / Non-Risiko |
| :--- | :--- | :--- | :--- |
| QA-01 | Validasi sinkron + ACID + indeks komposit | Sensitif pada indeks & *lock scope*; *write latency* vs akurasi 100% | Risiko: *lock contention* saat perubahan massal. Non-risiko: *rollback* mencegah data setengah tersimpan. |
| QA-02 | Redis *read-model* + FCM | Sensitif pada *hit ratio* & *invalidation*; RAM/sinkronisasi vs latensi baca | Risiko: *stale data* bila *invalidation* gagal. Non-risiko: JWT/RBAC tetap di API Gateway. |
| QA-03 | RabbitMQ + Sync Worker + Audit Log | Sensitif pada *throughput* broker; *eventual consistency* (< 5 dtk) vs *throughput* | Risiko: antrean tertunda jika broker *down*. Non-risiko: *durability* di MySQL Master-Slave. |

## Bukti & Status per Skenario
- **QA-01:** Target ≤ 500 ms (asumsi UTS) — Status: *Perlu uji beban aktual* — Tindak lanjut: jalankan skenario *concurrent reschedule*.
- **QA-02:** Target < 1,5 dtk, ≤ 3 klik (asumsi UTS) — Status: *Perlu uji cache* — Tindak lanjut: uji *hit/miss* & *cache invalidation*.
- **QA-03:** Target < 5 dtk, keandalan 99,99% (asumsi UTS) — Status: *Perlu uji failover* — Tindak lanjut: uji *retry* dan *dead-letter queue*.
