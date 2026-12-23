# Pemetaan Komponen dan Alokasi Cloud (BAB IV.3)

| Komponen | Provided Interface | Required Interface | Node / Model Layanan |
| :--- | :--- | :--- | :--- |
| `ApiGateway` | Routing HTTPS, JWT/RBAC guard | `ScheduleService`, `RoomService` | VPS/Edge Kampus (IaaS) |
| `ScheduleService` | `createSchedule()`, `approveReschedule()` | `ValidationEngine`, `UnitOfWork`, `EventBus` | App Server Node/Go (IaaS) |
| `ValidationEngine` | `validateConflictAndCapacity()` | `ScheduleRepository`, `RoomRepository` | App Server / Modul Internal |
| `RoomService` | `updateRoomStatus()`, `getRoomAvailability()` | `RoomRepository`, `EventBus` | App Server Node/Go (IaaS) |
| `CacheSyncWorker` | `handleScheduleEvent()` | `RedisClusterClient` | Worker Node (IaaS) |
| `NotificationService` | `dispatchAlert()` | `FirebaseFCMClient` | Worker + SaaS (FCM) |
| `AuditService` | `appendAuditRecord()` | `AuditLogRepository` | Worker/DB (IaaS) |

- **Model Penerapan:** *Hybrid / Campus Private Cloud* (Data Center/VPS UMI) + layanan terkelola eksternal (Firebase FCM).
- **Keamanan & Operasi:** TLS 1.3, RBAC terpusat, *persistent queue* + *retry* + *dead-letter* pada RabbitMQ, partisi/arsip tabel *audit log*, serta SOP pembaruan master ruang fisik.
