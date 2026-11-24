---
type: CLASS
title: InvalidCheckoutException
description: class InvalidCheckoutException, defined in order-service/src/main/java/com/example/order/checkout/InvalidCheckoutException.java.
  Connected to order-service, invalid, reprintSlip and 3 other(s).
resource: order-service/src/main/java/com/example/order/checkout/InvalidCheckoutException.java
tags:
- class
timestamp: '2026-11-24T05:59:36.530459'
---

# InvalidCheckoutException

class InvalidCheckoutException, defined in order-service/src/main/java/com/example/order/checkout/InvalidCheckoutException.java. Connected to order-service, invalid, reprintSlip and 3 other(s).

## Connections

- [[services/order-service|order-service]] — depends_on, incoming
- [[functions/com.example.order.checkout.CheckoutController_invalid|com.example.order.checkout.CheckoutController_invalid]] — calls, incoming
- [[functions/com.example.order.checkout.CheckoutWorkflow_reprintSlip|com.example.order.checkout.CheckoutWorkflow_reprintSlip]] — calls, incoming
- [[functions/com.example.order.checkout.CheckoutWorkflow_validate|com.example.order.checkout.CheckoutWorkflow_validate]] — calls, incoming
- [[modules/com.example.order.checkout|com.example.order.checkout]] — defined_in, outgoing
- [[functions/com.example.order.checkout.InventoryClient_reserve|com.example.order.checkout.InventoryClient_reserve]] — calls, incoming
