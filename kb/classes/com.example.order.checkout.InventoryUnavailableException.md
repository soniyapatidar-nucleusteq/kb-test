---
type: CLASS
title: InventoryUnavailableException
description: class InventoryUnavailableException, defined in order-service/src/main/java/com/example/order/checkout/InventoryUnavailableException.java.
  Connected to order-service, process, hold and 5 other(s).
resource: order-service/src/main/java/com/example/order/checkout/InventoryUnavailableException.java
tags:
- class
timestamp: '2026-12-16T08:23:05.654840'
---

# InventoryUnavailableException

class InventoryUnavailableException, defined in order-service/src/main/java/com/example/order/checkout/InventoryUnavailableException.java. Connected to order-service, process, hold and 5 other(s).

## Connections

- [[services/order-service|order-service]] — depends_on, incoming
- [[functions/com.example.order.checkout.CheckoutWorkflow_process|com.example.order.checkout.CheckoutWorkflow_process]] — calls, incoming
- [[functions/com.example.order.checkout.CheckoutWorkflow_hold|com.example.order.checkout.CheckoutWorkflow_hold]] — calls, incoming
- [[functions/com.example.order.checkout.InventoryClient_call|com.example.order.checkout.InventoryClient_call]] — calls, incoming
- [[modules/com.example.order.checkout|com.example.order.checkout]] — defined_in, outgoing
- [[functions/com.example.order.checkout.InventoryUnavailableException_getReason|com.example.order.checkout.InventoryUnavailableException_getReason]] — member_of, incoming
- [[functions/com.example.order.checkout.InventoryUnavailableException_getCheckoutId|com.example.order.checkout.InventoryUnavailableException_getCheckoutId]] — member_of, incoming
- [[functions/com.example.order.checkout.InventoryUnavailableException_forCheckout|com.example.order.checkout.InventoryUnavailableException_forCheckout]] — member_of, incoming
