---
title: Web Crawling & URL Frontier
teaser: How do you discover and fetch billions of pages without hammering any single site or crawling forever?
category: data-flow
order: 1
techChoices: ["URL Frontier", "Bloom Filter", "Redis", "Distributed Workers"]
---

## Overview

Nothing is searchable until some process has fetched it. Crawling is
fundamentally a graph traversal — pages are nodes, links are edges, and you're
doing a distributed, rate-limited breadth-first search over a graph with no
fixed size and no fixed end. This is usually the first thing to sketch,
because indexing and query serving both assume a stream of fetched pages
already exists.

## API Design

There's no public REST endpoint here — crawling is an internal pipeline, not
something a client calls. The interesting "API" is the contract between the
URL frontier and the fetcher workers that pull from it:

```
Frontier.enqueue(url, priority)      -- discovered link goes in, ranked by priority
Frontier.dequeue(host) -> url | null -- a fetcher asks for its next URL to crawl
Frontier.ack(url, outcome)           -- fetcher reports success/failure/links-found
```

The one thing worth calling out: `dequeue` is parameterized by **host**, not
just "give me anything." That single detail is what makes per-host politeness
enforceable — a fetcher worker can't accidentally get handed ten URLs on the
same host back-to-back if the frontier is structured to prevent it.

An internal admin endpoint (`POST /internal/seeds`) is how new seed URLs get
injected to bootstrap or extend the crawl, but it's a minor detail next to
the frontier itself.

## Database Schema

**Basic tier — a single queue table:**

```sql
CREATE TABLE frontier (
  url         TEXT PRIMARY KEY,
  host        TEXT NOT NULL,
  status      TEXT NOT NULL DEFAULT 'pending', -- pending | in_progress | done | failed
  discovered_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_frontier_status ON frontier (status);
```

**Scaled tier — per-host queues plus a separate seen-set:**

```
frontier:{host}          -- a queue (list) of pending URLs for that host, one per host
seen_urls                -- Bloom filter: "have we ever enqueued this URL before?"
crawl_meta:{url}         -- Hash { last_crawled_ts, etag, content_hash }
```

Splitting one giant queue into `frontier:{host}` is the schema-level version
of the politeness requirement: dequeuing "the next URL for host X" is now a
single cheap operation on that host's own queue, instead of a scan over a
global queue filtered by host.

## Basic Approach — Single-Threaded Crawl Loop

### How it works

One process holds an in-memory queue of URLs, seeded with a handful of
starting pages. It pops a URL, fetches it, extracts outbound links, appends
new links to the queue, and repeats.

```
Queue ──▶ Fetch ──▶ Parse Links ──▶ (new URLs) ──▶ Queue
```

### Tradeoffs

- **Pro**: Trivial to implement and reason about — it's just BFS.
- **Con**: Single-threaded fetch throughput is nowhere near enough to crawl a
  meaningful slice of the web in any reasonable time.
- **Con**: Nothing stops the same URL from being enqueued (and fetched)
  repeatedly, and nothing stops hammering one host if many discovered links
  happen to point at it.

## Scaled Approach — Distributed Frontier, Partitioned by Host

### How it works

Split the frontier into many per-host queues, and run a pool of fetcher
worker machines that pull from them. A worker asks the frontier for "the next
URL for some host that isn't currently being crawled," fetches it, and
enqueues any newly discovered URLs (after checking a shared **Bloom filter**
so already-seen URLs are dropped in O(1) with a small, tunable false-positive
rate instead of never being deduplicated at all).

```
Fetcher Workers ──▶ Frontier (per-host queues) ──▶ Bloom Filter (dedup) ──▶ Fetch ──▶ Parse ──▶ enqueue new links
```

### Tradeoffs

- **Pro**: Fetch throughput now scales with the number of worker machines
  instead of being capped by one process.
- **Pro**: Partitioning by host makes "never crawl the same host twice in
  the same second" a property of the queue structure, not something every
  worker has to separately track.
- **Con**: A Bloom filter can false-positive ("seen" when it wasn't), silently
  dropping a URL that should have been crawled — an accepted tradeoff, since
  the alternative (an exact set) doesn't fit in memory at web scale.
- **Con**: Popular hosts (a few links pointing at millions of pages on one
  domain) create queue imbalance — one host's queue can dwarf every other
  host's, and that host still can only be crawled as fast as politeness
  allows.

## Advanced Approach — Priority Recrawl, Politeness, and Crawl Traps

### How it works

Three refinements layered on the distributed frontier:

- **Priority scoring**: URLs aren't FIFO — a homepage that changes daily is
  worth recrawling far more often than a page that hasn't changed in years.
  Score each URL by estimated change frequency and importance (e.g., inbound
  link count), and let the frontier dequeue higher-priority URLs first.
- **Politeness via `robots.txt` + adaptive delay**: fetch and cache each
  host's `robots.txt` once, respect its `Crawl-delay` and disallow rules, and
  back off further if a host starts responding slowly or with errors.
- **Crawl trap detection**: some sites generate infinite URLs dynamically
  (e.g., a calendar with a "next month" link forever). Cap crawl depth per
  host and flag hosts whose discovered-URL count grows suspiciously without
  bound.

```
Frontier ──▶ Priority Queue (per host) ──▶ robots.txt cache ──▶ Adaptive Delay ──▶ Fetch
```

### Tradeoffs

- **Pro**: Recrawl budget gets spent on the pages most likely to have
  changed, instead of being spread uniformly across a mostly-static web.
- **Pro**: Adaptive politeness protects both the crawled site and the
  crawler's own reputation (getting IP-banned defeats the whole point).
- **Con**: Priority scoring is itself a whole estimation problem — getting it
  wrong means either stale results or wasted crawl budget on pages that never
  change.
- **Con**: Crawl-trap heuristics can misfire on legitimately huge sites
  (a large e-commerce catalog), so they need tuning, not just a hard cap.

## Tech Choices

- **Bloom filter** — memory-efficient, O(1) "have we seen this URL" check
  at a scale where an exact set would be too large to hold in memory.
- **Redis** — backs the per-host queues and `robots.txt`/politeness state
  that every fetcher worker needs to share.
- **Distributed worker pool** — horizontally scalable fetch throughput,
  independent of the frontier's own storage.
- **DNS cache** — a plain but important detail: at crawl scale, redundant
  DNS lookups for the same host add up to real latency if not cached locally.

## How to Vocalize This in an Interview

Open by naming it as BFS over a graph — that's the shape everyone already
knows. Then immediately pivot to what makes it hard in practice: politeness
forces per-host partitioning, scale forces a Bloom filter instead of an exact
seen-set, and an infinite web forces crawl-trap limits. Landing on "the
interesting part isn't the traversal, it's the constraints on top of it" is
what separates this from a toy graph-search answer.
