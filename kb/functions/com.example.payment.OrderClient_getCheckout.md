---
type: FUNCTION
title: getCheckout
description: function getCheckout, defined in payment-service/src/main/java/com/example/payment/OrderClient.java.
  Connected to GET /api/checkout/{id}, GET /api/checkout/summary, GET /api/checkout/settings
  and 7 other(s).
resource: payment-service/src/main/java/com/example/payment/OrderClient.java
tags:
- function
timestamp: '2026-12-16T08:23:05.800099'
---

# getCheckout

function getCheckout, defined in payment-service/src/main/java/com/example/payment/OrderClient.java. Connected to GET /api/checkout/{id}, GET /api/checkout/summary, GET /api/checkout/settings and 7 other(s).

## Connections

- [[endpoints/order-service_GET__api_checkout__id_|order-service_GET__api_checkout__id_]] — calls_service, outgoing
- [[endpoints/order-service_GET__api_checkout_summary|order-service_GET__api_checkout_summary]] — calls_service, outgoing
- [[endpoints/order-service_GET__api_checkout_settings|order-service_GET__api_checkout_settings]] — calls_service, outgoing
- [[services/order-service|order-service]] — calls_service, outgoing
- [[classes/com.example.payment.InvalidPaymentException|com.example.payment.InvalidPaymentException]] — calls, outgoing
- [[functions/com.example.payment.OrderClient_timedOut|com.example.payment.OrderClient_timedOut]] — calls, outgoing
- [[classes/com.example.payment.OrderUnavailableException|com.example.payment.OrderUnavailableException]] — calls, outgoing
- [[classes/com.example.payment.OrderClient|com.example.payment.OrderClient]] — member_of, outgoing
- [[modules/com.example.payment|com.example.payment]] — defined_in, outgoing
- [[functions/com.example.payment.PaymentService_capture|com.example.payment.PaymentService_capture]] — calls, incoming
