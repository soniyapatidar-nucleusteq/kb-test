---
type: CLASS
title: CheckoutRequest
description: class CheckoutRequest, defined in order-service/src/main/java/com/example/order/checkout/CheckoutRequest.java.
  Connected to order-service, Line, com.example.order.checkout and 3 other(s).
resource: order-service/src/main/java/com/example/order/checkout/CheckoutRequest.java
tags:
- class
timestamp: '2026-11-24T05:59:36.530459'
---

# CheckoutRequest

class CheckoutRequest, defined in order-service/src/main/java/com/example/order/checkout/CheckoutRequest.java. Connected to order-service, Line, com.example.order.checkout and 3 other(s).

## Known problems

- [[incidents/invalid-input|invalid-input]] — Invalid input (error, open) — caused here

## Connections

- [[services/order-service|order-service]] — depends_on, incoming
- [[classes/com.example.order.checkout.Line|com.example.order.checkout.Line]] — uses, outgoing
- [[modules/com.example.order.checkout|com.example.order.checkout]] — defined_in, outgoing
- [[functions/com.example.order.checkout.CheckoutWorkflow_run|com.example.order.checkout.CheckoutWorkflow_run]] — calls, incoming
- [[functions/com.example.order.checkout.CheckoutWorkflow_validate|com.example.order.checkout.CheckoutWorkflow_validate]] — calls, incoming
- [[incidents/invalid-input|invalid-input]] — CAUSED_BY, incoming
