---
type: FUNCTION
title: importFeed
description: function importFeed, defined in inventory-service/src/main/java/com/example/inventory/SupplierFeedImporter.java.
  Connected to upload, lowStock, setQuantity and 14 other(s).
resource: inventory-service/src/main/java/com/example/inventory/SupplierFeedImporter.java
tags:
- function
timestamp: '2026-12-16T08:23:05.800099'
---

# importFeed

function importFeed, defined in inventory-service/src/main/java/com/example/inventory/SupplierFeedImporter.java. Connected to upload, lowStock, setQuantity and 14 other(s).

## Known problems

- [[incidents/array-index-out-of-bounds-exception|array-index-out-of-bounds-exception]] — Array index out of bounds exception (error, open) — caused here

## Log lines this code writes

- INFO `Supplier feed from {} applied: {} of {} rows imported ({} new items), {} rejected` (line 107)

## Connections

- [[functions/com.example.inventory.SupplierFeedController_upload|com.example.inventory.SupplierFeedController_upload]] — calls, incoming
- [[functions/com.example.inventory.SupplierFeedImporter_lowStock|com.example.inventory.SupplierFeedImporter_lowStock]] — calls, outgoing
- [[functions/com.example.inventory.Item_setQuantity|com.example.inventory.Item_setQuantity]] — calls, outgoing
- [[classes/com.example.inventory.ItemRepository|com.example.inventory.ItemRepository]] — calls, outgoing
- [[functions/com.example.inventory.Item_getId|com.example.inventory.Item_getId]] — calls, outgoing
- [[functions/com.example.inventory.Item_getQuantity|com.example.inventory.Item_getQuantity]] — calls, outgoing
- [[classes/com.example.inventory.FeedResult|com.example.inventory.FeedResult]] — calls, outgoing
- [[classes/com.example.inventory.StockMovement|com.example.inventory.StockMovement]] — calls, outgoing
- [[functions/com.example.inventory.SupplierFeedImporter_columnOf|com.example.inventory.SupplierFeedImporter_columnOf]] — calls, outgoing
- [[functions/com.example.inventory.SupplierFeedImporter_reject|com.example.inventory.SupplierFeedImporter_reject]] — calls, outgoing
- [[functions/com.example.inventory.Item_setUnitPrice|com.example.inventory.Item_setUnitPrice]] — calls, outgoing
- [[functions/com.example.inventory.ItemRepository_findFirstByNameIgnoreCase|com.example.inventory.ItemRepository_findFirstByNameIgnoreCase]] — calls, outgoing
- [[classes/com.example.inventory.Item|com.example.inventory.Item]] — calls, outgoing
- [[classes/com.example.inventory.StockMovementRepository|com.example.inventory.StockMovementRepository]] — calls, outgoing
- [[classes/com.example.inventory.SupplierFeedImporter|com.example.inventory.SupplierFeedImporter]] — member_of, outgoing
- [[modules/com.example.inventory|com.example.inventory]] — defined_in, outgoing
- [[incidents/array-index-out-of-bounds-exception|array-index-out-of-bounds-exception]] — CAUSED_BY, incoming
