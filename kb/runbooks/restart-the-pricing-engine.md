---
type: Runbook
title: Restart the pricing engine
description: When volume pricing returns errors after a deploy, for example the "Array
  index out of bounds" incident in order-service.
resource: null
tags:
- runbook
timestamp: '2026-11-30T20:23:47.921953'
---

# Restart the pricing engine

When volume pricing returns errors after a deploy, for example the "Array index out of bounds" incident in order-service.

## Steps

1. Check order-service logs for ArrayIndexOutOfBounds in PricingEngine.volumeRate
2. Roll back the last pricing release if it went out in the last hour
3. Restart order-service and place a test order of 150 units
4. Confirm the volume discount is at most 30% of the order total

## Connections

- [[functions/com.example.order.checkout.PricingEngine_quote|com.example.order.checkout.PricingEngine_quote]] — COVERS, outgoing
- [[documents/restart-the-pricing-engine|restart-the-pricing-engine]] — FULL_TEXT, outgoing
