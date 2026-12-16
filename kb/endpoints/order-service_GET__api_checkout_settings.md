---
type: ENDPOINT
title: GET /api/checkout/settings
description: endpoint GET /api/checkout/settings, defined in order-service/src/main/java/com/example/order/checkout/CheckoutController.java.
  Connected to order-service, getCheckout, settings.
resource: order-service/src/main/java/com/example/order/checkout/CheckoutController.java
tags:
- endpoint
timestamp: '2026-12-16T08:23:05.654840'
---

# GET /api/checkout/settings

endpoint GET /api/checkout/settings, defined in order-service/src/main/java/com/example/order/checkout/CheckoutController.java. Connected to order-service, getCheckout, settings.

## Connections

- [[services/order-service|order-service]] — exposes, incoming
- [[functions/com.example.payment.OrderClient_getCheckout|com.example.payment.OrderClient_getCheckout]] — calls_service, incoming
- [[functions/com.example.order.checkout.CheckoutController_settings|com.example.order.checkout.CheckoutController_settings]] — routes_to, outgoing
