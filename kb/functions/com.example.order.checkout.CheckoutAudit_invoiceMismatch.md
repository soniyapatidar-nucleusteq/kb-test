---
type: FUNCTION
title: invoiceMismatch
description: function invoiceMismatch, defined in order-service/src/main/java/com/example/order/checkout/CheckoutAudit.java.
  Connected to getTotal, money, getId and 3 other(s).
resource: order-service/src/main/java/com/example/order/checkout/CheckoutAudit.java
tags:
- function
timestamp: '2026-12-16T08:23:05.654840'
---

# invoiceMismatch

function invoiceMismatch, defined in order-service/src/main/java/com/example/order/checkout/CheckoutAudit.java. Connected to getTotal, money, getId and 3 other(s).

## Log lines this code writes

- WARN `checkout {} invoice check failed: charged {} USD, invoice says {} USD` (line 25)

## Connections

- [[functions/com.example.order.checkout.Checkout_getTotal|com.example.order.checkout.Checkout_getTotal]] — calls, outgoing
- [[functions/com.example.order.checkout.CheckoutAudit_money|com.example.order.checkout.CheckoutAudit_money]] — calls, outgoing
- [[functions/com.example.order.checkout.Checkout_getId|com.example.order.checkout.Checkout_getId]] — calls, outgoing
- [[classes/com.example.order.checkout.CheckoutAudit|com.example.order.checkout.CheckoutAudit]] — member_of, outgoing
- [[modules/com.example.order.checkout|com.example.order.checkout]] — defined_in, outgoing
- [[functions/com.example.order.checkout.CheckoutWorkflow_process|com.example.order.checkout.CheckoutWorkflow_process]] — calls, incoming
