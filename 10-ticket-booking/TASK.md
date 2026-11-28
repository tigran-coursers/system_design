# Task 10: Concert Tickets

## Scenario

A concert hall sells tickets online. Last year, two fans got tickets for the same seat. Some fans were charged twice.

## Requirements

- Exercise assumptions: 2,000 seats. 20,000 users arrive in the first 5 minutes of the sale. A hold lasts 10 minutes.
- Never sell the same seat twice.
- Show temporary holds, expiration, and all payment results: success, failure, and no answer.
- A repeated payment request or callback must not charge or sell twice.

## Actions

1. On the page "1 Find the risks", place red risk markers on four problems.
2. On the page "3 Seat states", connect the states with arrows. Label what causes each change.
3. On the page "2 Your design", draw the flow from choosing a seat to a sold ticket.
4. Show how your design stops two holds on one seat. Replace the dashed "Your choice" box.
5. Show how expired holds become available again.
6. In the notes, explain repeated payment requests and a payment success after expiration.

## Done when

- [ ] The design cannot sell one seat twice.
- [ ] All three payment results lead to a clear seat state.
- [ ] Notes explain the benefits and costs of your choices.
