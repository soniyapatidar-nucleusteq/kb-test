---
type: SERVICE
title: order-service
description: service order-service. Connected to spring-boot-starter-data-jpa, spring-boot-starter-web,
  resilience4j-spring-boot3 and 65 other(s).
resource: null
tags:
- service
timestamp: '2026-12-16T08:23:05.654840'
---

# order-service

service order-service. Connected to spring-boot-starter-data-jpa, spring-boot-starter-web, resilience4j-spring-boot3 and 65 other(s).

## Known problems

- [[incidents/database-i-o-failure-during-sql-execution-i-o-error|database-i-o-failure-during-sql-execution-i-o-error]] — Database I/O failure during SQL execution (I/O Error) (error, resolved, 3 occurrences) — caused here
- [[incidents/pool-or-limit-exhausted-ec584037|pool-or-limit-exhausted-ec584037]] — Pool or limit exhausted (error, resolved, 3 occurrences) — caused here
- [[incidents/psql-exception|psql-exception]] — Psql exception (error, resolved) — caused here

## Connections

- [[modules/maven_org.springframework.boot_spring-boot-starter-data-jpa|maven_org.springframework.boot_spring-boot-starter-data-jpa]] — imports, outgoing
- [[modules/maven_org.springframework.boot_spring-boot-starter-web|maven_org.springframework.boot_spring-boot-starter-web]] — imports, outgoing
- [[modules/maven_io.github.resilience4j_resilience4j-spring-boot3|maven_io.github.resilience4j_resilience4j-spring-boot3]] — imports, outgoing
- [[modules/maven_com.github.docker-java_docker-java-transport-zerodep|maven_com.github.docker-java_docker-java-transport-zerodep]] — imports, outgoing
- [[modules/maven_javax.xml.bind_jaxb-api|maven_javax.xml.bind_jaxb-api]] — imports, outgoing
- [[modules/maven_com.vendor_call-tracker|maven_com.vendor_call-tracker]] — imports, outgoing
- [[modules/maven_org.springframework.boot_spring-boot-starter-actuator|maven_org.springframework.boot_spring-boot-starter-actuator]] — imports, outgoing
- [[modules/maven_com.github.docker-java_docker-java|maven_com.github.docker-java_docker-java]] — imports, outgoing
- [[modules/maven_org.springframework.boot_spring-boot-starter-aop|maven_org.springframework.boot_spring-boot-starter-aop]] — imports, outgoing
- [[modules/maven_org.postgresql_postgresql|maven_org.postgresql_postgresql]] — imports, outgoing
- [[classes/com.example.order.checkout.InventoryUnavailableException|com.example.order.checkout.InventoryUnavailableException]] — depends_on, outgoing
- [[classes/com.example.order.checkout.NoSuchItemException|com.example.order.checkout.NoSuchItemException]] — depends_on, outgoing
- [[classes/com.example.order.OrderRepository|com.example.order.OrderRepository]] — depends_on, outgoing
- [[classes/com.example.order.checkout.CheckoutRequest|com.example.order.checkout.CheckoutRequest]] — depends_on, outgoing
- [[classes/com.example.order.checkout.Line|com.example.order.checkout.Line]] — depends_on, outgoing
- [[classes/com.example.order.checkout.OutOfStockException|com.example.order.checkout.OutOfStockException]] — depends_on, outgoing
- [[classes/com.example.order.checkout.PackingSlipPrinter|com.example.order.checkout.PackingSlipPrinter]] — depends_on, outgoing
- [[classes/com.example.order.checkout.WorkflowTrace|com.example.order.checkout.WorkflowTrace]] — depends_on, outgoing
- [[classes/com.example.order.checkout.StockItem|com.example.order.checkout.StockItem]] — depends_on, outgoing
- [[classes/com.example.order.checkout.SchedulingConfig|com.example.order.checkout.SchedulingConfig]] — depends_on, outgoing
- [[classes/com.example.order.checkout.Summary|com.example.order.checkout.Summary]] — depends_on, outgoing
- [[classes/com.example.order.checkout.PricedLine|com.example.order.checkout.PricedLine]] — depends_on, outgoing
- [[classes/com.example.order.checkout.Settings|com.example.order.checkout.Settings]] — depends_on, outgoing
- [[classes/com.example.order.ProductOrder|com.example.order.ProductOrder]] — depends_on, outgoing
- [[classes/com.example.order.checkout.PendingCheckouts|com.example.order.checkout.PendingCheckouts]] — depends_on, outgoing
- [[classes/com.example.order.checkout.Checkout|com.example.order.checkout.Checkout]] — depends_on, outgoing
- [[services/pgbouncer|pgbouncer]] — depends_on, outgoing
- [[classes/com.example.order.checkout.Quote|com.example.order.checkout.Quote]] — depends_on, outgoing
- [[classes/com.example.order.checkout.CheckoutRepository|com.example.order.checkout.CheckoutRepository]] — depends_on, outgoing
- [[classes/com.example.order.checkout.InvoiceCheck|com.example.order.checkout.InvoiceCheck]] — depends_on, outgoing
- [[classes/com.example.order.checkout.CheckoutAudit|com.example.order.checkout.CheckoutAudit]] — depends_on, outgoing
- [[classes/com.example.order.CallTrackerAspect|com.example.order.CallTrackerAspect]] — depends_on, outgoing
- [[classes/com.example.order.checkout.Status|com.example.order.checkout.Status]] — depends_on, outgoing
- [[classes/com.example.order.checkout.CheckoutController|com.example.order.checkout.CheckoutController]] — depends_on, outgoing
- [[nodes/database_postgresql___pgbouncer_6432_shop|database_postgresql___pgbouncer_6432_shop]] — depends_on, outgoing
- [[classes/com.example.order.UnifiedMetricsEndpoint|com.example.order.UnifiedMetricsEndpoint]] — depends_on, outgoing
- [[classes/com.example.order.checkout.InventoryClient|com.example.order.checkout.InventoryClient]] — depends_on, outgoing
- [[services/inventory-service|inventory-service]] — depends_on, outgoing
- [[classes/com.example.order.checkout.CheckoutWorkflow|com.example.order.checkout.CheckoutWorkflow]] — depends_on, outgoing
- [[classes/com.example.order.checkout.CustomerSummary|com.example.order.checkout.CustomerSummary]] — depends_on, outgoing
- [[classes/com.example.order.StuckRequestDetection|com.example.order.StuckRequestDetection]] — depends_on, outgoing
- [[classes/com.example.order.OrderApplication|com.example.order.OrderApplication]] — depends_on, outgoing
- [[classes/com.example.order.checkout.PricingEngine|com.example.order.checkout.PricingEngine]] — depends_on, outgoing
- [[classes/com.example.order.checkout.InvalidCheckoutException|com.example.order.checkout.InvalidCheckoutException]] — depends_on, outgoing
- [[containers/order-service|order-service]] — deployed_as, outgoing
- [[env_vars/order-service_INVENTORY_BASE_URL|order-service_INVENTORY_BASE_URL]] — configured_by, outgoing
- [[env_vars/order-service_INVENTORY_RESILIENCE4J|order-service_INVENTORY_RESILIENCE4J]] — configured_by, outgoing
- [[env_vars/order-service_SERVER_PORT|order-service_SERVER_PORT]] — configured_by, outgoing
- [[endpoints/order-service_DELETE__api_orders__id_|order-service_DELETE__api_orders__id_]] — exposes, outgoing
- [[endpoints/order-service_POST__api_checkout__id__slip|order-service_POST__api_checkout__id__slip]] — exposes, outgoing

_18 further connection(s) not listed._
