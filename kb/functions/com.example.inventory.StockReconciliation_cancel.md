---
type: FUNCTION
title: cancel
description: function cancel, defined in inventory-service/src/main/java/com/example/inventory/StockReconciliation.java.
  Connected to cancel, status, NotRunningException and 3 other(s).
resource: inventory-service/src/main/java/com/example/inventory/StockReconciliation.java
tags:
- function
timestamp: '2026-12-16T08:23:05.654840'
---

# cancel

function cancel, defined in inventory-service/src/main/java/com/example/inventory/StockReconciliation.java. Connected to cancel, status, NotRunningException and 3 other(s).

## Log lines this code writes

- INFO `Stock reconciliation run {} cancelled in pass {}` (line 101)

## Connections

- [[functions/com.example.inventory.ReconciliationController_cancel|com.example.inventory.ReconciliationController_cancel]] — calls, incoming
- [[functions/com.example.inventory.StockReconciliation_status|com.example.inventory.StockReconciliation_status]] — calls, outgoing
- [[classes/com.example.inventory.NotRunningException|com.example.inventory.NotRunningException]] — calls, outgoing
- [[functions/com.example.inventory.Run_running|com.example.inventory.Run_running]] — calls, outgoing
- [[classes/com.example.inventory.StockReconciliation|com.example.inventory.StockReconciliation]] — member_of, outgoing
- [[modules/com.example.inventory|com.example.inventory]] — defined_in, outgoing
