---
type: ENDPOINT
title: GET /api/checkout/{id}
description: endpoint GET /api/checkout/{id}, defined in order-service/src/main/java/com/example/order/checkout/CheckoutController.java.
  Connected to order-service, getCheckout, one.
resource: order-service/src/main/java/com/example/order/checkout/CheckoutController.java
tags:
- endpoint
timestamp: '2026-12-16T08:23:05.654840'
---

# GET /api/checkout/{id}

endpoint GET /api/checkout/{id}, defined in order-service/src/main/java/com/example/order/checkout/CheckoutController.java. Connected to order-service, getCheckout, one.

## Connections

- [[services/order-service|order-service]] — exposes, incoming
- [[functions/com.example.payment.OrderClient_getCheckout|com.example.payment.OrderClient_getCheckout]] — calls_service, incoming
- [[functions/com.example.order.checkout.CheckoutController_one|com.example.order.checkout.CheckoutController_one]] — routes_to, outgoing
