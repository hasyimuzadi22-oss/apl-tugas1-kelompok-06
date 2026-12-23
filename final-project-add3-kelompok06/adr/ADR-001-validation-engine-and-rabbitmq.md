# ADR-001: Validation Engine Sinkron (ACID) & Message Queueing (RabbitMQ)
- **Status:** Accepted
- **Tanggal:** 2026-12-23
- **Konteks:** Penyusunan dan *rescheduling* jadwal SIAKAD UMI rawan bentrok ruang/dosen/mahasiswa lintas semester/lab-teori serta *timeout* jika notifikasi dikirim sinkron (QA-01, QA-03).
- **Alternatif:**
  1. Validasi tanpa *lock* + *push* sinkron (cepat, rawan *race condition* & *timeout* 504).
  2. Validasi sinkron + transaksi ACID + RabbitMQ *event-driven* (dipilih).
- **Keputusan:** Menjalankan `ValidationEngine` secara sinkron dalam transaksi ACID sebelum *commit*, lalu menerbitkan *event* ke RabbitMQ untuk sinkronisasi dasbor, FCM, dan *audit log* asinkron.
- **Konsekuensi:** Mencegah bentrok lolos saat *commit*, namun menambah *write latency* dan *eventual consistency* (< 5 dtk).
- **Rujukan:** UTS Kelompok 6 (U3, U7), Bass et al. (2021).
