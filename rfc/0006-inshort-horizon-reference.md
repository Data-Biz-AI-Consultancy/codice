# RFC 0006: Record Horizon as an InShort reference

- Status: Proposed
- Date: 2026-12-30
- Related: [ADR 0003](../adr/0003-product-image-contract.md), [ADR 0006](../adr/0006-nexus-operator-monolith.md), [ADR 0010](../adr/0010-inshort-publish-and-regia-host.md), [OD-17](../docs/open-decisions.md)

## Summary

Propose that [Horizon](https://github.com/Thysrael/Horizon) is a reference for later InShort work. After a local run on 2026-12-30, the owner said Horizon does not work the way they want InShort to be. It remains a strong reference for multi-source collection, ranking, story merge, background, and briefing output. This RFC does not accept a Horizon fork or rebuild.

## Context

InShort today is an agent-first newsletter ingest product. One Postgres database is one tenant. Tables are `sources`, `articles`, and `api_keys`. Hermes agents and the HTTP CLI are the primary clients. The optional UI covers overview, triage, sources, and Integration. Ingest stores feed items. Preference triage and optional `ai_score` rank the queue. Ingest does not call an LLM. See [ADR 0010](../adr/0010-inshort-publish-and-regia-host.md).

Horizon is an MIT-licensed AI news radar. The maintained upstream is [Thysrael/Horizon](https://github.com/Thysrael/Horizon). A local evaluation used that upstream, not a stale mirror. Horizon is a scheduled CLI batch pipeline: fetch configured sources, merge duplicate URLs, score with an LLM, select a digest, enrich kept items, and write a Markdown briefing. Persistence is files under `data/`. There is no article store, preference queue, or agent HTTP API.

The owner reviewed that local briefing and a later architecture crawl. Horizon sketches a useful briefing loop. The preferred InShort workflow stays a persistent agent-first queue with triage. InShort keeps its own product contract. Later borrowing of Horizon patterns stays [OD-17](../docs/open-decisions.md).

Locked constraints stay in force while this RFC is open:

- InShort stays a satellite Product. Regia and AI Biz do not absorb it.
- InShort publishes GHCR images and does not deploy itself.
- One database remains one tenant.
- Callers keep talking to InShort over HTTP. AI Biz Newsletters stays an adapter over that product.

## Proposal

If this RFC is accepted as a reference record:

1. Record Horizon as an InShort reference. See [Thysrael/Horizon](https://github.com/Thysrael/Horizon).
2. Keep the current InShort runtime, schema, images, and [ADR 0010](../adr/0010-inshort-publish-and-regia-host.md) contract until [OD-17](../docs/open-decisions.md) closes.
3. Open [OD-17](../docs/open-decisions.md) for later use of Horizon:
   - keep the current InShort codebase and borrow Horizon patterns
   - fork Horizon and rebuild the InShort product contract on that fork
   - vendor selected Horizon pipeline stages into InShort without a long-lived fork
4. Treat Horizon as a reference codebase. Do not change the InShort GHCR image names or publish contract in this RFC.
5. Keep Horizon out of Regia, AI Biz, and codice as a Data Biz runtime. A later accepted borrow still lives in the InShort product repo.

## Out of scope

- Accepting a Horizon fork
- Changing InShort schema, API, UI, or GHCR images
- Adding Hacker News, Reddit, Telegram, or live ingest scoring to current InShort
- Deploying Horizon
- Absorbing InShort into AI Biz or Regia
- Closing [OD-3](../docs/open-decisions.md), [OD-4](../docs/open-decisions.md), [OD-6](../docs/open-decisions.md), [OD-15](../docs/open-decisions.md), or [OD-16](../docs/open-decisions.md)

## Acceptance

This RFC stays proposed until the owner accepts or rejects it. Acceptance of the reference record does not close [OD-17](../docs/open-decisions.md). A later ADR records how InShort uses Horizon.
