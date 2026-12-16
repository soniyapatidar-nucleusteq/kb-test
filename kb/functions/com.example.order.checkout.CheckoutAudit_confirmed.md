---
type: FUNCTION
title: confirmed
description: function confirmed, defined in order-service/src/main/java/com/example/order/checkout/CheckoutAudit.java.
  Connected to money, getUnits, getTotal and 5 other(s).
resource: order-service/src/main/java/com/example/order/checkout/CheckoutAudit.java
tags:
- function
timestamp: '2026-12-16T08:23:05.654840'
---

# confirmed

function confirmed, defined in order-service/src/main/java/com/example/order/checkout/CheckoutAudit.java. Connected to money, getUnits, getTotal and 5 other(s).

## Log lines this code writes

- INFO `checkout {} confirmed for customer {}: {} units, charged {} USD` (line 16)

## Connections

- [[functions/com.example.order.checkout.CheckoutAudit_money|com.example.order.checkout.CheckoutAudit_money]] — calls, outgoing
- [[functions/com.example.order.checkout.Checkout_getUnits|com.example.order.checkout.Checkout_getUnits]] — calls, outgoing
- [[functions/com.example.order.checkout.Checkout_getTotal|com.example.order.checkout.Checkout_getTotal]] — calls, outgoing
- [[functions/com.example.order.checkout.Checkout_getCustomer|com.example.order.checkout.Checkout_getCustomer]] — calls, outgoing
- [[functions/com.example.order.checkout.Checkout_getId|com.example.order.checkout.Checkout_getId]] — calls, outgoing
- [[classes/com.example.order.checkout.CheckoutAudit|com.example.order.checkout.CheckoutAudit]] — member_of, outgoing
- [[modules/com.example.order.checkout|com.example.order.checkout]] — defined_in, outgoing
- [[functions/com.example.order.checkout.CheckoutWorkflow_process|com.example.order.checkout.CheckoutWorkflow_process]] — calls, incoming
