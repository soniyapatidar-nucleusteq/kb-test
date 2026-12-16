---
type: FUNCTION
title: hold
description: function hold, defined in order-service/src/main/java/com/example/order/checkout/CheckoutWorkflow.java.
  Connected to process, release, PricedLine and 15 other(s).
resource: order-service/src/main/java/com/example/order/checkout/CheckoutWorkflow.java
tags:
- function
timestamp: '2026-12-16T08:23:05.800099'
---

# hold

function hold, defined in order-service/src/main/java/com/example/order/checkout/CheckoutWorkflow.java. Connected to process, release, PricedLine and 15 other(s).

## Log lines this code writes

- ERROR `Checkout {} could not be placed: item {} has no known price and {}` (line 187)
- WARN `Checkout {} accepted as PENDING (fallback), total {} from the last known prices: {}. Its stock is reserved when inventory-service answers again` (line 196)

## Connections

- [[functions/com.example.order.checkout.CheckoutWorkflow_process|com.example.order.checkout.CheckoutWorkflow_process]] — calls, incoming
- [[functions/com.example.order.checkout.CheckoutWorkflow_release|com.example.order.checkout.CheckoutWorkflow_release]] — calls, outgoing
- [[classes/com.example.order.checkout.PricedLine|com.example.order.checkout.PricedLine]] — calls, outgoing
- [[classes/com.example.order.checkout.StockItem|com.example.order.checkout.StockItem]] — calls, outgoing
- [[functions/com.example.order.checkout.Checkout_getCouponCode|com.example.order.checkout.Checkout_getCouponCode]] — calls, outgoing
- [[functions/com.example.order.checkout.Checkout_hold|com.example.order.checkout.Checkout_hold]] — calls, outgoing
- [[functions/com.example.order.checkout.InventoryUnavailableException_getReason|com.example.order.checkout.InventoryUnavailableException_getReason]] — calls, outgoing
- [[classes/com.example.order.checkout.CheckoutRepository|com.example.order.checkout.CheckoutRepository]] — calls, outgoing
- [[functions/com.example.order.checkout.InventoryClient_lastKnown|com.example.order.checkout.InventoryClient_lastKnown]] — calls, outgoing
- [[classes/com.example.order.checkout.Line|com.example.order.checkout.Line]] — calls, outgoing
- [[functions/com.example.order.checkout.Checkout_getTotal|com.example.order.checkout.Checkout_getTotal]] — calls, outgoing
- [[functions/com.example.order.checkout.PricingEngine_quote|com.example.order.checkout.PricingEngine_quote]] — calls, outgoing
- [[functions/com.example.order.checkout.Checkout_getId|com.example.order.checkout.Checkout_getId]] — calls, outgoing
- [[functions/com.example.order.checkout.CheckoutWorkflow_fail|com.example.order.checkout.CheckoutWorkflow_fail]] — calls, outgoing
- [[classes/com.example.order.checkout.InventoryUnavailableException|com.example.order.checkout.InventoryUnavailableException]] — calls, outgoing
- [[functions/com.example.order.checkout.InventoryUnavailableException_forCheckout|com.example.order.checkout.InventoryUnavailableException_forCheckout]] — calls, outgoing
- [[classes/com.example.order.checkout.CheckoutWorkflow|com.example.order.checkout.CheckoutWorkflow]] — member_of, outgoing
- [[modules/com.example.order.checkout|com.example.order.checkout]] — defined_in, outgoing
