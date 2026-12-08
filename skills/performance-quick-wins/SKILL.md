---
name: performance-quick-wins
description: The five fixes that make a slow app fast, as a checklist worked through item by item with before-and-after numbers tracked in a file. Fix N+1 queries (a list of 100 posts making 101 database calls becomes 2), add database indexes so queries stop scanning every row, cache hot data with Redis (or the platform's equivalent) so it is served from memory, lazy-load images so only what is on screen loads first, and update the UI before the server responds so every tap feels instant. Use whenever the user says slow, laggy, "takes forever to load", high database CPU, timeouts, expensive queries, N+1, indexes, caching, Redis, or asks to make the app or API faster, even if they only name one symptom. For the full set of perceived-performance UI patterns use app-polish; for Postgres schema and index detail load supabase-postgres-best-practices if available.
---

# Performance quick wins

Most slow apps are slow for one of five reasons, and each has a fix that takes an afternoon, not a rewrite. The order matters: measure, then fix the database (where seconds hide), then the network and images, then the perception layer. Every fix gets a before and after number, because "feels faster" is not a result.

## How to run this checklist

1. **Measure first.** Pick the three slowest user-facing flows (usually: the main list, a detail page, the dashboard). Record for each: request count, total time, and the slowest query, using the ORM's query logging, the database's slow-query log, the browser's network tab, or the platform's observability. Write these into the tracker as the baseline.
2. **Tracker** at `docs/checklists/performance-quick-wins.md` with the five items at `[ ]` and a Baseline table. Status key: `[x]` done with the after number, `[-]` not applicable with reason, `[!]` needs the user (infra, cost).
3. **One fix at a time, re-measure after each.** Keep the change that helped; revert the one that did not.
4. **Stack rules.** Postgres or Supabase: load `supabase-postgres-best-practices` (if installed) before writing any index or migration. Prisma, Drizzle, or an ORM: use its own batching and include mechanisms before adding a cache. Expo or React Native: image work goes through `expo-image` and virtualized lists.
5. **Finish** with lint, typecheck, tests, and the report with the before-and-after table.

## The checklist

### 1. Fix N+1 queries

The symptom: rendering a list of 100 items makes 101 database calls (one for the list, one per item for its author, counts, or related rows). Find them by turning on query logging and loading a list page: repeated identical query shapes with different IDs are the signature. Fix with one of:

- a join or an embedded select that returns the parent and its relations in one query (Supabase: `select('*, author:profiles(*), comments(count)')`; Prisma: `include`; Drizzle: `with`);
- a batched lookup: collect the IDs, run one `WHERE id IN (...)`, map in memory (a DataLoader where the stack has one);
- a database view or RPC for the dashboard-style aggregates.

Target: a list page is two round trips at most (the list, plus one batched fetch for anything that cannot join). Verify by counting queries in the log after the fix.

### 2. Add database indexes

The symptom: a query that gets slower as the table grows, high database CPU, `EXPLAIN ANALYZE` showing a sequential scan on a large table. For every slow query:

- run `EXPLAIN (ANALYZE, BUFFERS)` and look for `Seq Scan` on big tables and sorts that spill;
- index the columns in `WHERE`, `JOIN ... ON`, and `ORDER BY`, in that combined order for composite indexes; every foreign key column gets an index; use a partial index for the common filter (`WHERE deleted_at IS NULL`); use the right type (B-tree default, GIN for arrays, JSONB, and full-text, BRIN for append-only time series);
- do not index everything: each index slows writes and takes space. Add the ones the slow queries need, then check `pg_stat_user_indexes` later for unused ones;
- create indexes `CONCURRENTLY` on live tables and ship them as a migration.

Verify: re-run the `EXPLAIN` and the timing; the plan should use the index and the time should drop by an order of magnitude on large tables.

### 3. Cache hot data with Redis (or the platform equivalent)

The symptom: the same expensive read (home feed, leaderboard, config, a public profile, an aggregate) runs on every request. Cache-aside pattern:

- on read: check the cache by a versioned key (`feed:v2:user:123`); on miss, query the database, store with a TTL (seconds to minutes for hot data, hours for reference data), return;
- on write: delete or update the affected keys (invalidate, do not wait for the TTL) so users never see stale writes of their own;
- scope keys by user or tenant for anything private, and never cache a response that includes another user's private data under a shared key;
- use Redis (Upstash, Vercel KV, ElastiCache) for server caches; use HTTP caching headers and a CDN for public GET responses; on the client, the query library's cache (TanStack Query, SWR) already does stale-while-revalidate.

Verify: cache hit rate above about 80 percent for the targeted reads, and the database query count for that endpoint near zero under load.

### 4. Lazy-load images

The symptom: a page or screen downloads every image on mount, including the fifty below the fold. Fix:

- web: `loading="lazy"` and `decoding="async"` on every image below the fold, explicit `width` and `height`, responsive `srcset` and `sizes`, modern formats (WebP or AVIF) from an image CDN, and `fetchpriority="high"` on the one hero image that is the Largest Contentful Paint;
- native: virtualized lists (`FlatList` or FlashList) so off-screen rows do not mount, `expo-image` with `cachePolicy` and `priority`, thumbnails sized for the cell rather than the original, and a blurhash placeholder (see app-polish);
- both: serve images at the displayed size (not a 4000 px original into a 300 px slot) and compress at upload.

Verify: on first load only the visible images are requested (network tab or Expo DevTools), and total image bytes for the first screen drop.

### 5. Update the UI before the server responds

The one nobody asks for: optimistic updates. For any mutation with a predictable result (toggle, like, add, rename, reorder, mark done), apply the change locally the instant the user taps, send the request, and roll back if it fails. Implement it via app-polish items 2 (optimistic updates) and 19 (idempotency keys); do not duplicate the pattern here. Apply it to the three measured flows.

Verify: the interaction completes in under 100 ms on a throttled network, and a forced failure rolls back cleanly.

## Report format

```
## Performance quick wins: <app>
| Flow | Before (queries / ms) | After (queries / ms) | Fix |
| --- | --- | --- | --- |
Done (<n>): <item>: <what changed>
Not applicable (<n>): <item>: <reason>
Needs you (<n>): <item>: <infra or cost decision>
```

**Scoped runs.** If the caller names a scope, mark every out-of-scope item `[-] out of scope` and work only the rest.
