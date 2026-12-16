---
type: FUNCTION
title: process
description: function process, defined in order-service/src/main/java/com/example/order/checkout/CheckoutWorkflow.java.
  Connected to run, PricedLine, step and 30 other(s).
resource: order-service/src/main/java/com/example/order/checkout/CheckoutWorkflow.java
tags:
- function
timestamp: '2026-12-16T08:23:05.654840'
---

# process

function process, defined in order-service/src/main/java/com/example/order/checkout/CheckoutWorkflow.java. Connected to run, PricedLine, step and 30 other(s).

## Log lines this code writes

- INFO `Checkout {} confirmed: subtotal {}, discounts {} + {}, tax {}, total {}` (line 92)
- WARN `Checkout {} stopped at {}: {}` (line 104)
- ERROR `Checkout {} could not be placed, failed at {}: {}` (line 113)
- WARN `Checkout {} failed at {}: {}` (line 118)

## Connections

- [[functions/com.example.order.checkout.CheckoutWorkflow_run|com.example.order.checkout.CheckoutWorkflow_run]] — calls, incoming
- [[classes/com.example.order.checkout.PricedLine|com.example.order.checkout.PricedLine]] — calls, outgoing
- [[functions/com.example.order.checkout.WorkflowTrace_step|com.example.order.checkout.WorkflowTrace_step]] — calls, outgoing
- [[functions/com.example.order.checkout.PackingSlipPrinter_print|com.example.order.checkout.PackingSlipPrinter_print]] — calls, outgoing
- [[classes/com.example.order.checkout.StockItem|com.example.order.checkout.StockItem]] — calls, outgoing
- [[functions/com.example.order.checkout.InventoryUnavailableException_getReason|com.example.order.checkout.InventoryUnavailableException_getReason]] — calls, outgoing
- [[classes/com.example.order.checkout.Line|com.example.order.checkout.Line]] — calls, outgoing
- [[functions/com.example.order.checkout.CheckoutAudit_confirmed|com.example.order.checkout.CheckoutAudit_confirmed]] — calls, outgoing
- [[functions/com.example.order.checkout.Checkout_getCustomer|com.example.order.checkout.Checkout_getCustomer]] — calls, outgoing
- [[functions/com.example.order.checkout.PricingEngine_quote|com.example.order.checkout.PricingEngine_quote]] — calls, outgoing
- [[functions/com.example.order.checkout.InvoiceCheck_invoiceTotal|com.example.order.checkout.InvoiceCheck_invoiceTotal]] — calls, outgoing
- [[functions/com.example.order.checkout.InventoryUnavailableException_forCheckout|com.example.order.checkout.InventoryUnavailableException_forCheckout]] — calls, outgoing
- [[functions/com.example.order.checkout.InventoryClient_isResilience4j|com.example.order.checkout.InventoryClient_isResilience4j]] — calls, outgoing
- [[classes/com.example.order.checkout.OutOfStockException|com.example.order.checkout.OutOfStockException]] — calls, outgoing
- [[functions/com.example.order.checkout.PricedLine_amount|com.example.order.checkout.PricedLine_amount]] — calls, outgoing
- [[functions/com.example.order.checkout.Checkout_confirm|com.example.order.checkout.Checkout_confirm]] — calls, outgoing
- [[functions/com.example.order.checkout.InventoryClient_reserve|com.example.order.checkout.InventoryClient_reserve]] — calls, outgoing
- [[classes/com.example.order.checkout.CheckoutRepository|com.example.order.checkout.CheckoutRepository]] — calls, outgoing
- [[functions/com.example.order.checkout.CheckoutAudit_invoiceMismatch|com.example.order.checkout.CheckoutAudit_invoiceMismatch]] — calls, outgoing
- [[functions/com.example.order.checkout.PricingEngine_cents|com.example.order.checkout.PricingEngine_cents]] — calls, outgoing
- [[functions/com.example.order.checkout.Checkout_getTotal|com.example.order.checkout.Checkout_getTotal]] — calls, outgoing
- [[classes/com.example.order.checkout.InventoryUnavailableException|com.example.order.checkout.InventoryUnavailableException]] — calls, outgoing
- [[functions/com.example.order.checkout.CheckoutWorkflow_hold|com.example.order.checkout.CheckoutWorkflow_hold]] — calls, outgoing
- [[classes/com.example.order.checkout.Quote|com.example.order.checkout.Quote]] — calls, outgoing
- [[classes/com.example.order.ProductOrder|com.example.order.ProductOrder]] — calls, outgoing
- [[classes/com.example.order.OrderRepository|com.example.order.OrderRepository]] — calls, outgoing
- [[functions/com.example.order.checkout.InvoiceCheck_matches|com.example.order.checkout.InvoiceCheck_matches]] — calls, outgoing
- [[functions/com.example.order.checkout.Checkout_getId|com.example.order.checkout.Checkout_getId]] — calls, outgoing
- [[functions/com.example.order.checkout.CheckoutWorkflow_fail|com.example.order.checkout.CheckoutWorkflow_fail]] — calls, outgoing
- [[functions/com.example.order.checkout.Checkout_getCouponCode|com.example.order.checkout.Checkout_getCouponCode]] — calls, outgoing
- [[classes/com.example.order.checkout.CheckoutWorkflow|com.example.order.checkout.CheckoutWorkflow]] — member_of, outgoing
- [[modules/com.example.order.checkout|com.example.order.checkout]] — defined_in, outgoing
- [[functions/com.example.order.checkout.PendingCheckouts_retry|com.example.order.checkout.PendingCheckouts_retry]] — calls, incoming
