---
type: Runbook
title: 'Runbook: Shop service incidents (inventory-service, order-service)'
description: 'This runbook is for on-call engineers handling incidents in the shop
  system: how to recognise each incident seen in inventory-service, order-service
  and their database, what it affects, what causes it'
resource: null
tags:
- runbook
timestamp: '2026-12-16T08:23:05.654840'
---

# Runbook: Shop service incidents (inventory-service, order-service)

This runbook is for on-call engineers handling incidents in the shop system: how to recognise each incident seen in inventory-service, order-service and their database, what it affects, what causes it, and how to recover. Each ends with a drill to reproduce it in a test environment.

## Steps

1. Cancel the run: `curl -s -X POST http://localhost:8081/api/reconciliation/cancel`
2. Expect a burst of `inventory-pool - Interrupted during connection acquisition` errors as the workers stop (§3.2).
3. Check that both services answer again within a second (health check, §1).
4. Do not start another reconciliation until the fix is deployed.
5. `docker compose ps inventory-service`. If it exited, read `docker compose logs --tail 200 inventory-service` (look for `OutOfMemoryError`, `Killed`, `APPLICATION FAILED TO START`).
6. Start it: `docker compose start inventory-service` (or `docker compose up -d inventory-service`).
7. If it runs but cannot be reached: `docker compose exec order-service getent hosts inventory-service` must print an address.
8. Once it is back, check for stock left reserved by checkouts that failed part-way (§4).
9. Wait for `docker compose ps postgres` to show `healthy`. The services reconnect on their own.
10. If Postgres came back **empty** (its container was recreated), restart both services so they recreate their tables and seed data: `docker compose restart inventory-service order-service`.
11. Ask the supplier's account manager to resend with the header `name;quantity;unitPrice`, or with no header (that is the default column order).
12. Confirm: `curl -s http://localhost:8081/api/items/{id}` shows `"bin":null`.
13. Get the bin from the warehouse lead. Bins cannot be set through the API, so with the inventory-service owner's approval run in `psql`: `update item set bin = 'D-01' where id = {id};`
14. Reprint: `curl -s -X POST http://localhost:8082/api/checkout/{checkout}/slip` and check `"printed":true`.
15. Confirm the item is gone: `curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8081/api/items/{id}` gives `404`.
16. Give the warehouse lead the order lines so the parcel is picked by hand: `select product_name, quantity from product_order where checkout_id = {checkout};` in `psql`.
17. If the item was deleted by mistake, add it again. It gets a new id, so the old orders still cannot be reprinted; record that in the ticket.
18. Find the caller from the access time, and send them the request format ([API_CONTRACTS.md, ORD-05](API_CONTRACTS.md#ord-05-check-out-a-basket)).
19. Tell support to ask the customer to check out without the coupon or with a valid one.
20. Ask the customer to split the order into baskets of at most 14 units.
21. With inventory-service up, return each row's units once: `curl -s -X POST "http://localhost:8081/api/stock/{item_id}/release?units={units_held}&checkout={checkout}"`. Releases are not idempotent, so never send one twice.
22. Run the query again. It must return no rows.
23. For checkouts still `PENDING`, and only with the order-service owner's approval: `update checkouts set status = 'FAILED', failure_reason = 'stock released manually' where id = {checkout} and status = 'PENDING';`

## Source

https://github.com/soniyapatidar-nucleusteq/java-microservices-app-fixed/blob/main/docs/RUNBOOK.md

## Connections

- [[documents/runbook-shop-service-incidents-inventory-service-order-servi|runbook-shop-service-incidents-inventory-service-order-servi]] — FULL_TEXT, outgoing
