[Cache-aside](https://docs.aws.amazon.com/whitepapers/latest/database-caching-strategies-using-redis/caching-patterns.html#cache-aside-lazy-loading):

- Cache is populated when data is read
- When reading data, read from cache
  - If it's a cache hit, return data
  - If it's a cache miss
    1. Read from database
    2. Write to cache
    3. Return data
- Good when data is frequently read

[Write-Through](https://docs.aws.amazon.com/whitepapers/latest/database-caching-strategies-using-redis/caching-patterns.html#write-through):

- Cache is populated when data is written
- When writing data, write to both the database and the cache
- Good when data isn't frequently writen