---
type: FUNCTION
title: capture
description: function capture, defined in payment-service/src/main/java/com/example/payment/PaymentService.java.
  Connected to capture, CheckoutNotReadyException, existsByCheckoutId and 13 other(s).
resource: payment-service/src/main/java/com/example/payment/PaymentService.java
tags:
- function
timestamp: '2026-12-16T08:23:05.800099'
---

# capture

function capture, defined in payment-service/src/main/java/com/example/payment/PaymentService.java. Connected to capture, CheckoutNotReadyException, existsByCheckoutId and 13 other(s).

## Log lines this code writes

- ERROR `Payment for checkout {} failed: {}` (line 39)
- ERROR `Payment for checkout {} failed: the order could not be placed` (line 43)
- INFO `Payment {} captured for checkout {}: {} from {} (order {})` (line 50)

## Connections

- [[functions/com.example.payment.PaymentController_capture|com.example.payment.PaymentController_capture]] — calls, incoming
- [[classes/com.example.payment.CheckoutNotReadyException|com.example.payment.CheckoutNotReadyException]] — calls, outgoing
- [[functions/com.example.payment.PaymentRepository_existsByCheckoutId|com.example.payment.PaymentRepository_existsByCheckoutId]] — calls, outgoing
- [[classes/com.example.payment.OrderNotPlacedException|com.example.payment.OrderNotPlacedException]] — calls, outgoing
- [[classes/com.example.payment.InvalidPaymentException|com.example.payment.InvalidPaymentException]] — calls, outgoing
- [[functions/com.example.payment.Payment_getId|com.example.payment.Payment_getId]] — calls, outgoing
- [[classes/com.example.payment.PaymentRepository|com.example.payment.PaymentRepository]] — calls, outgoing
- [[functions/com.example.payment.OrderClient_getCheckout|com.example.payment.OrderClient_getCheckout]] — calls, outgoing
- [[functions/com.example.payment.Payment_getCustomer|com.example.payment.Payment_getCustomer]] — calls, outgoing
- [[classes/com.example.payment.Payment|com.example.payment.Payment]] — calls, outgoing
- [[classes/com.example.payment.Checkout|com.example.payment.Checkout]] — calls, outgoing
- [[classes/com.example.payment.OrderUnavailableException|com.example.payment.OrderUnavailableException]] — calls, outgoing
- [[classes/com.example.payment.PaymentRequest|com.example.payment.PaymentRequest]] — calls, outgoing
- [[functions/com.example.payment.Payment_getAmount|com.example.payment.Payment_getAmount]] — calls, outgoing
- [[classes/com.example.payment.PaymentService|com.example.payment.PaymentService]] — member_of, outgoing
- [[modules/com.example.payment|com.example.payment]] — defined_in, outgoing
