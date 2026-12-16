---
type: FUNCTION
title: run
description: function run, defined in order-service/src/main/java/com/example/order/checkout/CheckoutWorkflow.java.
  Connected to checkout, Checkout, getId and 10 other(s).
resource: order-service/src/main/java/com/example/order/checkout/CheckoutWorkflow.java
tags:
- function
timestamp: '2026-12-16T08:23:05.800099'
---

# run

function run, defined in order-service/src/main/java/com/example/order/checkout/CheckoutWorkflow.java. Connected to checkout, Checkout, getId and 10 other(s).

## Known problems

- [[incidents/pool-or-limit-exhausted-ec584037|pool-or-limit-exhausted-ec584037]] — Pool or limit exhausted (error, resolved, 3 occurrences) — surfaced here

## Log lines this code writes

- INFO `Checkout {} started for {}: {} lines, {} units` (line 56)

## Connections

- [[functions/com.example.order.checkout.CheckoutController_checkout|com.example.order.checkout.CheckoutController_checkout]] — calls, incoming
- [[classes/com.example.order.checkout.Checkout|com.example.order.checkout.Checkout]] — calls, outgoing
- [[functions/com.example.order.checkout.Checkout_getId|com.example.order.checkout.Checkout_getId]] — calls, outgoing
- [[classes/com.example.order.checkout.Line|com.example.order.checkout.Line]] — calls, outgoing
- [[functions/com.example.order.checkout.CheckoutWorkflow_process|com.example.order.checkout.CheckoutWorkflow_process]] — calls, outgoing
- [[functions/com.example.order.checkout.CheckoutWorkflow_validate|com.example.order.checkout.CheckoutWorkflow_validate]] — calls, outgoing
- [[functions/com.example.order.checkout.Checkout_getCustomer|com.example.order.checkout.Checkout_getCustomer]] — calls, outgoing
- [[classes/com.example.order.checkout.CheckoutRequest|com.example.order.checkout.CheckoutRequest]] — calls, outgoing
- [[classes/com.example.order.checkout.CheckoutRepository|com.example.order.checkout.CheckoutRepository]] — calls, outgoing
- [[functions/com.example.order.checkout.CheckoutWorkflow_basket|com.example.order.checkout.CheckoutWorkflow_basket]] — calls, outgoing
- [[classes/com.example.order.checkout.CheckoutWorkflow|com.example.order.checkout.CheckoutWorkflow]] — member_of, outgoing
- [[modules/com.example.order.checkout|com.example.order.checkout]] — defined_in, outgoing
- [[incidents/pool-or-limit-exhausted-ec584037|pool-or-limit-exhausted-ec584037]] — FAILED_IN, incoming
