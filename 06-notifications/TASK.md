# Task 06: Order Confirmation Emails

## Scenario

A bookshop sends an email after each order. The order server calls the email provider and waits. When the provider is slow, customers wait up to 30 seconds on the order page.

## Requirements

- The order page must answer quickly, even when the email provider is slow.
- Exercise assumptions: 3,000 orders per day. The provider is sometimes slow for 10 minutes.
- Label which steps mean order accepted, email job completed, and email delivered.
- **You choose:** the retry rule, and how the worker remembers which emails it already sent.

## Actions

1. On the page "1 Improve this design", find the step that makes customers wait.
2. Add the queue and the worker.
3. Write your retry rule in the note.
4. Replace the dashed "Your choice" box with your way to remember sent emails.
5. On the page "2 Slow provider", show a timeout, a retry, and how a duplicate email can happen.
6. Show how your design reduces duplicates, and why it cannot guarantee only one email.

## Done when

- [ ] The order response no longer waits for the email provider.
- [ ] Accepted, completed, and delivered are clearly labeled.
- [ ] Notes explain the retry rule and its costs.
