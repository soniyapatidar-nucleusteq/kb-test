---
type: SERVICE
title: pgbouncer
description: service pgbouncer. Connected to postgres, pgbouncer container, inventory-service
  and 1 other(s).
resource: null
tags:
- service
timestamp: '2026-11-30T20:23:47.921953'
---

# pgbouncer

service pgbouncer. Connected to postgres, pgbouncer container, inventory-service and 1 other(s).

## Connections

- [[services/postgres|postgres]] — depends_on, outgoing
- [[containers/pgbouncer|pgbouncer]] — deployed_as, outgoing
- [[services/inventory-service|inventory-service]] — depends_on, incoming
- [[services/order-service|order-service]] — depends_on, incoming
