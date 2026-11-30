---
type: FUNCTION
title: handleInventoryNotFound
description: function handleInventoryNotFound, defined in inventory-service/src/main/java/com/example/inventory/InventoryApplication.java.
  Connected to errorResponse, InventoryNotFoundException, InventoryApplication and
  2 other(s).
resource: inventory-service/src/main/java/com/example/inventory/InventoryApplication.java
tags:
- function
timestamp: '2026-11-30T20:23:47.921953'
---

# handleInventoryNotFound

function handleInventoryNotFound, defined in inventory-service/src/main/java/com/example/inventory/InventoryApplication.java. Connected to errorResponse, InventoryNotFoundException, InventoryApplication and 2 other(s).

## Known problems

- [[incidents/not-found|not-found]] — Not found (error, open, 2 occurrences) — caused here

## Log lines this code writes

- ERROR `Returning 404: {}` (line 119)

## Connections

- [[functions/com.example.inventory.InventoryApplication_errorResponse|com.example.inventory.InventoryApplication_errorResponse]] — calls, outgoing
- [[classes/com.example.inventory.InventoryNotFoundException|com.example.inventory.InventoryNotFoundException]] — calls, outgoing
- [[classes/com.example.inventory.InventoryApplication|com.example.inventory.InventoryApplication]] — member_of, outgoing
- [[modules/com.example.inventory|com.example.inventory]] — defined_in, outgoing
- [[incidents/not-found|not-found]] — CAUSED_BY, incoming
