# Task 05: Fast Product Catalog

## Scenario

An online shop has a product catalog. Admins sometimes change prices. The product database is busy, and pages are slow.

## Requirements

- Exercise assumptions: 5,000 products, 20,000 product views per minute, and about 30 product changes per day.
- After a price change, customers may see the old price for at most 5 minutes.
- **You choose:** the missing part, its TTL, and what happens to the cache when a product changes.

## Actions

1. On the page "1 Read a product", replace the dashed "Missing part" box with a cache.
2. Draw the cache hit path. Use step labels H1, H2, and so on.
3. Draw the cache miss path. Use step labels M1, M2, and so on.
4. Write your TTL, one benefit, and one cost in the note.
5. On the page "2 Update a product", show what happens to the cached product when an admin changes its price.

## Done when

- [ ] Hit and miss paths are both clear and numbered.
- [ ] The update page shows how the cached copy is removed, updated, or expires.
- [ ] Your design meets the 5-minute limit.
- [ ] Notes explain the TTL, one benefit, and one cost.
