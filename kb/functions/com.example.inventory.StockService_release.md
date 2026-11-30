---
type: FUNCTION
title: release
description: function release, defined in inventory-service/src/main/java/com/example/inventory/StockService.java.
  Connected to release, getName, StockMovement and 7 other(s).
resource: inventory-service/src/main/java/com/example/inventory/StockService.java
tags:
- function
timestamp: '2026-11-30T20:23:47.921953'
---

# release

function release, defined in inventory-service/src/main/java/com/example/inventory/StockService.java. Connected to release, getName, StockMovement and 7 other(s).

## Log lines this code writes

- INFO `Released {} x '{}' from checkout {}, {} in stock` (line 55)

## Connections

- [[functions/com.example.inventory.StockController_release|com.example.inventory.StockController_release]] — calls, incoming
- [[functions/com.example.inventory.Item_getName|com.example.inventory.Item_getName]] — calls, outgoing
- [[classes/com.example.inventory.StockMovement|com.example.inventory.StockMovement]] — calls, outgoing
- [[functions/com.example.inventory.Item_setQuantity|com.example.inventory.Item_setQuantity]] — calls, outgoing
- [[classes/com.example.inventory.StockMovementRepository|com.example.inventory.StockMovementRepository]] — calls, outgoing
- [[classes/com.example.inventory.ItemRepository|com.example.inventory.ItemRepository]] — calls, outgoing
- [[functions/com.example.inventory.Item_getQuantity|com.example.inventory.Item_getQuantity]] — calls, outgoing
- [[classes/com.example.inventory.InventoryNotFoundException|com.example.inventory.InventoryNotFoundException]] — calls, outgoing
- [[classes/com.example.inventory.StockService|com.example.inventory.StockService]] — member_of, outgoing
- [[modules/com.example.inventory|com.example.inventory]] — defined_in, outgoing
