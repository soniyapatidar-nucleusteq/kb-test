---
type: FUNCTION
title: fail
description: function fail, defined in order-service/src/main/java/com/example/order/checkout/CheckoutWorkflow.java.
  Connected to run, getId, CheckoutRepository and 6 other(s).
resource: order-service/src/main/java/com/example/order/checkout/CheckoutWorkflow.java
tags:
- function
timestamp: '2026-11-24T05:59:36.530459'
---

# fail

function fail, defined in order-service/src/main/java/com/example/order/checkout/CheckoutWorkflow.java. Connected to run, getId, CheckoutRepository and 6 other(s).

## Log lines this code writes

- ERROR `Checkout {}: could not return {} x '{}' to stock, release them by hand: {}` (line 148)

## Connections

- [[functions/com.example.order.checkout.CheckoutWorkflow_run|com.example.order.checkout.CheckoutWorkflow_run]] — calls, incoming
- [[functions/com.example.order.checkout.Checkout_getId|com.example.order.checkout.Checkout_getId]] — calls, outgoing
- [[classes/com.example.order.checkout.CheckoutRepository|com.example.order.checkout.CheckoutRepository]] — calls, outgoing
- [[functions/com.example.order.checkout.Checkout_fail|com.example.order.checkout.Checkout_fail]] — calls, outgoing
- [[functions/com.example.order.checkout.CheckoutAudit_cancelled|com.example.order.checkout.CheckoutAudit_cancelled]] — calls, outgoing
- [[functions/com.example.order.checkout.InventoryClient_release|com.example.order.checkout.InventoryClient_release]] — calls, outgoing
- [[classes/com.example.order.checkout.PricedLine|com.example.order.checkout.PricedLine]] — calls, outgoing
- [[classes/com.example.order.checkout.CheckoutWorkflow|com.example.order.checkout.CheckoutWorkflow]] — member_of, outgoing
- [[modules/com.example.order.checkout|com.example.order.checkout]] — defined_in, outgoing
