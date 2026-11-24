---
type: FUNCTION
title: lowStock
description: function lowStock, defined in inventory-service/src/main/java/com/example/inventory/SupplierFeedImporter.java.
  Connected to importFeed, getQuantity, getName and 2 other(s).
resource: inventory-service/src/main/java/com/example/inventory/SupplierFeedImporter.java
tags:
- function
timestamp: '2026-11-24T05:59:36.530459'
---

# lowStock

function lowStock, defined in inventory-service/src/main/java/com/example/inventory/SupplierFeedImporter.java. Connected to importFeed, getQuantity, getName and 2 other(s).

## Log lines this code writes

- PRINT `low stock: {} has {} left (reorder at {})` (line 114)

## Connections

- [[functions/com.example.inventory.SupplierFeedImporter_importFeed|com.example.inventory.SupplierFeedImporter_importFeed]] — calls, incoming
- [[functions/com.example.inventory.Item_getQuantity|com.example.inventory.Item_getQuantity]] — calls, outgoing
- [[functions/com.example.inventory.Item_getName|com.example.inventory.Item_getName]] — calls, outgoing
- [[classes/com.example.inventory.SupplierFeedImporter|com.example.inventory.SupplierFeedImporter]] — member_of, outgoing
- [[modules/com.example.inventory|com.example.inventory]] — defined_in, outgoing
