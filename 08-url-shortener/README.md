# Module 08: URL Shortener

## What you will learn

- How to design a system with two very different flows.
- How to avoid duplicate short codes.
- How to make simple traffic and storage estimates.

## Simple explanation

A URL shortener turns a long link into a short one, such as `sho.rt/aZ3k9Q`. The part `aZ3k9Q` is the short code. When someone opens the short link, the system finds the long link and sends a redirect. The browser then opens the long link.

Opening links is much more common than creating them. A cache from Module 05 can help.

Two links must never get the same code. If codes are random, two can be equal by chance. This is a collision. A unique rule in the database rejects the second insert. Then the server makes a new code and tries again. Another way is to turn a counter into a short text.

To estimate, divide by the seconds in a day. One day has about 86,400 seconds, so 1 million requests per day is about 12 per second.

## Key terms

- **Short code:** the short, unique part of the link.
- **Redirect:** a response, such as HTTP 302, that tells the browser to open another address.
- **Collision:** two items get the same code by chance.
- **Unique constraint:** a database rule that blocks duplicate values in a column.
- **Read-heavy:** a system with many more reads than writes.

## Hints

- With 62 characters (a-z, A-Z, 0-9), 6 characters give about 56 billion codes.

Next: [TASK.md](TASK.md)
