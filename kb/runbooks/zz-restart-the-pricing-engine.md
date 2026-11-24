---
type: Runbook
title: ZZ Restart the pricing engine
description: When volume pricing returns errors after a deploy.
resource: null
tags:
- runbook
timestamp: '2026-11-24T05:59:36.530459'
---

# ZZ Restart the pricing engine

When volume pricing returns errors after a deploy.

## Steps

1. Check order-service logs for ArrayIndexOutOfBounds
2. Roll back the last pricing release
3. Restart order-service

## Connections

- [[classes/com.example.order.checkout.PricingEngine|com.example.order.checkout.PricingEngine]] — COVERS, outgoing
- [[functions/com.example.order.checkout.PricingEngine_quote|com.example.order.checkout.PricingEngine_quote]] — COVERS, outgoing
- [[documents/zz-restart-the-pricing-engine|zz-restart-the-pricing-engine]] — FULL_TEXT, outgoing
