---
type: FUNCTION
title: reprintSlip
description: function reprintSlip, defined in order-service/src/main/java/com/example/order/checkout/CheckoutWorkflow.java.
  Connected to reprintSlip, findByCheckoutIdOrderById, getCustomer and 6 other(s).
resource: order-service/src/main/java/com/example/order/checkout/CheckoutWorkflow.java
tags:
- function
timestamp: '2026-11-30T20:23:47.921953'
---

# reprintSlip

function reprintSlip, defined in order-service/src/main/java/com/example/order/checkout/CheckoutWorkflow.java. Connected to reprintSlip, findByCheckoutIdOrderById, getCustomer and 6 other(s).

## Connections

- [[functions/com.example.order.checkout.CheckoutController_reprintSlip|com.example.order.checkout.CheckoutController_reprintSlip]] — calls, incoming
- [[functions/com.example.order.OrderRepository_findByCheckoutIdOrderById|com.example.order.OrderRepository_findByCheckoutIdOrderById]] — calls, outgoing
- [[functions/com.example.order.checkout.Checkout_getCustomer|com.example.order.checkout.Checkout_getCustomer]] — calls, outgoing
- [[functions/com.example.order.checkout.PackingSlipPrinter_print|com.example.order.checkout.PackingSlipPrinter_print]] — calls, outgoing
- [[classes/com.example.order.checkout.InvalidCheckoutException|com.example.order.checkout.InvalidCheckoutException]] — calls, outgoing
- [[classes/com.example.order.checkout.CheckoutRepository|com.example.order.checkout.CheckoutRepository]] — calls, outgoing
- [[functions/com.example.order.checkout.Checkout_getStatus|com.example.order.checkout.Checkout_getStatus]] — calls, outgoing
- [[classes/com.example.order.checkout.CheckoutWorkflow|com.example.order.checkout.CheckoutWorkflow]] — member_of, outgoing
- [[modules/com.example.order.checkout|com.example.order.checkout]] — defined_in, outgoing
