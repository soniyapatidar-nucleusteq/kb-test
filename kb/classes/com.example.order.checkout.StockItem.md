---
type: CLASS
title: StockItem
description: class StockItem, defined in order-service/src/main/java/com/example/order/checkout/InventoryClient.java.
  Connected to order-service, process, hold and 4 other(s).
resource: order-service/src/main/java/com/example/order/checkout/InventoryClient.java
tags:
- class
timestamp: '2026-12-16T08:23:05.654840'
---

# StockItem

class StockItem, defined in order-service/src/main/java/com/example/order/checkout/InventoryClient.java. Connected to order-service, process, hold and 4 other(s).

## Connections

- [[services/order-service|order-service]] — depends_on, incoming
- [[functions/com.example.order.checkout.CheckoutWorkflow_process|com.example.order.checkout.CheckoutWorkflow_process]] — calls, incoming
- [[functions/com.example.order.checkout.CheckoutWorkflow_hold|com.example.order.checkout.CheckoutWorkflow_hold]] — calls, incoming
- [[classes/com.example.order.checkout.InventoryClient|com.example.order.checkout.InventoryClient]] — uses, incoming
- [[functions/com.example.order.checkout.InventoryClient_remember|com.example.order.checkout.InventoryClient_remember]] — calls, incoming
- [[modules/com.example.order.checkout|com.example.order.checkout]] — defined_in, outgoing
- [[functions/com.example.order.checkout.PackingSlipPrinter_print|com.example.order.checkout.PackingSlipPrinter_print]] — calls, incoming
