---
type: FUNCTION
title: book
description: function book, defined in shipping-service/src/main/java/com/example/shipping/ShippingService.java.
  Connected to book, Shipment, book and 15 other(s).
resource: shipping-service/src/main/java/com/example/shipping/ShippingService.java
tags:
- function
timestamp: '2026-12-16T08:23:05.800099'
---

# book

function book, defined in shipping-service/src/main/java/com/example/shipping/ShippingService.java. Connected to book, Shipment, book and 15 other(s).

## Log lines this code writes

- WARN `Shipment {} for checkout {} QUEUED (fallback): {}. It is booked when inventory-service answers again` (line 45)
- INFO `Shipment {} booked for checkout {} to {}: {}` (line 50)

## Connections

- [[functions/com.example.shipping.ShipmentController_book|com.example.shipping.ShipmentController_book]] — calls, incoming
- [[classes/com.example.shipping.Shipment|com.example.shipping.Shipment]] — calls, outgoing
- [[functions/com.example.shipping.Shipment_book|com.example.shipping.Shipment_book]] — calls, outgoing
- [[functions/com.example.shipping.ShippingService_validate|com.example.shipping.ShippingService_validate]] — calls, outgoing
- [[functions/com.example.shipping.Shipment_getCheckoutId|com.example.shipping.Shipment_getCheckoutId]] — calls, outgoing
- [[classes/com.example.shipping.ShipmentRequest|com.example.shipping.ShipmentRequest]] — calls, outgoing
- [[functions/com.example.shipping.InventoryClient_isResilience4j|com.example.shipping.InventoryClient_isResilience4j]] — calls, outgoing
- [[classes/com.example.shipping.ShipmentRepository|com.example.shipping.ShipmentRepository]] — calls, outgoing
- [[functions/com.example.shipping.ShippingService_pickList|com.example.shipping.ShippingService_pickList]] — calls, outgoing
- [[functions/com.example.shipping.Shipment_getId|com.example.shipping.Shipment_getId]] — calls, outgoing
- [[functions/com.example.shipping.ShipmentRepository_existsByCheckoutId|com.example.shipping.ShipmentRepository_existsByCheckoutId]] — calls, outgoing
- [[functions/com.example.shipping.Shipment_getAddress|com.example.shipping.Shipment_getAddress]] — calls, outgoing
- [[functions/com.example.shipping.Shipment_getPickList|com.example.shipping.Shipment_getPickList]] — calls, outgoing
- [[classes/com.example.shipping.InventoryUnavailableException|com.example.shipping.InventoryUnavailableException]] — calls, outgoing
- [[classes/com.example.shipping.InvalidShipmentException|com.example.shipping.InvalidShipmentException]] — calls, outgoing
- [[functions/com.example.shipping.ShippingService_basket|com.example.shipping.ShippingService_basket]] — calls, outgoing
- [[classes/com.example.shipping.ShippingService|com.example.shipping.ShippingService]] — member_of, outgoing
- [[modules/com.example.shipping|com.example.shipping]] — defined_in, outgoing
