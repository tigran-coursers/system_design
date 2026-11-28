# Module 01: Request Flow

## What you will learn

- How a client, a server, and a database work together.
- How a request travels and how a response comes back.

## Simple explanation

When you open a web page, your browser asks a server for information. The server asks a database for the data. The database sends the data back. The server builds an answer and sends it to the browser.

Each step in this trip is a message. In a diagram, we draw each message as an arrow. We number the arrows to show the order.

Example: a student opens the grades page. The browser sends a request. The server reads the grades from the database. The server returns a page with the grades.

## Key terms

- **Client:** the program that asks for something. Here, it is the browser.
- **Server:** a program that receives requests and does the work. Here, it is a Java application server.
- **Database:** a program that stores data safely on disk, for example PostgreSQL.
- **Request:** a message that asks for something, such as `GET /grades`.
- **Response:** the answer to a request, such as an HTML page or JSON data.

## Hints

- The browser does not talk to the database directly. Think about passwords and security.
- One arrow is one message. A request and its response are two arrows.
- Each arrow label needs a number and an action.

Next: [TASK.md](TASK.md)
