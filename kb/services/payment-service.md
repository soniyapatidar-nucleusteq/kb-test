---
type: SERVICE
title: payment-service
description: service payment-service. Connected to order-service, POST /api/payments,
  GET /api/payments and 25 other(s).
resource: null
tags:
- service
timestamp: '2026-12-16T08:23:05.654840'
---

# payment-service

service payment-service. Connected to order-service, POST /api/payments, GET /api/payments and 25 other(s).

## Connections

- [[services/order-service|order-service]] — calls_service, outgoing
- [[endpoints/payment-service_POST__api_payments|payment-service_POST__api_payments]] — exposes, outgoing
- [[endpoints/payment-service_GET__api_payments|payment-service_GET__api_payments]] — exposes, outgoing
- [[endpoints/payment-service_GET__api_payments__id_|payment-service_GET__api_payments__id_]] — exposes, outgoing
- [[modules/maven_org.springframework.boot_spring-boot-starter-data-jpa|maven_org.springframework.boot_spring-boot-starter-data-jpa]] — imports, outgoing
- [[modules/maven_org.springframework.boot_spring-boot-starter-web|maven_org.springframework.boot_spring-boot-starter-web]] — imports, outgoing
- [[modules/maven_org.springframework.boot_spring-boot-starter-actuator|maven_org.springframework.boot_spring-boot-starter-actuator]] — imports, outgoing
- [[modules/maven_org.postgresql_postgresql|maven_org.postgresql_postgresql]] — imports, outgoing
- [[env_vars/payment-service_ORDER_BASE_URL|payment-service_ORDER_BASE_URL]] — configured_by, outgoing
- [[env_vars/payment-service_SERVER_PORT|payment-service_SERVER_PORT]] — configured_by, outgoing
- [[containers/payment-service|payment-service]] — deployed_as, outgoing
- [[classes/com.example.payment.PaymentController|com.example.payment.PaymentController]] — depends_on, outgoing
- [[nodes/database_postgresql___pgbouncer_6432_shop|database_postgresql___pgbouncer_6432_shop]] — depends_on, outgoing
- [[classes/com.example.payment.PaymentApplication|com.example.payment.PaymentApplication]] — depends_on, outgoing
- [[classes/com.example.payment.PaymentService|com.example.payment.PaymentService]] — depends_on, outgoing
- [[classes/com.example.payment.Checkout|com.example.payment.Checkout]] — depends_on, outgoing
- [[classes/com.example.payment.Payment|com.example.payment.Payment]] — depends_on, outgoing
- [[classes/com.example.payment.OrderNotPlacedException|com.example.payment.OrderNotPlacedException]] — depends_on, outgoing
- [[classes/com.example.payment.InvalidPaymentException|com.example.payment.InvalidPaymentException]] — depends_on, outgoing
- [[classes/com.example.payment.PaymentRepository|com.example.payment.PaymentRepository]] — depends_on, outgoing
- [[classes/com.example.payment.PaymentRequest|com.example.payment.PaymentRequest]] — depends_on, outgoing
- [[services/pgbouncer|pgbouncer]] — depends_on, outgoing
- [[classes/com.example.payment.CheckoutNotReadyException|com.example.payment.CheckoutNotReadyException]] — depends_on, outgoing
- [[classes/com.example.payment.OrderUnavailableException|com.example.payment.OrderUnavailableException]] — depends_on, outgoing
- [[services/order-service|order-service]] — depends_on, outgoing
- [[classes/com.example.payment.OrderClient|com.example.payment.OrderClient]] — depends_on, outgoing
- [[services/loadgenerator|loadgenerator]] — calls_service, incoming
- [[services/loadgenerator|loadgenerator]] — depends_on, incoming
