---
type: FUNCTION
title: call
description: function call, defined in order-service/src/main/java/com/example/order/checkout/InventoryClient.java.
  Connected to reserve, getItem, release and 7 other(s).
resource: order-service/src/main/java/com/example/order/checkout/InventoryClient.java
tags:
- function
timestamp: '2026-12-16T08:23:05.654840'
---

# call

function call, defined in order-service/src/main/java/com/example/order/checkout/InventoryClient.java. Connected to reserve, getItem, release and 7 other(s).

## Log lines this code writes

- WARN `inventory-service is not reachable to {} item {} (attempt {}/{}): {}` (line 157)

## Connections

- [[functions/com.example.order.checkout.InventoryClient_reserve|com.example.order.checkout.InventoryClient_reserve]] — calls, incoming
- [[functions/com.example.order.checkout.InventoryClient_getItem|com.example.order.checkout.InventoryClient_getItem]] — calls, incoming
- [[functions/com.example.order.checkout.InventoryClient_release|com.example.order.checkout.InventoryClient_release]] — calls, incoming
- [[functions/com.example.order.checkout.InventoryClient_timedOut|com.example.order.checkout.InventoryClient_timedOut]] — calls, outgoing
- [[functions/com.example.order.checkout.InventoryClient_rootCause|com.example.order.checkout.InventoryClient_rootCause]] — calls, outgoing
- [[classes/com.example.order.checkout.InventoryUnavailableException|com.example.order.checkout.InventoryUnavailableException]] — calls, outgoing
- [[functions/com.example.order.checkout.InventoryClient_pause|com.example.order.checkout.InventoryClient_pause]] — calls, outgoing
- [[functions/com.example.order.checkout.InventoryClient_guardedTimeoutSeconds|com.example.order.checkout.InventoryClient_guardedTimeoutSeconds]] — calls, outgoing
- [[classes/com.example.order.checkout.InventoryClient|com.example.order.checkout.InventoryClient]] — member_of, outgoing
- [[modules/com.example.order.checkout|com.example.order.checkout]] — defined_in, outgoing
