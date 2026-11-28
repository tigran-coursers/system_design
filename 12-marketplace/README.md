# Module 12: Marketplace (Final Challenge)

## What you will learn

- How to combine everything from this course in one design.
- How to keep an order correct when a step fails after payment.

## Simple explanation

In this module, you choose all components yourself. A well-organized single application with one database can be a good start. Add a cache, a queue, or replicas only when you can explain why.

An order has many steps: check stock, save the order, take payment, update stock, and notify people. These steps use different components, so one database transaction cannot cover them all. Sometimes payment succeeds, but a later step fails. For example, the last item was sold to someone else.

You need a plan for this. Store the order status, such as `PAYMENT_OK`, so the system knows where it stopped. Then it can retry the failed step later. If retrying cannot fix it, it runs a compensating action, such as a refund, and tells the customer.

## Key terms

- **Transaction:** a group of database changes that all succeed or all fail.
- **Order status:** a field that shows how far an order has progressed.
- **Compensating action:** a step that undoes an earlier step, such as a refund.
- **Stock:** the number of items a seller has.
- **Reserve stock:** hold items for an order before payment, like seats in Module 10.

## Hints

- Use the labels from earlier modules: accepted, completed, delivered.
- Reuse ideas: idempotency keys, holds, retries, and caches.

Next: [TASK.md](TASK.md)
