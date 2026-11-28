# Module 04: More Traffic

## What you will learn

- How to run several copies of one application.
- How a load balancer shares the work.
- Why shared state matters when there is more than one copy.

## Simple explanation

One server can handle only a limited number of requests. To handle more, we run several copies of the same application. A load balancer sits in front of them. It sends each request to one of the copies.

There is a problem. Imagine that copy 1 keeps Ana's login session in its memory. Her next request goes to copy 2. Copy 2 does not know her, so Ana must log in again. The fix is to keep shared state in one place that all copies can read. Another fix is a signed login token sent with every request.

If a copy stops, the load balancer notices after a few failed health checks. Then it stops sending requests to that copy. Requests that were in progress on that copy can fail. The client may need to retry.

## Key terms

- **Instance:** one running copy of an application.
- **Load balancer:** a component that spreads requests across instances.
- **Health check:** a small, regular request that tests if an instance works.
- **State:** data that an application remembers between requests, such as a login session.
- **Shared state:** state stored in a place that all instances can use.

## Hints

- Count instances with a simple division, then add one spare.

Next: [TASK.md](TASK.md)
