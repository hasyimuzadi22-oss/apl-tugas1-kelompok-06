# Catatan Sketsa Tiap Iterasi (Lampiran B / Bukti Pendukung)

- **Iterasi 1:** Sketsa batas SIAKAD UMI, API Gateway, dan pemisahan modul logis (sumber: transisi U4 UTS).
- **Iterasi 2:** Sketsa jalur `POST /approve` -> `ValidationEngine` -> `BEGIN/COMMIT/ROLLBACK` (sumber: ADR-001).
- **Iterasi 3:** Sketsa *read-path* Redis vs *write-path* MySQL + *event invalidation* (sumber: ADR-002).
- **Iterasi 4:** Sketsa topik *event* RabbitMQ -> `CacheSyncWorker`, `NotificationService`, `AuditService`.
