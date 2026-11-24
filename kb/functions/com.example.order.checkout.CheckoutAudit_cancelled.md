---
type: FUNCTION
title: cancelled
description: function cancelled, defined in order-service/src/main/java/com/example/order/checkout/CheckoutAudit.java.
  Connected to getCustomer, getId, CheckoutAudit and 2 other(s).
resource: order-service/src/main/java/com/example/order/checkout/CheckoutAudit.java
tags:
- function
timestamp: '2026-11-24T05:59:36.530459'
---

# cancelled

function cancelled, defined in order-service/src/main/java/com/example/order/checkout/CheckoutAudit.java. Connected to getCustomer, getId, CheckoutAudit and 2 other(s).

## Log lines this code writes

- WARN `checkout {} cancelled for customer {}: {}` (line 21)

## Connections

- [[functions/com.example.order.checkout.Checkout_getCustomer|com.example.order.checkout.Checkout_getCustomer]] — calls, outgoing
- [[functions/com.example.order.checkout.Checkout_getId|com.example.order.checkout.Checkout_getId]] — calls, outgoing
- [[classes/com.example.order.checkout.CheckoutAudit|com.example.order.checkout.CheckoutAudit]] — member_of, outgoing
- [[modules/com.example.order.checkout|com.example.order.checkout]] — defined_in, outgoing
- [[functions/com.example.order.checkout.CheckoutWorkflow_fail|com.example.order.checkout.CheckoutWorkflow_fail]] — calls, incoming
