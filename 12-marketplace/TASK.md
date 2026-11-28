# Task 12: LocalMarket

## Scenario

LocalMarket is a website where small sellers sell handmade goods. Customers browse products, order, and pay online. Sellers update their stock and ship orders.

## Requirements

- Exercise assumptions: 300 sellers, 20,000 products, 2,000 orders per day. Holiday peaks are 10 times higher.
- Show browsing, ordering, stock changes, payment, and notifications to the customer and the seller.
- An item must not be sold when its stock is zero.
- Microservices are not required. Choose the simplest design that meets the needs.

## Actions

1. Open `diagram.drawio`. You start with an empty board.
2. Choose your components and place them. Add pages if you need them.
3. Draw and number each required flow.
4. Mark which steps mean accepted, completed, and delivered.
5. Show what happens when payment succeeds but a later step fails.
6. Add notes for your three most important choices, with one benefit and one cost each.

## Done when

- [ ] All five flows are on the board and easy to follow.
- [ ] Stock cannot go below zero, and you can explain why.
- [ ] The payment failure case ends in a clear order status.
- [ ] Every component has a reason to exist.
