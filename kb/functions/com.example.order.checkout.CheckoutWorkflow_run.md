---
type: FUNCTION
title: run
description: function run, defined in order-service/src/main/java/com/example/order/checkout/CheckoutWorkflow.java.
  Connected to checkout, Quote, Line and 28 other(s).
resource: order-service/src/main/java/com/example/order/checkout/CheckoutWorkflow.java
tags:
- function
timestamp: '2026-11-30T20:23:47.921953'
---

# run

function run, defined in order-service/src/main/java/com/example/order/checkout/CheckoutWorkflow.java. Connected to checkout, Quote, Line and 28 other(s).

## Known problems

- [[incidents/pool-or-limit-exhausted-ec584037|pool-or-limit-exhausted-ec584037]] — Pool or limit exhausted (error, resolved, 3 occurrences) — surfaced here

## Log lines this code writes

- INFO `Checkout {} started for {}: {} lines, {} units` (line 56)
- INFO `Checkout {} confirmed: subtotal {}, discounts {} + {}, tax {}, total {}` (line 83)
- WARN `Checkout {} stopped at {}: {}` (line 95)
- ERROR `Checkout {} failed at {}: {}` (line 100)
- WARN `Checkout {} failed at {}: {}` (line 105)

## Connections

- [[functions/com.example.order.checkout.CheckoutController_checkout|com.example.order.checkout.CheckoutController_checkout]] — calls, incoming
- [[classes/com.example.order.checkout.Quote|com.example.order.checkout.Quote]] — calls, outgoing
- [[classes/com.example.order.checkout.Line|com.example.order.checkout.Line]] — calls, outgoing
- [[classes/com.example.order.ProductOrder|com.example.order.ProductOrder]] — calls, outgoing
- [[functions/com.example.order.checkout.InventoryClient_reserve|com.example.order.checkout.InventoryClient_reserve]] — calls, outgoing
- [[classes/com.example.order.checkout.Checkout|com.example.order.checkout.Checkout]] — calls, outgoing
- [[functions/com.example.order.checkout.CheckoutAudit_confirmed|com.example.order.checkout.CheckoutAudit_confirmed]] — calls, outgoing
- [[classes/com.example.order.checkout.CheckoutRequest|com.example.order.checkout.CheckoutRequest]] — calls, outgoing
- [[functions/com.example.order.checkout.PricingEngine_cents|com.example.order.checkout.PricingEngine_cents]] — calls, outgoing
- [[functions/com.example.order.checkout.Checkout_confirm|com.example.order.checkout.Checkout_confirm]] — calls, outgoing
- [[functions/com.example.order.checkout.Checkout_getCustomer|com.example.order.checkout.Checkout_getCustomer]] — calls, outgoing
- [[functions/com.example.order.checkout.WorkflowTrace_step|com.example.order.checkout.WorkflowTrace_step]] — calls, outgoing
- [[functions/com.example.order.checkout.InvoiceCheck_invoiceTotal|com.example.order.checkout.InvoiceCheck_invoiceTotal]] — calls, outgoing
- [[classes/com.example.order.checkout.InventoryUnavailableException|com.example.order.checkout.InventoryUnavailableException]] — calls, outgoing
- [[classes/com.example.order.checkout.CheckoutRepository|com.example.order.checkout.CheckoutRepository]] — calls, outgoing
- [[functions/com.example.order.checkout.CheckoutWorkflow_fail|com.example.order.checkout.CheckoutWorkflow_fail]] — calls, outgoing
- [[classes/com.example.order.checkout.PricedLine|com.example.order.checkout.PricedLine]] — calls, outgoing
- [[functions/com.example.order.checkout.CheckoutAudit_invoiceMismatch|com.example.order.checkout.CheckoutAudit_invoiceMismatch]] — calls, outgoing
- [[classes/com.example.order.checkout.StockItem|com.example.order.checkout.StockItem]] — calls, outgoing
- [[functions/com.example.order.checkout.CheckoutWorkflow_validate|com.example.order.checkout.CheckoutWorkflow_validate]] — calls, outgoing
- [[functions/com.example.order.checkout.PackingSlipPrinter_print|com.example.order.checkout.PackingSlipPrinter_print]] — calls, outgoing
- [[classes/com.example.order.OrderRepository|com.example.order.OrderRepository]] — calls, outgoing
- [[functions/com.example.order.checkout.InvoiceCheck_matches|com.example.order.checkout.InvoiceCheck_matches]] — calls, outgoing
- [[classes/com.example.order.checkout.OutOfStockException|com.example.order.checkout.OutOfStockException]] — calls, outgoing
- [[functions/com.example.order.checkout.PricingEngine_quote|com.example.order.checkout.PricingEngine_quote]] — calls, outgoing
- [[functions/com.example.order.checkout.Checkout_getTotal|com.example.order.checkout.Checkout_getTotal]] — calls, outgoing
- [[functions/com.example.order.checkout.Checkout_getId|com.example.order.checkout.Checkout_getId]] — calls, outgoing
- [[functions/com.example.order.checkout.PricedLine_amount|com.example.order.checkout.PricedLine_amount]] — calls, outgoing
- [[classes/com.example.order.checkout.CheckoutWorkflow|com.example.order.checkout.CheckoutWorkflow]] — member_of, outgoing
- [[modules/com.example.order.checkout|com.example.order.checkout]] — defined_in, outgoing
- [[incidents/pool-or-limit-exhausted-ec584037|pool-or-limit-exhausted-ec584037]] — FAILED_IN, incoming
