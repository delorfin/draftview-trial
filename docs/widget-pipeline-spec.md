# Widget Processing Pipeline — Spec

**Status:** Draft · **Owner:** Example Person · **Last updated:** 2026-06-07

## Summary

The widget pipeline ingests raw widget files from vendors, normalizes them, and routes them to the
correct processing queue. This spec covers the v2 redesign: replacing the polling-based intake with
an event-driven flow.

## Goals

1. Reduce intake latency from ~15 min (polling) to under 10 seconds
2. Support **multi-vendor** intake without per-vendor configuration
3. Keep processing costs flat while volume grows ~3× this year

### Non-goals

- Real-time streaming (batch within 30s windows is acceptable)
- Vendor-side validation — we accept what arrives and quarantine internally

## Architecture

```mermaid
flowchart LR
    V[Vendor Upload] --> E[Event Bridge]
    E --> N[Normalizer]
    N -->|valid| Q[Processing Queue]
    N -->|invalid| X[Quarantine]
    Q --> W1[Worker Pool]
    X --> R[Review UI]
    R -->|resolved| Q
```

The normalizer applies these rules in order:

- **Format detection** — magic bytes first, extension fallback
  - PDF, PNG, JPEG handled natively
  - Everything else → quarantine with `unsupported-format` reason
- **Deduplication** — content hash against the registry
  - Exact match → skip, log `duplicate`
  - Near-match (>95% similarity) → flag for review, do not skip
- **Metadata extraction** — vendor, date, batch id from the envelope

## Queue sizing

| Queue        | Current depth | Target p95 wait | Worker count |
| :----------- | ------------: | :-------------- | :----------- |
| `intake`     |         ~2400 | 30 s            | 4            |
| `processing` |          ~800 | 2 min           | 20           |
| `quarantine` |          ~150 | manual          | —            |

## Rollout plan

```ts
// Feature flag controls the cutover per vendor
const intakeMode = flags.eventIntake.enabledFor(vendor.id) ? "event" : "poll"
```

1. Week 1 — shadow mode: events flow but polling stays authoritative
2. Week 2 — cut over two low-volume vendors
3. Week 3 — cut over remaining vendors
4. Week 4 — delete polling code and its config

**Decision:** polling path is deleted at cutover, no fallback period. The shadow week is the
safety net; keeping dead code "just in case" violates our deletion-first principle.

## Risks

- [ ] Event delivery is at-least-once — dedup must be airtight before cutover
- [ ] Quarantine review UI has no pagination yet; 10× volume could make it unusable
- [x] ~~Vendor C sends malformed envelopes~~ — fixed upstream 2026-05-20
