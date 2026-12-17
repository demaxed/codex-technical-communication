# Worked examples

All measurements, logs, and paths below belong to the example scenarios.

## A decision with competing metrics

A team compared two cache policies under the same replay of 100,000 reads. The p99 latency budget is 100 ms.

**Weak** — “Both options have pros and cons. The second policy gets more hits, so it may be better.”

**Useful** — Keep the 5-minute TTL. It meets the latency budget on this replay.

| TTL | Hit rate | Read p99 |
|---|---:|---:|
| 5 min | 91% | 78 ms |
| 30 min | 95% | 124 ms |

Production peak traffic was absent from the replay. The rollout still needs a peak-load check.

## When order carries the answer

An export service issues a download URL once a background worker has stored the result. The contract makes the database status authoritative.

**Weak** — “The API, worker, database, and object store coordinate the export.”

**Useful** — The client can retrieve the URL after the worker commits the ready status.

```mermaid
sequenceDiagram
    participant C as Client
    participant A as Export API
    participant D as Status DB
    participant W as Export worker
    participant S as Object store
    W->>S: Write export
    S-->>W: Confirm write
    W->>D: Commit ready status and object key
    C->>A: Request download
    A->>D: Read status and key
    D-->>A: Ready and key
    A-->>C: Signed URL
```

If the status commit fails after storage succeeds, the export stays unavailable until recovery records the existing object.

## A diagnosis with incomplete evidence

Input from a synthetic incident log, `pool.log:18`, reads `acquire timeout`. At that instant all 20 connections were checked out. Query latency and transaction age were unavailable.

**Weak** — “Slow queries exhausted the pool. Increase its size.”

**Useful** — Pool acquisition timed out while all 20 connections were checked out (`pool.log:18`). Long transactions and a burst of concurrent requests both fit the observation. Compare connection hold times with concurrent request counts during the next spike before choosing a fix.

## A follow-up that changes the design

Earlier agreement: keep the v1 response shape and the 200 ms deadline. New request: include a cache lookup that can take 80 ms. Returning stale data is acceptable.

**Weak** — “Add 80 ms to the timeout and return a cache status field.”

**Useful** — Charge the lookup against the existing 200 ms deadline and serve a stale value when its allotted time expires. Keep cache freshness in internal telemetry so v1 clients keep the same response shape.

## A question that fits on one line

“Does Python's `list.sort()` return the sorted list?”

**Useful** — `list.sort()` sorts the list in place and returns `None`.
