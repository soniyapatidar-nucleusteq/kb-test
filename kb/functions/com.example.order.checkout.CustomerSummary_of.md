---
type: FUNCTION
title: of
description: function of, defined in order-service/src/main/java/com/example/order/checkout/CustomerSummary.java.
  Connected to summary, getUnits, findByCustomerIgnoreCase and 6 other(s).
resource: order-service/src/main/java/com/example/order/checkout/CustomerSummary.java
tags:
- function
timestamp: '2026-11-30T20:23:47.921953'
---

# of

function of, defined in order-service/src/main/java/com/example/order/checkout/CustomerSummary.java. Connected to summary, getUnits, findByCustomerIgnoreCase and 6 other(s).

## Log lines this code writes

- INFO `Summary for {}: {} checkouts, {} confirmed, {} spent` (line 42)

## Connections

- [[functions/com.example.order.checkout.CheckoutController_summary|com.example.order.checkout.CheckoutController_summary]] — calls, incoming
- [[functions/com.example.order.checkout.Checkout_getUnits|com.example.order.checkout.Checkout_getUnits]] — calls, outgoing
- [[functions/com.example.order.checkout.CheckoutRepository_findByCustomerIgnoreCase|com.example.order.checkout.CheckoutRepository_findByCustomerIgnoreCase]] — calls, outgoing
- [[classes/com.example.order.checkout.Summary|com.example.order.checkout.Summary]] — calls, outgoing
- [[functions/com.example.order.checkout.PricingEngine_cents|com.example.order.checkout.PricingEngine_cents]] — calls, outgoing
- [[functions/com.example.order.checkout.Checkout_getTotal|com.example.order.checkout.Checkout_getTotal]] — calls, outgoing
- [[functions/com.example.order.checkout.Checkout_getStatus|com.example.order.checkout.Checkout_getStatus]] — calls, outgoing
- [[classes/com.example.order.checkout.CustomerSummary|com.example.order.checkout.CustomerSummary]] — member_of, outgoing
- [[modules/com.example.order.checkout|com.example.order.checkout]] — defined_in, outgoing
