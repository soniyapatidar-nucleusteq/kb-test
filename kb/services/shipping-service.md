---
type: SERVICE
title: shipping-service
description: service shipping-service. Connected to inventory-service, GET /api/shipments/{id},
  GET /api/shipments/settings and 32 other(s).
resource: null
tags:
- service
timestamp: '2026-12-16T08:23:05.654840'
---

# shipping-service

service shipping-service. Connected to inventory-service, GET /api/shipments/{id}, GET /api/shipments/settings and 32 other(s).

## Connections

- [[services/inventory-service|inventory-service]] — calls_service, outgoing
- [[endpoints/shipping-service_GET__api_shipments__id_|shipping-service_GET__api_shipments__id_]] — exposes, outgoing
- [[endpoints/shipping-service_GET__api_shipments_settings|shipping-service_GET__api_shipments_settings]] — exposes, outgoing
- [[endpoints/shipping-service_GET__api_shipments|shipping-service_GET__api_shipments]] — exposes, outgoing
- [[endpoints/shipping-service_PUT__api_shipments_settings|shipping-service_PUT__api_shipments_settings]] — exposes, outgoing
- [[endpoints/shipping-service_POST__api_shipments|shipping-service_POST__api_shipments]] — exposes, outgoing
- [[modules/maven_org.springframework.boot_spring-boot-starter-aop|maven_org.springframework.boot_spring-boot-starter-aop]] — imports, outgoing
- [[modules/maven_org.springframework.boot_spring-boot-starter-data-jpa|maven_org.springframework.boot_spring-boot-starter-data-jpa]] — imports, outgoing
- [[modules/maven_org.postgresql_postgresql|maven_org.postgresql_postgresql]] — imports, outgoing
- [[modules/maven_org.springframework.boot_spring-boot-starter-actuator|maven_org.springframework.boot_spring-boot-starter-actuator]] — imports, outgoing
- [[modules/maven_org.springframework.boot_spring-boot-starter-web|maven_org.springframework.boot_spring-boot-starter-web]] — imports, outgoing
- [[modules/maven_io.github.resilience4j_resilience4j-spring-boot3|maven_io.github.resilience4j_resilience4j-spring-boot3]] — imports, outgoing
- [[env_vars/shipping-service_INVENTORY_RESILIENCE4J|shipping-service_INVENTORY_RESILIENCE4J]] — configured_by, outgoing
- [[env_vars/shipping-service_SERVER_PORT|shipping-service_SERVER_PORT]] — configured_by, outgoing
- [[env_vars/shipping-service_INVENTORY_BASE_URL|shipping-service_INVENTORY_BASE_URL]] — configured_by, outgoing
- [[containers/shipping-service|shipping-service]] — deployed_as, outgoing
- [[classes/com.example.shipping.Status|com.example.shipping.Status]] — depends_on, outgoing
- [[classes/com.example.shipping.InvalidShipmentException|com.example.shipping.InvalidShipmentException]] — depends_on, outgoing
- [[classes/com.example.shipping.Shipment|com.example.shipping.Shipment]] — depends_on, outgoing
- [[classes/com.example.shipping.ShippingService|com.example.shipping.ShippingService]] — depends_on, outgoing
- [[classes/com.example.shipping.StockItem|com.example.shipping.StockItem]] — depends_on, outgoing
- [[classes/com.example.shipping.Settings|com.example.shipping.Settings]] — depends_on, outgoing
- [[nodes/database_postgresql___pgbouncer_6432_shop|database_postgresql___pgbouncer_6432_shop]] — depends_on, outgoing
- [[classes/com.example.shipping.ShipmentRepository|com.example.shipping.ShipmentRepository]] — depends_on, outgoing
- [[classes/com.example.shipping.StuckRequestDetection|com.example.shipping.StuckRequestDetection]] — depends_on, outgoing
- [[classes/com.example.shipping.Line|com.example.shipping.Line]] — depends_on, outgoing
- [[classes/com.example.shipping.ShipmentRequest|com.example.shipping.ShipmentRequest]] — depends_on, outgoing
- [[classes/com.example.shipping.ShipmentController|com.example.shipping.ShipmentController]] — depends_on, outgoing
- [[classes/com.example.shipping.ShippingApplication|com.example.shipping.ShippingApplication]] — depends_on, outgoing
- [[classes/com.example.shipping.InventoryUnavailableException|com.example.shipping.InventoryUnavailableException]] — depends_on, outgoing
- [[services/inventory-service|inventory-service]] — depends_on, outgoing
- [[services/pgbouncer|pgbouncer]] — depends_on, outgoing
- [[classes/com.example.shipping.InventoryClient|com.example.shipping.InventoryClient]] — depends_on, outgoing
- [[services/loadgenerator|loadgenerator]] — calls_service, incoming
- [[services/loadgenerator|loadgenerator]] — depends_on, incoming
