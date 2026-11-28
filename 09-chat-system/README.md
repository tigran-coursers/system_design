# Module 09: Chat System

## What you will learn

- How a server sends messages to users in real time.
- How to store messages and deliver missed ones.
- How to handle duplicate messages.

## Simple explanation

In a normal web app, the client asks and the server answers. In a chat, the server must also send new messages to users without being asked. One old way is polling: the client asks "anything new?" every second. This wastes many requests.

A better way is a WebSocket. The client opens one connection and keeps it open. The server can push messages through it at any time.

Connections break. A phone loses its network, or a server restarts. So the server must save each message in a database before it says "sent". When a user reconnects, the client tells the server the last message ID it has. The server sends all newer messages.

A client may send the same message twice after a timeout. If every message has a unique ID from the client, the server can see the repeat and ignore it.

## Key terms

- **Real-time:** updates arrive within about a second.
- **Polling:** the client asks for new data again and again.
- **WebSocket:** a connection that stays open in both directions.
- **Acknowledgment (ack):** a short reply that says "I received it".
- **Message ID:** a unique ID for each message.

## Hints

- Write the message ID on the arrows.
- Show an ack for each important step.

Next: [TASK.md](TASK.md)
