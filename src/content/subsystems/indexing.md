---
title: Indexing & the Inverted Index
teaser: How do you turn crawled pages into a structure that answers "which documents contain this word" instantly?
category: data-flow
order: 2
techChoices: ["Inverted Index", "MapReduce", "BM25", "Delta Encoding"]
---

## Overview

A crawled page is just text until something turns it into a structure a
query can search quickly. That structure is the **inverted index**: a
mapping from term → the list of documents containing it (a "postings
list"), instead of a document → its terms (a "forward index," which is what
you'd naturally store the raw page as). The whole reason query serving can
answer in milliseconds instead of scanning billions of pages is that this
inversion already happened ahead of time.

## API Design

Like crawling, indexing is an internal pipeline rather than something a
client calls directly:

```
Indexer.process(doc_id, html) -> void   -- tokenizes, scores, writes postings
Indexer.reindex(doc_id) -> void         -- re-processes a single doc (e.g., after recrawl)
```

`Indexer.process` is the whole subsystem in one call: parse the HTML, tokenize
into terms, compute a per-term relevance signal, and merge the result into
the term's postings list. Everything else in this page is about how that one
operation is made fast and durable at scale.

## Database Schema

**Conceptual shape — one postings list per term:**

```
term:"search"  → [ (doc_id: 41, tf: 3, positions: [12, 88, 140]),
                    (doc_id: 7,  tf: 1, positions: [4]),
                    ... ]
```

```sql
-- forward index: doc metadata, kept separately from the postings themselves
CREATE TABLE documents (
  doc_id      BIGINT PRIMARY KEY,
  url         TEXT NOT NULL,
  title       TEXT,
  fetched_at  TIMESTAMPTZ NOT NULL
);
```

Storing `positions` (where in the document each occurrence falls) is what
later lets query serving support phrase queries ("machine learning" as an
exact phrase, not just both words present anywhere) — worth mentioning
explicitly, since it's the detail that connects this schema choice to a
feature two subsystems away.

## Basic Approach — Single-Machine, Build-From-Scratch

### How it works

Hold the entire index as an in-memory hash map (term → postings list) on one
machine. On a batch cadence, reprocess every crawled document from scratch
and rebuild the map.

```
Crawled Docs ──▶ Tokenize ──▶ In-Memory Map (term → postings)
```

### Tradeoffs

- **Pro**: Simplest possible design — a hash map is all the data structure
  you need.
- **Con**: The whole index has to fit in one machine's memory, which caps
  out long before web scale.
- **Con**: Rebuilding from scratch means the index is only ever as fresh as
  the last full rebuild — there's no notion of incrementally adding one new
  document.

## Scaled Approach — Distributed Build (MapReduce-Style)

### How it works

Split index construction into a **map** phase (each worker tokenizes a
shard of documents into `(term, doc_id, positions)` tuples) and a **reduce**
phase (tuples for the same term, wherever they came from, get grouped and
merged into that term's final postings list). This is the same shape as a
classic MapReduce word count, just emitting positions instead of counts.

```
Docs (sharded) ──▶ Map: (term, doc_id, positions) ──▶ Shuffle by term ──▶ Reduce: merge into postings list
```

### Tradeoffs

- **Pro**: Both tokenization and merging parallelize across many machines —
  index build time scales with cluster size, not corpus size on one box.
- **Pro**: The output — one postings list per term — is naturally
  shardable across serving nodes afterward (see Sharding & the Distributed
  Index).
- **Con**: Still fundamentally a batch process — a document crawled after a
  build starts won't appear in the index until the next full run.
- **Con**: The shuffle-by-term step moves a large volume of intermediate
  data across the network, which becomes the actual bottleneck at scale.

## Advanced Approach — Incremental Segments, Compression, and Ranking Signals

### How it works

Three refinements on top of the batch build:

- **Segment-based incremental indexing**: instead of rebuilding one giant
  index, write each new batch of documents as its own small immutable
  "segment" (its own mini inverted index), and merge small segments into
  larger ones in the background over time. A query then searches across all
  live segments and merges results — new documents become searchable within
  minutes, not on the next full rebuild.
- **Compression**: postings lists are dominated by long lists of
  monotonically increasing doc IDs — store them as **delta-encoded,
  variable-byte** integers (the gap since the previous ID, using only as
  many bytes as the value needs) instead of raw fixed-width integers, cutting
  index size dramatically.
- **Precomputed ranking signals**: attach a static relevance signal per
  document at index time (e.g., **BM25** term-frequency scoring, or a
  PageRank-style authority score) so query serving can rank quickly using
  precomputed numbers instead of computing relevance from raw text on every
  query.

```
New Docs ──▶ New Segment (own mini-index) ──┐
                                             ├─▶ Query merges across all live segments
Older Segments ──▶ Background Merge ─────────┘
```

### Tradeoffs

- **Pro**: Freshness improves from "next full rebuild" to "next segment
  flush," without touching how the rest of the index is stored.
- **Pro**: Delta + variable-byte encoding routinely shrinks postings lists by
  an order of magnitude, which matters enormously once the index has to be
  held in memory across many serving nodes.
- **Con**: More segments means each query does more merging work across
  segments — the background merge process has to keep segment count bounded,
  which is itself an ongoing operational cost (this is the same tradeoff
  Lucene-based engines like Elasticsearch make explicitly).
- **Con**: Precomputed signals go stale the moment something changes (a page
  gains a thousand new inbound links) — they're a deliberate freshness/speed
  tradeoff, not free accuracy.

## Tech Choices

- **MapReduce / Spark** — the standard model for building an inverted index
  in parallel across a document corpus.
- **BM25** — a precomputed, well-understood term-relevance scoring function,
  the default starting point before any learned ranking model.
- **Delta + variable-byte encoding** — the standard compression scheme for
  postings lists of monotonically increasing doc IDs.
- **Lucene-style segments** — the production-proven pattern for incremental,
  near-real-time indexing without full rebuilds.

## How to Vocalize This in an Interview

Introduce the inverted index by contrasting it with the forward index you'd
naturally think to store first — "a document → its words" is what crawling
gives you, but a query needs the reverse. Build up from a single-machine
hash map to MapReduce only once "what if the index doesn't fit on one
machine" comes up naturally, and bring up segments/incremental indexing as
the direct answer to "how fresh is this index, really" rather than a fact
recited on its own.
