# Task 09: Team Chat

## Scenario

A company wants a small chat for its staff. A first version uses polling and keeps messages only in server memory.

## Requirements

- Exercise assumptions: 5,000 staff, up to 1,000 online at once. Each online user sends about 1 message per minute.
- Show connected users, message delivery, message storage, and delivery after a user reconnects.
- Duplicate messages must not appear twice in the chat.
- One chat server is enough.

## Actions

1. On the page "1 Find the risks", place red risk markers on the problems.
2. On the page "2 Your design", show Ana and Ben connected to the chat server.
3. Draw how Ana's message is saved and delivered to Ben. Include message IDs and acks.
4. On the page "3 Reconnect", show how Ben gets missed messages after his phone was offline.
5. In the note, explain how your design handles a message that Ana sends twice.

## Done when

- [ ] The design has no polling for new messages.
- [ ] Each message is saved before it counts as sent.
- [ ] The reconnect flow uses the last message ID.
- [ ] The duplicate note is clear and realistic.
