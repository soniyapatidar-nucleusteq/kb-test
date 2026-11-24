---
type: FUNCTION
title: start
description: function start, defined in inventory-service/src/main/java/com/example/inventory/StockReconciliation.java.
  Connected to start, coordinate, running and 5 other(s).
resource: inventory-service/src/main/java/com/example/inventory/StockReconciliation.java
tags:
- function
timestamp: '2026-11-24T05:59:36.530459'
---

# start

function start, defined in inventory-service/src/main/java/com/example/inventory/StockReconciliation.java. Connected to start, coordinate, running and 5 other(s).

## Log lines this code writes

- INFO `Stock reconciliation run {} started with {} workers` (line 89)

## Connections

- [[functions/com.example.inventory.ReconciliationController_start|com.example.inventory.ReconciliationController_start]] — calls, incoming
- [[functions/com.example.inventory.StockReconciliation_coordinate|com.example.inventory.StockReconciliation_coordinate]] — calls, outgoing
- [[functions/com.example.inventory.Run_running|com.example.inventory.Run_running]] — calls, outgoing
- [[functions/com.example.inventory.StockReconciliation_status|com.example.inventory.StockReconciliation_status]] — calls, outgoing
- [[classes/com.example.inventory.AlreadyRunningException|com.example.inventory.AlreadyRunningException]] — calls, outgoing
- [[classes/com.example.inventory.Run|com.example.inventory.Run]] — calls, outgoing
- [[classes/com.example.inventory.StockReconciliation|com.example.inventory.StockReconciliation]] — member_of, outgoing
- [[modules/com.example.inventory|com.example.inventory]] — defined_in, outgoing
