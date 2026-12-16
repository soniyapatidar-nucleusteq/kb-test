---
type: FUNCTION
title: locate
description: function locate, defined in shipping-service/src/main/java/com/example/shipping/ShippingService.java.
  Connected to pickList, getItem, isResilience4j and 3 other(s).
resource: shipping-service/src/main/java/com/example/shipping/ShippingService.java
tags:
- function
timestamp: '2026-12-16T08:23:05.654840'
---

# locate

function locate, defined in shipping-service/src/main/java/com/example/shipping/ShippingService.java. Connected to pickList, getItem, isResilience4j and 3 other(s).

## Log lines this code writes

- WARN `Shipment for checkout {}: item {} could not be located: {}` (line 96)
- ERROR `Shipment for checkout {} not booked: {}` (line 98)

## Connections

- [[functions/com.example.shipping.ShippingService_pickList|com.example.shipping.ShippingService_pickList]] — calls, incoming
- [[functions/com.example.shipping.InventoryClient_getItem|com.example.shipping.InventoryClient_getItem]] — calls, outgoing
- [[functions/com.example.shipping.InventoryClient_isResilience4j|com.example.shipping.InventoryClient_isResilience4j]] — calls, outgoing
- [[classes/com.example.shipping.InventoryUnavailableException|com.example.shipping.InventoryUnavailableException]] — calls, outgoing
- [[classes/com.example.shipping.ShippingService|com.example.shipping.ShippingService]] — member_of, outgoing
- [[modules/com.example.shipping|com.example.shipping]] — defined_in, outgoing
