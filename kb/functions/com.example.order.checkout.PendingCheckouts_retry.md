---
type: FUNCTION
title: retry
description: function retry, defined in order-service/src/main/java/com/example/order/checkout/PendingCheckouts.java.
  Connected to getId, process, callsPermitted and 6 other(s).
resource: order-service/src/main/java/com/example/order/checkout/PendingCheckouts.java
tags:
- function
timestamp: '2026-12-16T08:23:05.800099'
---

# retry

function retry, defined in order-service/src/main/java/com/example/order/checkout/PendingCheckouts.java. Connected to getId, process, callsPermitted and 6 other(s).

## Log lines this code writes

- INFO `Checkout {} confirmed after waiting for inventory-service` (line 46)

## Connections

- [[functions/com.example.order.checkout.Checkout_getId|com.example.order.checkout.Checkout_getId]] — calls, outgoing
- [[functions/com.example.order.checkout.CheckoutWorkflow_process|com.example.order.checkout.CheckoutWorkflow_process]] — calls, outgoing
- [[functions/com.example.order.checkout.InventoryClient_callsPermitted|com.example.order.checkout.InventoryClient_callsPermitted]] — calls, outgoing
- [[functions/com.example.order.checkout.CheckoutRepository_findTop20ByStatusAndPendingReasonIsNotNullOrderByIdAsc|com.example.order.checkout.CheckoutRepository_findTop20ByStatusAndPendingReasonIsNotNullOrderByIdAsc]] — calls, outgoing
- [[functions/com.example.order.checkout.CheckoutWorkflow_lines|com.example.order.checkout.CheckoutWorkflow_lines]] — calls, outgoing
- [[functions/com.example.order.checkout.Checkout_getBasket|com.example.order.checkout.Checkout_getBasket]] — calls, outgoing
- [[functions/com.example.order.checkout.Checkout_getStatus|com.example.order.checkout.Checkout_getStatus]] — calls, outgoing
- [[classes/com.example.order.checkout.PendingCheckouts|com.example.order.checkout.PendingCheckouts]] — member_of, outgoing
- [[modules/com.example.order.checkout|com.example.order.checkout]] — defined_in, outgoing
