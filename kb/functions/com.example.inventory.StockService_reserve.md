---
type: FUNCTION
title: reserve
description: function reserve, defined in inventory-service/src/main/java/com/example/inventory/StockService.java.
  Connected to reserve, StockMovementRepository, InventoryNotFoundException and 9
  other(s).
resource: inventory-service/src/main/java/com/example/inventory/StockService.java
tags:
- function
timestamp: '2026-12-16T08:23:05.654840'
---

# reserve

function reserve, defined in inventory-service/src/main/java/com/example/inventory/StockService.java. Connected to reserve, StockMovementRepository, InventoryNotFoundException and 9 other(s).

## Log lines this code writes

- WARN `Checkout {} asked for {} x '{}' but only {} are in stock` (line 35)
- INFO `Reserved {} x '{}' for checkout {}, {} left` (line 42)

## Connections

- [[functions/com.example.inventory.StockController_reserve|com.example.inventory.StockController_reserve]] — calls, incoming
- [[classes/com.example.inventory.StockMovementRepository|com.example.inventory.StockMovementRepository]] — calls, outgoing
- [[classes/com.example.inventory.InventoryNotFoundException|com.example.inventory.InventoryNotFoundException]] — calls, outgoing
- [[functions/com.example.inventory.Item_getQuantity|com.example.inventory.Item_getQuantity]] — calls, outgoing
- [[classes/com.example.inventory.ItemRepository|com.example.inventory.ItemRepository]] — calls, outgoing
- [[classes/com.example.inventory.StockMovement|com.example.inventory.StockMovement]] — calls, outgoing
- [[functions/com.example.inventory.StockService_lowStock|com.example.inventory.StockService_lowStock]] — calls, outgoing
- [[functions/com.example.inventory.Item_getName|com.example.inventory.Item_getName]] — calls, outgoing
- [[classes/com.example.inventory.InsufficientStockException|com.example.inventory.InsufficientStockException]] — calls, outgoing
- [[functions/com.example.inventory.Item_setQuantity|com.example.inventory.Item_setQuantity]] — calls, outgoing
- [[classes/com.example.inventory.StockService|com.example.inventory.StockService]] — member_of, outgoing
- [[modules/com.example.inventory|com.example.inventory]] — defined_in, outgoing
