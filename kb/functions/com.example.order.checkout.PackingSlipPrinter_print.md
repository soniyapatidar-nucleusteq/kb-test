---
type: FUNCTION
title: print
description: function print, defined in order-service/src/main/java/com/example/order/checkout/PackingSlipPrinter.java.
  Connected to process, reprintSlip, getItem and 8 other(s).
resource: order-service/src/main/java/com/example/order/checkout/PackingSlipPrinter.java
tags:
- function
timestamp: '2026-12-16T08:23:05.654840'
---

# print

function print, defined in order-service/src/main/java/com/example/order/checkout/PackingSlipPrinter.java. Connected to process, reprintSlip, getItem and 8 other(s).

## Known problems

- [[incidents/slip-5-held-due-to-missing-bin-location-for-desk-lamp-data-i|slip-5-held-due-to-missing-bin-location-for-desk-lamp-data-i]] — Slip 5 held due to missing bin location for Desk Lamp (Data Integrity) (error, open, 3 occurrences) — caused here

## Log lines this code writes

- PRINT `slip {} for {}: {}` (line 30)
- PRINT `ERROR slip {}: no bin location for {}, slip held` (line 41)
- PRINT `slip {} pick {} x {} from bin {}` (line 44)
- PRINT `slip {} sent to dock-{}{}` (line 47)

## Connections

- [[functions/com.example.order.checkout.CheckoutWorkflow_process|com.example.order.checkout.CheckoutWorkflow_process]] — calls, incoming
- [[functions/com.example.order.checkout.CheckoutWorkflow_reprintSlip|com.example.order.checkout.CheckoutWorkflow_reprintSlip]] — calls, incoming
- [[functions/com.example.order.checkout.InventoryClient_getItem|com.example.order.checkout.InventoryClient_getItem]] — calls, outgoing
- [[functions/com.example.order.checkout.PackingSlipPrinter_lookupFailed|com.example.order.checkout.PackingSlipPrinter_lookupFailed]] — calls, outgoing
- [[classes/com.example.order.checkout.StockItem|com.example.order.checkout.StockItem]] — calls, outgoing
- [[functions/com.example.order.ProductOrder_getItemId|com.example.order.ProductOrder_getItemId]] — calls, outgoing
- [[functions/com.example.order.ProductOrder_getProductName|com.example.order.ProductOrder_getProductName]] — calls, outgoing
- [[functions/com.example.order.ProductOrder_getQuantity|com.example.order.ProductOrder_getQuantity]] — calls, outgoing
- [[classes/com.example.order.checkout.PackingSlipPrinter|com.example.order.checkout.PackingSlipPrinter]] — member_of, outgoing
- [[modules/com.example.order.checkout|com.example.order.checkout]] — defined_in, outgoing
- [[incidents/slip-5-held-due-to-missing-bin-location-for-desk-lamp-data-i|slip-5-held-due-to-missing-bin-location-for-desk-lamp-data-i]] — CAUSED_BY, incoming
