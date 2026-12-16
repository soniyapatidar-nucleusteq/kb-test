---
type: DATABASE
title: shop
description: database shop. Connected to inventory-service, order-service, payment-service
  and 1 other(s).
resource: null
tags:
- database
timestamp: '2026-12-16T08:23:05.654840'
---

# shop

database shop. Connected to inventory-service, order-service, payment-service and 1 other(s).

## Connections

- [[services/inventory-service|inventory-service]] — depends_on, incoming
- [[services/order-service|order-service]] — depends_on, incoming
- [[services/payment-service|payment-service]] — depends_on, incoming
- [[services/shipping-service|shipping-service]] — depends_on, incoming
