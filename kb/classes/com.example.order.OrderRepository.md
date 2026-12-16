---
type: CLASS
title: OrderRepository
description: class OrderRepository, defined in order-service/src/main/java/com/example/order/OrderRepository.java.
  Connected to order-service, OrderApplication, seedOrders and 9 other(s).
resource: order-service/src/main/java/com/example/order/OrderRepository.java
tags:
- class
timestamp: '2026-12-16T08:23:05.654840'
---

# OrderRepository

class OrderRepository, defined in order-service/src/main/java/com/example/order/OrderRepository.java. Connected to order-service, OrderApplication, seedOrders and 9 other(s).

## Connections

- [[services/order-service|order-service]] — depends_on, incoming
- [[classes/com.example.order.OrderApplication|com.example.order.OrderApplication]] — uses, incoming
- [[functions/com.example.order.OrderApplication_seedOrders|com.example.order.OrderApplication_seedOrders]] — calls, incoming
- [[functions/com.example.order.OrderApplication_getAll|com.example.order.OrderApplication_getAll]] — calls, incoming
- [[functions/com.example.order.OrderApplication_create|com.example.order.OrderApplication_create]] — calls, incoming
- [[functions/com.example.order.OrderApplication_getOne|com.example.order.OrderApplication_getOne]] — calls, incoming
- [[functions/com.example.order.OrderApplication_delete|com.example.order.OrderApplication_delete]] — calls, incoming
- [[classes/com.example.order.ProductOrder|com.example.order.ProductOrder]] — uses, outgoing
- [[modules/com.example.order|com.example.order]] — defined_in, outgoing
- [[functions/com.example.order.OrderRepository_findByCheckoutIdOrderById|com.example.order.OrderRepository_findByCheckoutIdOrderById]] — member_of, incoming
- [[classes/com.example.order.checkout.CheckoutWorkflow|com.example.order.checkout.CheckoutWorkflow]] — uses, incoming
- [[functions/com.example.order.checkout.CheckoutWorkflow_process|com.example.order.checkout.CheckoutWorkflow_process]] — calls, incoming
