---
type: FUNCTION
title: order
description: function order, defined in order-service/src/main/java/com/example/order/checkout/WorkflowTrace.java.
  Connected to create, delete, caller and 2 other(s).
resource: order-service/src/main/java/com/example/order/checkout/WorkflowTrace.java
tags:
- function
timestamp: '2026-11-30T20:23:47.921953'
---

# order

function order, defined in order-service/src/main/java/com/example/order/checkout/WorkflowTrace.java. Connected to create, delete, caller and 2 other(s).

## Log lines this code writes

- INFO `{} {} order={} units={} outcome={}` (line 31)

## Connections

- [[functions/com.example.order.OrderApplication_create|com.example.order.OrderApplication_create]] — calls, incoming
- [[functions/com.example.order.OrderApplication_delete|com.example.order.OrderApplication_delete]] — calls, incoming
- [[functions/com.example.order.checkout.WorkflowTrace_caller|com.example.order.checkout.WorkflowTrace_caller]] — calls, outgoing
- [[classes/com.example.order.checkout.WorkflowTrace|com.example.order.checkout.WorkflowTrace]] — member_of, outgoing
- [[modules/com.example.order.checkout|com.example.order.checkout]] — defined_in, outgoing
