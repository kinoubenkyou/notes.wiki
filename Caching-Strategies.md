[Cache-aside](https://docs.aws.amazon.com/whitepapers/latest/database-caching-strategies-using-redis/caching-patterns.html#cache-aside-lazy-loading):

- When there's cache miss and a server reads from the database, it also writes to the cache
- Better cache memory as only requested data is cached
- Initial requests have longer response time

[Write-Through](https://docs.aws.amazon.com/whitepapers/latest/database-caching-strategies-using-redis/caching-patterns.html#write-through):

- When a server writes to the database, it also writes to the cache
- Cost more cache memory as all data is cached until expired
- All requests have better response time
- Can reduce cache time-to-live to reduce memory, but this increases cache miss and thus increase response time
