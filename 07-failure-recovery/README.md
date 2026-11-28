# Module 07: Failure Recovery

## What you will learn

- How to find single points of failure.
- How replication, failover, and backups help.
- Why a server failure and a data mistake need different recovery.

## Simple explanation

Every part of a system can fail. If one part fails and the whole system stops, that part is a single point of failure. A single database is a common one.

Replication keeps a second, up-to-date copy of the database on another machine, called a replica. If the main database server dies, you can promote the replica. This is failover. Failover can be manual or done by a tool, but it takes time. Recent writes may be lost. You must test it.

Replication does not protect you from mistakes. If someone deletes data by accident, the replica deletes it too. For this, you need backups: saved copies from earlier times, kept in a separate place. You restore a backup to get back to a time before the mistake.

## Key terms

- **Single point of failure (SPOF):** one part that stops the whole system when it fails.
- **Primary:** the database server that accepts writes.
- **Replica:** a copy of the database that follows the primary.
- **Failover:** switching work from a failed server to a working one.
- **Backup:** a saved copy of data from a past time.
- **Restore:** loading a backup to recover data.

## Hints

- A backup on the same disk as the database is not safe.
- A backup that nobody has tested may not work.

Next: [TASK.md](TASK.md)
