---
type: SERVICE
title: pgbouncer
description: service pgbouncer. Connected to pgbouncer container, postgres, inventory-service
  and 1 other(s).
resource: null
tags:
- service
timestamp: '2026-11-24T05:59:36.530459'
---

# pgbouncer

service pgbouncer. Connected to pgbouncer container, postgres, inventory-service and 1 other(s).

## Connections

- [[containers/pgbouncer|pgbouncer]] — deployed_as, outgoing
- [[services/postgres|postgres]] — depends_on, outgoing
- [[services/inventory-service|inventory-service]] — depends_on, incoming
- [[services/order-service|order-service]] — depends_on, incoming
