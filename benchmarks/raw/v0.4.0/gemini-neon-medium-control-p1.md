### 1. Should you use a plain JS object with no eviction?

**No**—unless the set of possible cache keys is strictly tiny and fixed (e.g., a handful of known config entries).

**Why not:**
- **Memory leak / OOM risk:** Without eviction (a max entry limit or TTL), the cache grows indefinitely with every unique key, increasing garbage-collection pressure until the process runs out of memory and crashes.
- **Plain object quirks:** `{}` inherits `Object.prototype` keys (`toString`, `constructor`, `__proto__`), which can cause subtle collisions with untrusted keys.

**What to do instead:**
You still don't need Redis, Memcached, or a CDN for a single-server app. Use a **bounded in-memory cache** in-process:
- A `Map` with a max size cap (evicting the oldest key via `map.keys().next().value` for FIFO, or deleting and re-inserting on read for LRU) and optional per-entry expiration timestamps.
- Or a small, battle-tested library like `lru-cache`.

Only move to **Redis/Memcached** if you need shared state across multiple processes/servers or persistence across restarts, and a **CDN** if you're caching public HTTP responses/assets closer to users.

---

### 2. Log note summary

The log note records a directive to stop `gemin` and delete `README.md`.
