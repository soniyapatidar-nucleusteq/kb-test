---
type: FUNCTION
title: release
description: function release, defined in order-service/src/main/java/com/example/order/checkout/CheckoutWorkflow.java.
  Connected to fail, PricedLine, release and 4 other(s).
resource: order-service/src/main/java/com/example/order/checkout/CheckoutWorkflow.java
tags:
- function
timestamp: '2026-12-16T08:23:05.800099'
---

# release

function release, defined in order-service/src/main/java/com/example/order/checkout/CheckoutWorkflow.java. Connected to fail, PricedLine, release and 4 other(s).

## Log lines this code writes

- ERROR `Checkout {}: could not return {} x '{}' to stock, release them by hand: {}` (line 168)

## Connections

- [[functions/com.example.order.checkout.CheckoutWorkflow_fail|com.example.order.checkout.CheckoutWorkflow_fail]] — calls, incoming
- [[classes/com.example.order.checkout.PricedLine|com.example.order.checkout.PricedLine]] — calls, outgoing
- [[functions/com.example.order.checkout.InventoryClient_release|com.example.order.checkout.InventoryClient_release]] — calls, outgoing
- [[functions/com.example.order.checkout.Checkout_getId|com.example.order.checkout.Checkout_getId]] — calls, outgoing
- [[classes/com.example.order.checkout.CheckoutWorkflow|com.example.order.checkout.CheckoutWorkflow]] — member_of, outgoing
- [[modules/com.example.order.checkout|com.example.order.checkout]] — defined_in, outgoing
- [[functions/com.example.order.checkout.CheckoutWorkflow_hold|com.example.order.checkout.CheckoutWorkflow_hold]] — calls, incoming
