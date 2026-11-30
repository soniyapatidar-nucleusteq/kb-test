---
type: FUNCTION
title: lowStock
description: function lowStock, defined in inventory-service/src/main/java/com/example/inventory/StockService.java.
  Connected to reserve, getQuantity, getName and 2 other(s).
resource: inventory-service/src/main/java/com/example/inventory/StockService.java
tags:
- function
timestamp: '2026-11-30T20:23:47.921953'
---

# lowStock

function lowStock, defined in inventory-service/src/main/java/com/example/inventory/StockService.java. Connected to reserve, getQuantity, getName and 2 other(s).

## Log lines this code writes

- PRINT `low stock: {} has {} left (reorder at {})` (line 61)

## Connections

- [[functions/com.example.inventory.StockService_reserve|com.example.inventory.StockService_reserve]] — calls, incoming
- [[functions/com.example.inventory.Item_getQuantity|com.example.inventory.Item_getQuantity]] — calls, outgoing
- [[functions/com.example.inventory.Item_getName|com.example.inventory.Item_getName]] — calls, outgoing
- [[classes/com.example.inventory.StockService|com.example.inventory.StockService]] — member_of, outgoing
- [[modules/com.example.inventory|com.example.inventory]] — defined_in, outgoing
