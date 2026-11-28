# Module 10: Ticket Booking

## What you will learn

- How to hold a seat for a short time.
- How to stop two people from buying the same seat.

## Simple explanation

When a user picks a seat, the system holds it for a few minutes while the user pays. If the user does not pay in time, the hold expires. So a seat has states: available, held, and sold.

Two users can click the same seat at the same moment. If the server first checks "is it free?" and then writes "held", both requests may see "free". This is a race condition. The database must make the check and the change in one step. `UPDATE seats SET status='held' WHERE id=12 AND status='available'`. Only one request can change the row.

Payment providers usually send the result later, in a callback. The result can be success, failure, or no answer yet. Providers can send the same callback twice, and users can click "Pay" twice. Use an idempotency key, so the system processes one payment only once.

## Key terms

- **Hold (reservation):** a seat kept for one user for a short time.
- **Race condition:** two actions at the same time give a wrong result.
- **Conditional update:** a change that happens only if a condition is still true.
- **Callback (webhook):** a request that another service sends to your server later.
- **Idempotency key:** a unique key that marks repeated requests as the same request.

## Hints

- Decide what happens if payment succeeds after the hold expired.

Next: [TASK.md](TASK.md)
