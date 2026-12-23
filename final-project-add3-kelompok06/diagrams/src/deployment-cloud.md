@startuml deployment-cloud
title Deployment Diagram - Hybrid / Campus Private Cloud UMI

node "Kampus / VPS Load Balancer" as LB {
  artifact "Nginx / Reverse Proxy"
}
node "App Node (Docker/VM)" as APP {
  artifact "API Gateway & Schedule/Room Service"
}
node "Worker Node" as WRK {
  artifact "CacheSyncWorker & AuditService"
}
node "Broker Node" as BRK {
  artifact "RabbitMQ"
}
node "Cache Node" as CAC {
  artifact "Redis Cluster"
}
node "Database Node (Master-Slave)" as DBS {
  artifact "MySQL ACID + AuditLog"
}
cloud "Firebase FCM" as FCM

LB --> APP : HTTPS/TLS
APP --> DBS : JDBC/SQL (ACID)
APP --> BRK : AMQP
BRK --> WRK : AMQP
WRK --> CAC : RESP
WRK --> DBS : SQL
WRK --> FCM : HTTPS
@enduml
