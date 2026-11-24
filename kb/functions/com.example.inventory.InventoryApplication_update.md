---
type: FUNCTION
title: update
description: function update, defined in inventory-service/src/main/java/com/example/inventory/InventoryApplication.java.
  Connected to setName, getUnitPrice, InventoryNotFoundException and 8 other(s).
resource: inventory-service/src/main/java/com/example/inventory/InventoryApplication.java
tags:
- function
timestamp: '2026-11-24T05:59:36.530459'
---

# update

function update, defined in inventory-service/src/main/java/com/example/inventory/InventoryApplication.java. Connected to setName, getUnitPrice, InventoryNotFoundException and 8 other(s).

## Log lines this code writes

- INFO `PUT /api/items/{} succeeded: name='{}' quantity={}` (line 96)
- ERROR `PUT /api/items/{} failed: {}` (line 101)

## Connections

- [[functions/com.example.inventory.Item_setName|com.example.inventory.Item_setName]] — calls, outgoing
- [[functions/com.example.inventory.Item_getUnitPrice|com.example.inventory.Item_getUnitPrice]] — calls, outgoing
- [[classes/com.example.inventory.InventoryNotFoundException|com.example.inventory.InventoryNotFoundException]] — calls, outgoing
- [[functions/com.example.inventory.Item_setQuantity|com.example.inventory.Item_setQuantity]] — calls, outgoing
- [[functions/com.example.inventory.Item_setUnitPrice|com.example.inventory.Item_setUnitPrice]] — calls, outgoing
- [[functions/com.example.inventory.Item_getName|com.example.inventory.Item_getName]] — calls, outgoing
- [[classes/com.example.inventory.ItemRepository|com.example.inventory.ItemRepository]] — calls, outgoing
- [[functions/com.example.inventory.Item_getQuantity|com.example.inventory.Item_getQuantity]] — calls, outgoing
- [[classes/com.example.inventory.InventoryApplication|com.example.inventory.InventoryApplication]] — member_of, outgoing
- [[modules/com.example.inventory|com.example.inventory]] — defined_in, outgoing
- [[endpoints/inventory-service_PUT__api_items__id_|inventory-service_PUT__api_items__id_]] — routes_to, incoming
