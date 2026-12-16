---
type: SERVICE
title: loadgenerator
description: service loadgenerator. Connected to shipping-service, inventory-service,
  order-service and 25 other(s).
resource: null
tags:
- service
timestamp: '2026-12-16T08:23:05.654840'
---

# loadgenerator

service loadgenerator. Connected to shipping-service, inventory-service, order-service and 25 other(s).

## Connections

- [[services/shipping-service|shipping-service]] — calls_service, outgoing
- [[services/inventory-service|inventory-service]] — calls_service, outgoing
- [[services/order-service|order-service]] — calls_service, outgoing
- [[services/payment-service|payment-service]] — calls_service, outgoing
- [[endpoints/loadgenerator_POST__api_traffic_start|loadgenerator_POST__api_traffic_start]] — exposes, outgoing
- [[endpoints/loadgenerator_GET__api_traffic|loadgenerator_GET__api_traffic]] — exposes, outgoing
- [[endpoints/loadgenerator_POST__api_traffic_stop|loadgenerator_POST__api_traffic_stop]] — exposes, outgoing
- [[modules/maven_org.springframework.boot_spring-boot-starter-web|maven_org.springframework.boot_spring-boot-starter-web]] — imports, outgoing
- [[env_vars/loadgenerator_TRAFFIC_AUTOSTART|loadgenerator_TRAFFIC_AUTOSTART]] — configured_by, outgoing
- [[env_vars/loadgenerator_SERVER_PORT|loadgenerator_SERVER_PORT]] — configured_by, outgoing
- [[env_vars/loadgenerator_ORDER_BASE_URL|loadgenerator_ORDER_BASE_URL]] — configured_by, outgoing
- [[env_vars/loadgenerator_SHIPPING_BASE_URL|loadgenerator_SHIPPING_BASE_URL]] — configured_by, outgoing
- [[env_vars/loadgenerator_PAYMENT_BASE_URL|loadgenerator_PAYMENT_BASE_URL]] — configured_by, outgoing
- [[env_vars/loadgenerator_INVENTORY_BASE_URL|loadgenerator_INVENTORY_BASE_URL]] — configured_by, outgoing
- [[containers/loadgenerator|loadgenerator]] — deployed_as, outgoing
- [[classes/com.example.loadgen.Status|com.example.loadgen.Status]] — depends_on, outgoing
- [[classes/com.example.loadgen.Job|com.example.loadgen.Job]] — depends_on, outgoing
- [[classes/com.example.loadgen.TrafficStats|com.example.loadgen.TrafficStats]] — depends_on, outgoing
- [[classes/com.example.loadgen.TrafficController|com.example.loadgen.TrafficController]] — depends_on, outgoing
- [[classes/com.example.loadgen.Answer|com.example.loadgen.Answer]] — depends_on, outgoing
- [[classes/com.example.loadgen.Outcome|com.example.loadgen.Outcome]] — depends_on, outgoing
- [[classes/com.example.loadgen.Sample|com.example.loadgen.Sample]] — depends_on, outgoing
- [[classes/com.example.loadgen.CustomerTraffic|com.example.loadgen.CustomerTraffic]] — depends_on, outgoing
- [[classes/com.example.loadgen.LoadGeneratorApplication|com.example.loadgen.LoadGeneratorApplication]] — depends_on, outgoing
- [[services/payment-service|payment-service]] — depends_on, outgoing
- [[services/order-service|order-service]] — depends_on, outgoing
- [[classes/com.example.loadgen.Row|com.example.loadgen.Row]] — depends_on, outgoing
- [[services/shipping-service|shipping-service]] — depends_on, outgoing
