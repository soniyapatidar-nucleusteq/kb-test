---
type: Document
title: ZZ Restart the pricing engine
description: When volume pricing returns errors after a deploy. 1. Check order-service
  logs for ArrayIndexOutOfBounds 2. Roll back the last pricing release 3. Restart
  order-service
resource: null
tags:
- document
- runbook
- md
timestamp: '2026-11-24T05:59:36.530459'
---

# ZZ Restart the pricing engine

When volume pricing returns errors after a deploy.

1. Check order-service logs for ArrayIndexOutOfBounds
2. Roll back the last pricing release
3. Restart order-service

## Connections

- [[runbooks/zz-restart-the-pricing-engine|zz-restart-the-pricing-engine]] — FULL_TEXT, incoming
