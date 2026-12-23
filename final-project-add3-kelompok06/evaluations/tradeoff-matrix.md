# Matriks Evaluasi Trade-off Berbobot (Rujukan UTS Kelompok 6)

| Solusi / Taktik | Terkait | Manfaat Utama | Dampak Trade-off / Risiko | Bobot | Skor (Asumsi UTS) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Synchronous Validation & Atomic Transaction | QA-01 | Menolak 100% bentrok & *overcapacity* sebelum *commit* | *Latency overhead* & *row/table lock contention* | 45% | 4.8 |
| Read-Model Caching (Redis) & Push Notification | QA-02 | Akses dasbor cepat & notifikasi perubahan | *Cache invalidation* presisi & biaya FCM/broker | 30% | 4.6 |
| Event-Driven Sync & Async Audit Logging | QA-03 | Konsistensi lintas modul & jejak audit utuh | *Eventual consistency* & pertumbuhan *storage* | 25% | 4.5 |

- **Total Weighted Score (asumsi UTS):** 4,665 / 5,00 (bukan hasil pengukuran produksi).
