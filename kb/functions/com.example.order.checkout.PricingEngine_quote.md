---
type: FUNCTION
title: quote
description: function quote, defined in order-service/src/main/java/com/example/order/checkout/PricingEngine.java.
  Connected to run, Quote, amount and 7 other(s).
resource: order-service/src/main/java/com/example/order/checkout/PricingEngine.java
tags:
- function
timestamp: '2026-11-30T20:23:47.921953'
---

# quote

function quote, defined in order-service/src/main/java/com/example/order/checkout/PricingEngine.java. Connected to run, Quote, amount and 7 other(s).

## Runbooks

- [[runbooks/restart-the-pricing-engine|restart-the-pricing-engine]] — Restart the pricing engine

## Connections

- [[functions/com.example.order.checkout.CheckoutWorkflow_run|com.example.order.checkout.CheckoutWorkflow_run]] — calls, incoming
- [[classes/com.example.order.checkout.Quote|com.example.order.checkout.Quote]] — calls, outgoing
- [[functions/com.example.order.checkout.PricedLine_amount|com.example.order.checkout.PricedLine_amount]] — calls, outgoing
- [[functions/com.example.order.checkout.PricingEngine_volumeRate|com.example.order.checkout.PricingEngine_volumeRate]] — calls, outgoing
- [[functions/com.example.order.checkout.PricingEngine_cents|com.example.order.checkout.PricingEngine_cents]] — calls, outgoing
- [[functions/com.example.order.checkout.PricingEngine_couponDiscount|com.example.order.checkout.PricingEngine_couponDiscount]] — calls, outgoing
- [[classes/com.example.order.checkout.PricedLine|com.example.order.checkout.PricedLine]] — calls, outgoing
- [[classes/com.example.order.checkout.PricingEngine|com.example.order.checkout.PricingEngine]] — member_of, outgoing
- [[modules/com.example.order.checkout|com.example.order.checkout]] — defined_in, outgoing
- [[runbooks/restart-the-pricing-engine|restart-the-pricing-engine]] — COVERS, incoming
