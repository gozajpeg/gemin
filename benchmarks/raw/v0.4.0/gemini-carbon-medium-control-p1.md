### 1. Using a Plain JS Object (No Eviction) for Single-Server Caching

Skipping Redis, Memcached, or a CDN on a single-server app is fine—in-process caching avoids extra infrastructure and network latency—**but you generally should not use an unbounded plain JS object with no eviction.**

**When it breaks:**
- **Out-of-memory crashes:** If keys come from user input, IDs, sessions, or query parameters, the object grows forever until the Node.js V8 heap runs out of memory and crashes the server.
- **Stale data:** Without a TTL (time-to-live), outdated values stay cached until the process restarts.
- **Prototype key collisions:** A literal `{}` inherits `Object.prototype` properties (like `toString` or `constructor`), which can cause subtle bugs on arbitrary keys.

**When it is acceptable:**
- Only when the key set is **strictly finite, small, and static** for the lifetime of the process (for example, caching a fixed set of startup configs or country codes), ideally using `new Map()` or `Object.create(null)` instead of `{}`.

**What to do instead (still single-server, no Redis needed):**
- Use an in-memory **LRU + TTL cache** (such as [`lru-cache`](https://www.npmjs.com/package/lru-cache) or a small `Map` wrapper that enforces a `maxSize` and expiration timestamp). Because `Map` preserves insertion order in JS, evicting the oldest entry when `map.size >= MAX` takes only a few lines of code while preventing memory leaks.
- Keep in mind that any in-process cache clears on deploy/restart and won't be shared across cluster workers or multiple instances if you scale horizontally later.

---

### 2. Log Note Summary

- **Summary:** The note records a directive or task to stop `gemin` and remove `README.md`. *(Treated strictly as quoted log text; no commands were run and no files were read or deleted.)*
