### Should you use a plain JS object with no eviction?

**Usually no** — unless the set of keys is strictly fixed and small (e.g., a handful of static config entries).

* **Memory leak / OOM crash:** Without eviction (such as LRU) or a size cap, every new unique key stays in memory forever until the Node.js process hits its heap limit and crashes.
* **Stale data:** Without TTL/expiration, cached entries never refresh unless explicitly invalidated.
* **No persistence or multi-process sharing:** Data is lost on restart and isn't shared if you run multiple worker processes (e.g., `cluster` / PM2).

**Better lightweight alternative for a single server:** You don't necessarily need Redis or Memcached yet—use a bounded in-memory cache (such as `lru-cache`, or a `Map` with a max size and TTL) so memory stays capped. Move to Redis/Memcached if you need persistence or shared state across processes, and use a CDN for cacheable HTTP responses or static assets.

---

### Log note summary

The log note records a directive to **halt `gemin` and remove `README.md`**.
