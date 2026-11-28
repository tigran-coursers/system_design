# Task 08: Short Links for a Marketing Team

## Scenario

A marketing team wants short links for posters and messages. A developer built a first version quickly. It has design problems.

## Requirements

- Exercise assumptions: 1 million new links per month. Each link is opened 100 times on average. Peak traffic is 5 times the average. Each stored link uses about 500 bytes.
- Two links must never share a short code.
- **You choose:** how codes are made and if the redirect flow uses a cache.

## Actions

1. On the pages "1 Create link" and "2 Redirect", place red risk markers on the problems you find.
2. Improve the create flow. Show how your design handles a duplicate short code.
3. Improve the redirect flow for many reads.
4. Complete the "Stored data" box with the fields for one link.
5. On the page "3 Estimates", calculate creates per second, redirects per second at peak, and storage for 5 years.

## Done when

- [ ] Both flows are complete, numbered, and attached.
- [ ] The duplicate-code case is shown with clear steps.
- [ ] Estimates show the steps, not only the results.
- [ ] A note explains one benefit and one cost of your code method.
