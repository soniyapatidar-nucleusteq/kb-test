---
type: FUNCTION
title: checkAll
description: function checkAll, defined in inventory-service/src/main/java/com/example/inventory/StockReconciliation.java.
  Connected to coordinate, ledgerStock, getName and 7 other(s).
resource: inventory-service/src/main/java/com/example/inventory/StockReconciliation.java
tags:
- function
timestamp: '2026-11-24T05:59:36.530459'
---

# checkAll

function checkAll, defined in inventory-service/src/main/java/com/example/inventory/StockReconciliation.java. Connected to coordinate, ledgerStock, getName and 7 other(s).

## Known problems

- [[incidents/failure|failure]] — Failure (error, open, 1257 occurrences) — caused here
- [[incidents/pool-or-limit-exhausted|pool-or-limit-exhausted]] — Pool or limit exhausted (error, open, 1419 occurrences) — surfaced here

## Log lines this code writes

- PRINT `reconcile run {}: {} shelf {}, ledger {}, off by {}` (line 152)
- ERROR `Reconciliation run {} pass {}: ledger check failed for {} of {} items, retrying them` (line 166)
- PRINT `reconcile run {} pass {}: {} of {} items checked, {} retrying` (line 171)

## Connections

- [[functions/com.example.inventory.StockReconciliation_coordinate|com.example.inventory.StockReconciliation_coordinate]] — calls, incoming
- [[functions/com.example.inventory.StockMovementRepository_ledgerStock|com.example.inventory.StockMovementRepository_ledgerStock]] — calls, outgoing
- [[functions/com.example.inventory.Item_getName|com.example.inventory.Item_getName]] — calls, outgoing
- [[classes/com.example.inventory.ItemRepository|com.example.inventory.ItemRepository]] — calls, outgoing
- [[functions/com.example.inventory.Item_getQuantity|com.example.inventory.Item_getQuantity]] — calls, outgoing
- [[functions/com.example.inventory.Item_getId|com.example.inventory.Item_getId]] — calls, outgoing
- [[classes/com.example.inventory.StockReconciliation|com.example.inventory.StockReconciliation]] — member_of, outgoing
- [[modules/com.example.inventory|com.example.inventory]] — defined_in, outgoing
- [[incidents/failure|failure]] — CAUSED_BY, incoming
- [[incidents/pool-or-limit-exhausted|pool-or-limit-exhausted]] — FAILED_IN, incoming
