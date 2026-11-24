---
type: FUNCTION
title: coordinate
description: function coordinate, defined in inventory-service/src/main/java/com/example/inventory/StockReconciliation.java.
  Connected to start, checkAll, StockReconciliation and 1 other(s).
resource: inventory-service/src/main/java/com/example/inventory/StockReconciliation.java
tags:
- function
timestamp: '2026-11-24T05:59:36.530459'
---

# coordinate

function coordinate, defined in inventory-service/src/main/java/com/example/inventory/StockReconciliation.java. Connected to start, checkAll, StockReconciliation and 1 other(s).

## Log lines this code writes

- PRINT `reconcile run {} finished: {} items checked, {} off` (line 118)
- PRINT `reconcile run {} cancelled in pass {}, {} of {} items checked` (line 123)
- ERROR `Stock reconciliation run {} failed` (line 127)

## Connections

- [[functions/com.example.inventory.StockReconciliation_start|com.example.inventory.StockReconciliation_start]] — calls, incoming
- [[functions/com.example.inventory.StockReconciliation_checkAll|com.example.inventory.StockReconciliation_checkAll]] — calls, outgoing
- [[classes/com.example.inventory.StockReconciliation|com.example.inventory.StockReconciliation]] — member_of, outgoing
- [[modules/com.example.inventory|com.example.inventory]] — defined_in, outgoing
