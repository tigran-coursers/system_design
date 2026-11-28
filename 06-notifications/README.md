# Module 06: Notifications

## What you will learn

- How a queue moves slow work out of the user's request.
- Why retries can cause duplicate work.

## Simple explanation

Some work is slow, such as sending an email through an outside provider. If the server waits for it, the user waits too. Instead, the server can put a message in a queue and answer the user at once. A worker takes messages from the queue and does the slow work later. This is asynchronous work. Draw it with a dashed arrow.

Use three words carefully. An order is **accepted** when the server saves it. The email job is **completed** when the provider accepts the email. The email is **delivered** only when it reaches the customer's inbox.

If the provider fails, the worker can retry. But a retry can repeat work. The worker may send the email and crash before it marks the job as done. A queue usually delivers a message at least once, not exactly once. So the worker must check if the work was already done.

## Key terms

- **Queue:** a list of messages waiting to be processed.
- **Worker:** a program that takes messages from a queue and does the work.
- **Retry:** trying again after a failure or timeout.
- **Timeout:** the longest time you wait for an answer.
- **Idempotent:** doing the same action twice has the same result as once.

## Hints

- Limit retries and wait longer between them.
- Give each email job a unique ID.

Next: [TASK.md](TASK.md)
