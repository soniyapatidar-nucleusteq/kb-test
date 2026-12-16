---
type: ENDPOINT
title: GET /api/checkout/summary
description: endpoint GET /api/checkout/summary, defined in order-service/src/main/java/com/example/order/checkout/CheckoutController.java.
  Connected to order-service, getCheckout, summary.
resource: order-service/src/main/java/com/example/order/checkout/CheckoutController.java
tags:
- endpoint
timestamp: '2026-12-16T08:23:05.654840'
---

# GET /api/checkout/summary

endpoint GET /api/checkout/summary, defined in order-service/src/main/java/com/example/order/checkout/CheckoutController.java. Connected to order-service, getCheckout, summary.

## Connections

- [[services/order-service|order-service]] — exposes, incoming
- [[functions/com.example.payment.OrderClient_getCheckout|com.example.payment.OrderClient_getCheckout]] — calls_service, incoming
- [[functions/com.example.order.checkout.CheckoutController_summary|com.example.order.checkout.CheckoutController_summary]] — routes_to, outgoing
