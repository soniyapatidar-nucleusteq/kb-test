---
type: CLASS
title: PricedLine
description: class PricedLine, defined in order-service/src/main/java/com/example/order/checkout/PricingEngine.java.
  Connected to order-service, process, release and 5 other(s).
resource: order-service/src/main/java/com/example/order/checkout/PricingEngine.java
tags:
- class
timestamp: '2026-12-16T08:23:05.800099'
---

# PricedLine

class PricedLine, defined in order-service/src/main/java/com/example/order/checkout/PricingEngine.java. Connected to order-service, process, release and 5 other(s).

## Connections

- [[services/order-service|order-service]] — depends_on, incoming
- [[functions/com.example.order.checkout.CheckoutWorkflow_process|com.example.order.checkout.CheckoutWorkflow_process]] — calls, incoming
- [[functions/com.example.order.checkout.CheckoutWorkflow_release|com.example.order.checkout.CheckoutWorkflow_release]] — calls, incoming
- [[functions/com.example.order.checkout.CheckoutWorkflow_hold|com.example.order.checkout.CheckoutWorkflow_hold]] — calls, incoming
- [[functions/com.example.order.checkout.InvoiceCheck_invoiceTotal|com.example.order.checkout.InvoiceCheck_invoiceTotal]] — calls, incoming
- [[functions/com.example.order.checkout.PricingEngine_quote|com.example.order.checkout.PricingEngine_quote]] — calls, incoming
- [[modules/com.example.order.checkout|com.example.order.checkout]] — defined_in, outgoing
- [[functions/com.example.order.checkout.PricedLine_amount|com.example.order.checkout.PricedLine_amount]] — member_of, incoming
