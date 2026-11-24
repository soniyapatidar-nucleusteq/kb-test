---
type: FUNCTION
title: call
description: function call, defined in order-service/src/main/java/com/example/order/checkout/InventoryClient.java.
  Connected to reserve, getItem, release and 4 other(s).
resource: order-service/src/main/java/com/example/order/checkout/InventoryClient.java
tags:
- function
timestamp: '2026-11-24T05:59:36.530459'
---

# call

function call, defined in order-service/src/main/java/com/example/order/checkout/InventoryClient.java. Connected to reserve, getItem, release and 4 other(s).

## Log lines this code writes

- WARN `Inventory {} of item {} did not go through (attempt {}/{}): {}` (line 79)

## Connections

- [[functions/com.example.order.checkout.InventoryClient_reserve|com.example.order.checkout.InventoryClient_reserve]] — calls, incoming
- [[functions/com.example.order.checkout.InventoryClient_getItem|com.example.order.checkout.InventoryClient_getItem]] — calls, incoming
- [[functions/com.example.order.checkout.InventoryClient_release|com.example.order.checkout.InventoryClient_release]] — calls, incoming
- [[classes/com.example.order.checkout.InventoryUnavailableException|com.example.order.checkout.InventoryUnavailableException]] — calls, outgoing
- [[functions/com.example.order.checkout.InventoryClient_pause|com.example.order.checkout.InventoryClient_pause]] — calls, outgoing
- [[classes/com.example.order.checkout.InventoryClient|com.example.order.checkout.InventoryClient]] — member_of, outgoing
- [[modules/com.example.order.checkout|com.example.order.checkout]] — defined_in, outgoing
