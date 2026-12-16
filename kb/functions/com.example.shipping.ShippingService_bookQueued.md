---
type: FUNCTION
title: bookQueued
description: function bookQueued, defined in shipping-service/src/main/java/com/example/shipping/ShippingService.java.
  Connected to getPickList, callsPermitted, getAddress and 8 other(s).
resource: shipping-service/src/main/java/com/example/shipping/ShippingService.java
tags:
- function
timestamp: '2026-12-16T08:23:05.800099'
---

# bookQueued

function bookQueued, defined in shipping-service/src/main/java/com/example/shipping/ShippingService.java. Connected to getPickList, callsPermitted, getAddress and 8 other(s).

## Log lines this code writes

- WARN `Queued shipment {} for checkout {} could not be booked: {}` (line 68)
- INFO `Shipment {} booked for checkout {} to {} after waiting for inventory-service: {}` (line 73)

## Connections

- [[functions/com.example.shipping.Shipment_getPickList|com.example.shipping.Shipment_getPickList]] — calls, outgoing
- [[functions/com.example.shipping.InventoryClient_callsPermitted|com.example.shipping.InventoryClient_callsPermitted]] — calls, outgoing
- [[functions/com.example.shipping.Shipment_getAddress|com.example.shipping.Shipment_getAddress]] — calls, outgoing
- [[functions/com.example.shipping.ShippingService_pickList|com.example.shipping.ShippingService_pickList]] — calls, outgoing
- [[functions/com.example.shipping.Shipment_getCheckoutId|com.example.shipping.Shipment_getCheckoutId]] — calls, outgoing
- [[classes/com.example.shipping.ShipmentRepository|com.example.shipping.ShipmentRepository]] — calls, outgoing
- [[functions/com.example.shipping.Shipment_getId|com.example.shipping.Shipment_getId]] — calls, outgoing
- [[functions/com.example.shipping.Shipment_book|com.example.shipping.Shipment_book]] — calls, outgoing
- [[functions/com.example.shipping.ShipmentRepository_findTop20ByStatusOrderByIdAsc|com.example.shipping.ShipmentRepository_findTop20ByStatusOrderByIdAsc]] — calls, outgoing
- [[classes/com.example.shipping.ShippingService|com.example.shipping.ShippingService]] — member_of, outgoing
- [[modules/com.example.shipping|com.example.shipping]] — defined_in, outgoing
