# Task 04: Prepare for a Big Sale

## Scenario

LearnFast sells online video courses. It runs on one application server. Next week there is a big sale.

## Requirements

- Exercise assumptions: today the peak is 50 requests per second. During the sale, the peak is 400 requests per second. One instance handles about 150 requests per second.
- Users must stay logged in when their requests go to different instances.
- Keep one database.
- **You choose:** the number of instances, and where shared session data is stored.

## Actions

1. On the page "1 Improve this design", study the current design.
2. Add a load balancer and enough application instances. Use the spare parts in the bank.
3. Write your instance calculation in the note.
4. Replace the dashed "Your choice" box with the place where you store sessions. Connect it.
5. On the page "2 One instance stops", show what happens when one instance stops. Explain what happens to requests in progress and to logged-in users.

## Done when

- [ ] The load balancer sends requests to at least two instances.
- [ ] Session data is no longer only in one instance's memory.
- [ ] Page 2 explains the failure case, including its costs.
