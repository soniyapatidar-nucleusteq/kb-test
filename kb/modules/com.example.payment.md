---
type: MODULE
title: com.example.payment
description: module com.example.payment. Connected to CheckoutNotReadyException, InvalidPaymentException,
  OrderClient and 31 other(s).
resource: null
tags:
- module
timestamp: '2026-12-16T08:23:05.800099'
---

# com.example.payment

module com.example.payment. Connected to CheckoutNotReadyException, InvalidPaymentException, OrderClient and 31 other(s).

## Connections

- [[classes/com.example.payment.CheckoutNotReadyException|com.example.payment.CheckoutNotReadyException]] — defined_in, incoming
- [[classes/com.example.payment.InvalidPaymentException|com.example.payment.InvalidPaymentException]] — defined_in, incoming
- [[classes/com.example.payment.OrderClient|com.example.payment.OrderClient]] — defined_in, incoming
- [[functions/com.example.payment.OrderClient_getCheckout|com.example.payment.OrderClient_getCheckout]] — defined_in, incoming
- [[functions/com.example.payment.OrderClient_timedOut|com.example.payment.OrderClient_timedOut]] — defined_in, incoming
- [[classes/com.example.payment.Checkout|com.example.payment.Checkout]] — defined_in, incoming
- [[classes/com.example.payment.OrderNotPlacedException|com.example.payment.OrderNotPlacedException]] — defined_in, incoming
- [[classes/com.example.payment.OrderUnavailableException|com.example.payment.OrderUnavailableException]] — defined_in, incoming
- [[functions/com.example.payment.OrderUnavailableException_getReason|com.example.payment.OrderUnavailableException_getReason]] — defined_in, incoming
- [[classes/com.example.payment.Payment|com.example.payment.Payment]] — defined_in, incoming
- [[functions/com.example.payment.Payment_getId|com.example.payment.Payment_getId]] — defined_in, incoming
- [[functions/com.example.payment.Payment_getCheckoutId|com.example.payment.Payment_getCheckoutId]] — defined_in, incoming
- [[functions/com.example.payment.Payment_getCustomer|com.example.payment.Payment_getCustomer]] — defined_in, incoming
- [[functions/com.example.payment.Payment_getAmount|com.example.payment.Payment_getAmount]] — defined_in, incoming
- [[functions/com.example.payment.Payment_getOrderStatus|com.example.payment.Payment_getOrderStatus]] — defined_in, incoming
- [[functions/com.example.payment.Payment_getCapturedAt|com.example.payment.Payment_getCapturedAt]] — defined_in, incoming
- [[classes/com.example.payment.PaymentApplication|com.example.payment.PaymentApplication]] — defined_in, incoming
- [[functions/com.example.payment.PaymentApplication_main|com.example.payment.PaymentApplication_main]] — defined_in, incoming
- [[classes/com.example.payment.PaymentController|com.example.payment.PaymentController]] — defined_in, incoming
- [[functions/com.example.payment.PaymentController_capture|com.example.payment.PaymentController_capture]] — defined_in, incoming
- [[functions/com.example.payment.PaymentController_recent|com.example.payment.PaymentController_recent]] — defined_in, incoming
- [[functions/com.example.payment.PaymentController_one|com.example.payment.PaymentController_one]] — defined_in, incoming
- [[functions/com.example.payment.PaymentController_invalid|com.example.payment.PaymentController_invalid]] — defined_in, incoming
- [[functions/com.example.payment.PaymentController_notReady|com.example.payment.PaymentController_notReady]] — defined_in, incoming
- [[functions/com.example.payment.PaymentController_orderNotPlaced|com.example.payment.PaymentController_orderNotPlaced]] — defined_in, incoming
- [[functions/com.example.payment.PaymentController_unavailable|com.example.payment.PaymentController_unavailable]] — defined_in, incoming
- [[functions/com.example.payment.PaymentController_error|com.example.payment.PaymentController_error]] — defined_in, incoming
- [[classes/com.example.payment.PaymentRepository|com.example.payment.PaymentRepository]] — defined_in, incoming
- [[functions/com.example.payment.PaymentRepository_findTop20ByOrderByIdDesc|com.example.payment.PaymentRepository_findTop20ByOrderByIdDesc]] — defined_in, incoming
- [[functions/com.example.payment.PaymentRepository_existsByCheckoutId|com.example.payment.PaymentRepository_existsByCheckoutId]] — defined_in, incoming
- [[classes/com.example.payment.PaymentRequest|com.example.payment.PaymentRequest]] — defined_in, incoming
- [[classes/com.example.payment.PaymentService|com.example.payment.PaymentService]] — defined_in, incoming
- [[functions/com.example.payment.PaymentService_capture|com.example.payment.PaymentService_capture]] — defined_in, incoming
- [[functions/com.example.payment.PaymentService_recent|com.example.payment.PaymentService_recent]] — defined_in, incoming
