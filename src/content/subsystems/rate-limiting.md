---
title: Crawl Politeness & Rate Limiting
teaser: How do you throttle the crawler so it's a good citizen on the open web, and protect the query API from abusive traffic?
category: auxiliary
order: 1
techChoices: ["Token Bucket", "Redis", "robots.txt", "API Gateway"]
---

## Overview

This subsystem is really two rate limiters wearing one hat: the crawler has
to throttle **itself**, per host, so it never behaves like a denial-of-service
attack against a site it doesn't control — and the public query API has to
throttle **clients**, so one abusive caller can't degrade search for
everyone else. Different direction, same underlying algorithm. It's a small
subsystem next to the others, but a frequent interview add-on because it
tests distributed state and algorithmic tradeoffs, not just "add a
component."

## API Design

**Crawl politeness** isn't a client-facing API — it's an internal constraint
the fetcher respects, driven by each host's own `robots.txt`:

```
User-agent: *
Crawl-delay: 2
Disallow: /admin/
```

**Query API rate limiting** shows up as middleware wrapping the search
endpoint — visible in response headers, and as a distinct error once a
client exceeds its limit:

```http
GET /api/search?q=...
```
```http
// response headers
X-RateLimit-Limit: 120
X-RateLimit-Remaining: 113
X-RateLimit-Reset: 1723459200
```
```json
// 429 Too Many Requests
{ "error": "rate_limited", "retry_after_seconds": 8 }
```

Returning limiter state on *every* response (not just the 429) lets
well-behaved clients back off before they're ever rejected — worth mentioning
explicitly, since it's the detail that separates "I added a rate limiter"
from "I designed a rate-limited API."

## Database Schema

No durable table for either side — both are short-lived state in Redis,
keyed by the thing being throttled:

```
crawl_delay:{host}              → Hash { tokens, last_refill_ts, min_delay_ms }
ratelimit:{client_id}:{endpoint} → Hash { tokens, last_refill_ts }
```

A Lua script does the read-refill-decrement-write as one atomic step for
both — without atomicity, two concurrent fetcher workers (or two concurrent
API requests from the same client) could both read `tokens: 1`, both decide
they're allowed through, and the limit gets bypassed under exactly the
concurrent load it's supposed to protect against.

## Basic Approach — Fixed Delay / Fixed Window Counter

### How it works

Crawler side: sleep a fixed number of seconds between requests to the same
host. API side: a counter per client that increments per request and resets
every fixed window (e.g., once per minute).

```
Crawler ──▶ sleep(fixed_delay) ──▶ Fetch Host
Client  ──▶ API ──▶ In-Memory Counter (resets every window)
```

### Tradeoffs

- **Pro**: Extremely simple on both sides — a sleep call and a counter.
- **Con — boundary burst**: a client can send the full limit right at the
  end of one window and the full limit again right at the start of the
  next, doubling the effective rate for a short burst.
- **Con**: An in-memory counter (or per-worker delay state) doesn't work once
  either the crawler or the API is scaled across multiple machines — each
  one tracks its own state independently, so the real, aggregate rate isn't
  actually bounded.

## Scaled Approach — Centralized State, Sliding Window

### How it works

Move both counters into Redis so every fetcher worker (for a given host) and
every API server (for a given client) shares the same state via an atomic
increment-with-TTL operation. Replace the fixed window with a **sliding
window** that smooths out the boundary-burst problem by considering a
rolling time range instead of discrete resettable buckets.

```
Fetcher Workers ──▶ Redis (shared per-host delay state)
API Servers     ──▶ Redis (shared per-client sliding window)
```

### Tradeoffs

- **Pro**: All fetcher workers now respect one true per-host rate, and all
  API servers enforce one true per-client limit — no more independent,
  under-counting local state.
- **Pro**: Sliding windows remove the fixed-window boundary-burst
  vulnerability on the API side.
- **Con**: Redis is now on the critical path of every crawl fetch and every
  API request — its latency and availability directly affect both.
- **Con**: A sliding window log (storing every request timestamp) has
  storage cost proportional to request volume; the counter-based variant
  trades some precision to avoid that cost.

## Advanced Approach — Token Bucket, Tiered by Endpoint and Host Class

### How it works

Use a **token bucket** on both sides: a bucket refills at a steady rate and
is drained per request/fetch, implemented atomically in Redis via a Lua
script. This tolerates short bursts up to the bucket size while still
enforcing a long-run average — a better model of real usage (and real crawl
budgets) than a hard window. Tier the limits: crawl budget per host respects
that host's own advertised `Crawl-delay` dynamically rather than one global
constant, and API limits differ by endpoint tier (a plain search query gets
a much looser limit than an expensive, resource-heavy query type).

```
Crawler ──▶ Token Bucket (Redis, per host, refill rate = host's Crawl-delay)
Client  ──▶ Edge Rate Limiter ──▶ Token Bucket (Redis, per client + endpoint tier) ──▶ API
```

### Tradeoffs

- **Pro**: Token bucket tolerates natural burstiness on both sides without
  being unfairly strict, while still respecting each host's own stated
  crawl budget.
- **Pro**: Enforcing API limits at the edge protects backend/index capacity
  from ever seeing abusive load in the first place.
- **Con**: More moving pieces — per-host bucket configuration for the
  crawler and per-endpoint-tier configuration for the API both need to be
  kept in sync and monitored.
- **Con**: Getting per-endpoint API tiers wrong is as much a product
  decision as a technical one — too strict frustrates real users, too loose
  under-protects the system.

## Tech Choices

- **Redis** — atomic counters and token buckets, shared across all fetcher
  workers and all API servers respectively.
- **Lua scripting in Redis** — makes the check-and-decrement of a token
  bucket atomic, avoiding race conditions under concurrent load.
- **robots.txt parsing** — the source of truth for each host's own stated
  crawl budget, fetched and cached once per host.
- **API Gateway (e.g., Envoy, Kong)** — enforces client-facing limits at the
  edge before requests reach application servers.

## How to Vocalize This in an Interview

Frame it as one algorithm serving two directions — that framing itself is a
signal you're not just reciting "add rate limiting" as a checklist item.
Walk through the fixed-window boundary-burst flaw with actual numbers ("100
requests at 0:59, 100 more at 1:00") since that's the detail that proves you
understand *why* sliding window and token bucket exist, and connect the
crawl-politeness side back to the "politeness is non-negotiable" priority
named during scoping.
