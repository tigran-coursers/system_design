# Module 02: Notes App

## What you will learn

- How one application has different flows.
- How to decide what data the system must store.

## Simple explanation

A real application does more than one thing. A notes app lets users save a note and read it later. Each user action is a separate flow.

When you plan storage, think about what you must keep. A note needs an ID, so the system can find it again. It needs an owner, so users see only their own notes. It also needs the text and the time it was saved.

Example: Ana writes "Buy milk" and taps Save. The app sends the note to the server. The server checks that Ana is logged in. Then it writes a row in the database.

## Key terms

- **Flow:** the steps for one user action, such as "save a note".
- **API endpoint:** an address on the server for one action, such as `POST /notes` or `GET /notes/{id}`.
- **Record:** one saved item in the database, such as one row in a table.
- **Field:** one piece of a record, such as `title`.
- **Authentication:** checking who the user is, usually with a login token.

## Hints

- Draw each flow on its own page. The board already has two pages.
- After a save, the response often contains the new note ID.
- Store only data that you need. Ask: "Which screen uses this field?"

Next: [TASK.md](TASK.md)
