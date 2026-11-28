# Task 07: Keep the Clinic Running

## Scenario

A medical clinic uses a web system to book appointments.

## Requirements

- Exercise assumptions: the clinic can lose at most 15 minutes of data. After a server failure, booking must work again within 1 hour.
- Second case: at 10:30, a staff member deletes all of today's appointments by mistake. Someone notices at 11:00.
- Do not promise zero downtime or zero data loss.

## Actions

1. On the page "1 Find the risks", study the current design.
2. Place the red risk markers on at least three failure risks. Write each risk in one short sentence.
3. On the page "2 Improved design", build a better design.
4. Show where the replica and the backups are. Show how often backups are taken.
5. In the note "After a server failure", explain the recovery steps and possible data loss.
6. In the note "After accidental deletion", explain why the replica cannot help and how you restore data.

## Done when

- [ ] At least three risks are marked and explained.
- [ ] The improved design removes or reduces each marked risk.
- [ ] Both recovery notes are complete and different.
- [ ] Your design fits the 15-minute and 1-hour assumptions.
