---
type: SERVICE
title: inventory-service
description: service inventory-service. Connected to postgresql, spring-boot-starter-data-jpa,
  spring-boot-starter-aop and 48 other(s).
resource: null
tags:
- service
timestamp: '2026-12-16T08:23:05.800099'
---

# inventory-service

service inventory-service. Connected to postgresql, spring-boot-starter-data-jpa, spring-boot-starter-aop and 48 other(s).

## Known problems

- [[incidents/jdbc-pool-acquisition-interrupted-connectionpool|jdbc-pool-acquisition-interrupted-connectionpool]] — JDBC pool acquisition interrupted (ConnectionPool) (error, resolved, 4 occurrences) — caused here
- [[incidents/psql-exception-ca1e0641|psql-exception-ca1e0641]] — Psql exception (error, resolved, 3 occurrences) — caused here
- [[incidents/sql-backend-i-o-error-connection-failure|sql-backend-i-o-error-connection-failure]] — SQL backend I/O error (Connection Failure) (error, resolved, 1463 occurrences) — caused here
- [[incidents/i-o-error-sending-to-backend-sql-i-o-failure|i-o-error-sending-to-backend-sql-i-o-failure]] — I/O error sending to backend (SQL I/O failure) (error, resolved, 2 occurrences) — caused here
- [[incidents/jdbc-i-o-error-sending-to-backend-connection-failure|jdbc-i-o-error-sending-to-backend-connection-failure]] — JDBC I/O error sending to backend (Connection Failure) (error, resolved) — caused here
- [[incidents/database-connection-closed-sqlexception|database-connection-closed-sqlexception]] — Database connection closed (SqlException) (error, resolved, 15 occurrences) — caused here
- [[incidents/pool-or-limit-exhausted|pool-or-limit-exhausted]] — Pool or limit exhausted (error, resolved, 1422 occurrences) — caused here

## Connections

- [[modules/maven_org.postgresql_postgresql|maven_org.postgresql_postgresql]] — imports, outgoing
- [[modules/maven_org.springframework.boot_spring-boot-starter-data-jpa|maven_org.springframework.boot_spring-boot-starter-data-jpa]] — imports, outgoing
- [[modules/maven_org.springframework.boot_spring-boot-starter-aop|maven_org.springframework.boot_spring-boot-starter-aop]] — imports, outgoing
- [[modules/maven_org.springframework.boot_spring-boot-starter-web|maven_org.springframework.boot_spring-boot-starter-web]] — imports, outgoing
- [[modules/maven_com.vendor_call-tracker|maven_com.vendor_call-tracker]] — imports, outgoing
- [[classes/com.example.inventory.CallTrackerAspect|com.example.inventory.CallTrackerAspect]] — depends_on, outgoing
- [[nodes/database_postgresql___pgbouncer_6432_shop|database_postgresql___pgbouncer_6432_shop]] — depends_on, outgoing
- [[classes/com.example.inventory.NotRunningException|com.example.inventory.NotRunningException]] — depends_on, outgoing
- [[classes/com.example.inventory.InsufficientStockException|com.example.inventory.InsufficientStockException]] — depends_on, outgoing
- [[classes/com.example.inventory.Run|com.example.inventory.Run]] — depends_on, outgoing
- [[classes/com.example.inventory.StockMovementRepository|com.example.inventory.StockMovementRepository]] — depends_on, outgoing
- [[classes/com.example.inventory.Status|com.example.inventory.Status]] — depends_on, outgoing
- [[classes/com.example.inventory.StockService|com.example.inventory.StockService]] — depends_on, outgoing
- [[classes/com.example.inventory.AlreadyRunningException|com.example.inventory.AlreadyRunningException]] — depends_on, outgoing
- [[services/pgbouncer|pgbouncer]] — depends_on, outgoing
- [[classes/com.example.inventory.FeedResult|com.example.inventory.FeedResult]] — depends_on, outgoing
- [[classes/com.example.inventory.SupplierFeedImporter|com.example.inventory.SupplierFeedImporter]] — depends_on, outgoing
- [[classes/com.example.inventory.StockMovement|com.example.inventory.StockMovement]] — depends_on, outgoing
- [[classes/com.example.inventory.InventoryNotFoundException|com.example.inventory.InventoryNotFoundException]] — depends_on, outgoing
- [[classes/com.example.inventory.ReconciliationController|com.example.inventory.ReconciliationController]] — depends_on, outgoing
- [[classes/com.example.inventory.StockController|com.example.inventory.StockController]] — depends_on, outgoing
- [[classes/com.example.inventory.InventoryApplication|com.example.inventory.InventoryApplication]] — depends_on, outgoing
- [[classes/com.example.inventory.StockReconciliation|com.example.inventory.StockReconciliation]] — depends_on, outgoing
- [[classes/com.example.inventory.SupplierFeedController|com.example.inventory.SupplierFeedController]] — depends_on, outgoing
- [[classes/com.example.inventory.Item|com.example.inventory.Item]] — depends_on, outgoing
- [[classes/com.example.inventory.ItemRepository|com.example.inventory.ItemRepository]] — depends_on, outgoing
- [[containers/inventory-service|inventory-service]] — deployed_as, outgoing
- [[env_vars/inventory-service_SERVER_PORT|inventory-service_SERVER_PORT]] — configured_by, outgoing
- [[endpoints/inventory-service_POST__api_reconciliation_cancel|inventory-service_POST__api_reconciliation_cancel]] — exposes, outgoing
- [[endpoints/inventory-service_PUT__api_items__id_|inventory-service_PUT__api_items__id_]] — exposes, outgoing
- [[endpoints/inventory-service_GET__api_reconciliation|inventory-service_GET__api_reconciliation]] — exposes, outgoing
- [[endpoints/inventory-service_POST__api_reconciliation_start|inventory-service_POST__api_reconciliation_start]] — exposes, outgoing
- [[endpoints/inventory-service_GET__api_items|inventory-service_GET__api_items]] — exposes, outgoing
- [[endpoints/inventory-service_GET__api_items__id_|inventory-service_GET__api_items__id_]] — exposes, outgoing
- [[endpoints/inventory-service_POST__api_stock__id__reserve|inventory-service_POST__api_stock__id__reserve]] — exposes, outgoing
- [[endpoints/inventory-service_POST__api_items|inventory-service_POST__api_items]] — exposes, outgoing
- [[endpoints/inventory-service_POST__api_supplier-feed|inventory-service_POST__api_supplier-feed]] — exposes, outgoing
- [[endpoints/inventory-service_DELETE__api_items__id_|inventory-service_DELETE__api_items__id_]] — exposes, outgoing
- [[endpoints/inventory-service_POST__api_stock__id__release|inventory-service_POST__api_stock__id__release]] — exposes, outgoing
- [[services/order-service|order-service]] — depends_on, incoming
- [[services/order-service|order-service]] — calls_service, incoming
- [[services/shipping-service|shipping-service]] — calls_service, incoming
- [[services/shipping-service|shipping-service]] — depends_on, incoming
- [[services/loadgenerator|loadgenerator]] — calls_service, incoming
- [[incidents/jdbc-pool-acquisition-interrupted-connectionpool|jdbc-pool-acquisition-interrupted-connectionpool]] — CAUSED_BY, incoming
- [[incidents/psql-exception-ca1e0641|psql-exception-ca1e0641]] — CAUSED_BY, incoming
- [[incidents/sql-backend-i-o-error-connection-failure|sql-backend-i-o-error-connection-failure]] — CAUSED_BY, incoming
- [[incidents/i-o-error-sending-to-backend-sql-i-o-failure|i-o-error-sending-to-backend-sql-i-o-failure]] — CAUSED_BY, incoming
- [[incidents/jdbc-i-o-error-sending-to-backend-connection-failure|jdbc-i-o-error-sending-to-backend-connection-failure]] — CAUSED_BY, incoming
- [[incidents/database-connection-closed-sqlexception|database-connection-closed-sqlexception]] — CAUSED_BY, incoming

_1 further connection(s) not listed._
