# Matriks Pelacakan Driver Prioritas Tinggi

| ID Driver | Iterasi | ADR / Keputusan | Diagram Utama | Bukti / Status | Tindak Lanjut |
| :--- | :--- | :--- | :--- | :--- | :--- |
| QA-01 | Iterasi 2 | ADR-001 | Class, Component, Sequence | Desain selesai | Uji beban & *lock contention* |
| QA-02 | Iterasi 3 | ADR-002 | Context, Deployment | Desain selesai | Uji *cache hit* & *invalidation* |
| QA-03 | Iterasi 4 | ADR-001, ADR-002 | Activity, State Machine, Deployment | Sebagian | Uji *failover* RabbitMQ & retensi log |
| QA-04 | Iterasi 1 | Kebijakan Gateway/RBAC | Component, Deployment | Desain selesai | Verifikasi peran endpoint |
