---
type: DATABASE
title: shop
description: database shop. Connected to inventory-service, order-service.
resource: null
tags:
- database
timestamp: '2026-11-24T05:59:36.530459'
---

# shop

database shop. Connected to inventory-service, order-service.

## Connections

- [[services/inventory-service|inventory-service]] — depends_on, incoming
- [[services/order-service|order-service]] — depends_on, incoming
