# Module 05: Caching

## What you will learn

- What a cache is and when it helps.
- The difference between a cache hit and a cache miss.
- Why cached data can become old.

## Simple explanation

Some data is read often but changes rarely. Thousands of people view a product page, but its price changes maybe once a week.

A cache is fast memory that keeps a copy of data. The server first looks in the cache. If the data is there, it returns it quickly. If not, it reads the database and puts a copy in the cache for next time.

But a copy can become old. If an admin changes a price in the database, the cache may still have the old price. You can delete the cached copy when data changes. You can also give each copy a time to live, so it expires.

## Key terms

- **Cache:** fast storage that keeps copies of data, for example Redis.
- **Cache hit:** the data is in the cache.
- **Cache miss:** the data is not in the cache, so the server reads the database.
- **Stale data:** a copy that is older than the real data.
- **TTL (time to live):** how long a copy stays in the cache.
- **Invalidation:** removing or updating a cached copy after a change.

## Hints

- Draw hit and miss paths with different step letters, such as H1 and M1.
- A long TTL means fewer database reads but older data.

Next: [TASK.md](TASK.md)
