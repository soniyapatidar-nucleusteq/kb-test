---
type: SERVICE
title: pgbouncer
description: service pgbouncer. Connected to pgbouncer container, postgres, inventory-service
  and 3 other(s).
resource: null
tags:
- service
timestamp: '2026-12-16T08:23:05.800099'
---

# pgbouncer

service pgbouncer. Connected to pgbouncer container, postgres, inventory-service and 3 other(s).

## Connections

- [[containers/pgbouncer|pgbouncer]] — deployed_as, outgoing
- [[services/postgres|postgres]] — depends_on, outgoing
- [[services/inventory-service|inventory-service]] — depends_on, incoming
- [[services/order-service|order-service]] — depends_on, incoming
- [[services/payment-service|payment-service]] — depends_on, incoming
- [[services/shipping-service|shipping-service]] — depends_on, incoming
