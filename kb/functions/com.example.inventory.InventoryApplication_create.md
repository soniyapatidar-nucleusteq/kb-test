---
type: FUNCTION
title: create
description: function create, defined in inventory-service/src/main/java/com/example/inventory/InventoryApplication.java.
  Connected to ItemRepository, getId, StockMovementRepository and 6 other(s).
resource: inventory-service/src/main/java/com/example/inventory/InventoryApplication.java
tags:
- function
timestamp: '2026-11-30T20:23:47.921953'
---

# create

function create, defined in inventory-service/src/main/java/com/example/inventory/InventoryApplication.java. Connected to ItemRepository, getId, StockMovementRepository and 6 other(s).

## Log lines this code writes

- INFO `POST /api/items succeeded: created item id={} name='{}' quantity={}` (line 79)
- ERROR `POST /api/items failed for name='{}': {}` (line 83)

## Connections

- [[classes/com.example.inventory.ItemRepository|com.example.inventory.ItemRepository]] — calls, outgoing
- [[functions/com.example.inventory.Item_getId|com.example.inventory.Item_getId]] — calls, outgoing
- [[classes/com.example.inventory.StockMovementRepository|com.example.inventory.StockMovementRepository]] — calls, outgoing
- [[functions/com.example.inventory.Item_getQuantity|com.example.inventory.Item_getQuantity]] — calls, outgoing
- [[classes/com.example.inventory.StockMovement|com.example.inventory.StockMovement]] — calls, outgoing
- [[functions/com.example.inventory.Item_getName|com.example.inventory.Item_getName]] — calls, outgoing
- [[classes/com.example.inventory.InventoryApplication|com.example.inventory.InventoryApplication]] — member_of, outgoing
- [[modules/com.example.inventory|com.example.inventory]] — defined_in, outgoing
- [[endpoints/inventory-service_POST__api_items|inventory-service_POST__api_items]] — routes_to, incoming
