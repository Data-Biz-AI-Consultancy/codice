# RFC 0006: Study Horizon as a candidate base for InShort

- Status: Proposed
- Date: 2026-12-30
- Related: [ADR 0003](../adr/0003-product-image-contract.md), [ADR 0006](../adr/0006-nexus-operator-monolith.md), [ADR 0010](../adr/0010-inshort-publish-and-regia-host.md), [OD-17](../docs/open-decisions.md)

## Summary

Propose that [Horizon](https://github.com/Thysrael/Horizon) is the product-direction study for InShort. After a local run on 2026-12-30, the owner said Horizon does not work the way they like, and that it is good inspiration. The likely next step is to fork Horizon or use it as the base to build InShort on. This RFC records that study and leaves the implementation base open.

## Context

InShort today is an agent-first newsletter ingest product. One Postgres database is one tenant. Tables are `sources`, `articles`, and `api_keys`. Hermes agents and the HTTP CLI are the primary clients. The optional UI covers overview, triage, sources, and Integration. Ingest stores feed items. Preference triage and optional `ai_score` rank the queue. Ingest does not call an LLM. See [ADR 0010](../adr/0010-inshort-publish-and-regia-host.md).

Horizon is an MIT-licensed AI news radar. The maintained upstream is [Thysrael/Horizon](https://github.com/Thysrael/Horizon). A local evaluation used that upstream, not a stale mirror. Horizon is a scheduled CLI batch pipeline: fetch configured sources, merge duplicate URLs, score with an LLM, select a digest, enrich kept items, and write a Markdown briefing. Persistence is files under `data/`. There is no article store, preference queue, or agent HTTP API.

The owner reviewed that local briefing and said it does not work the way they like. Horizon remains good inspiration for multi-source collection, ranking, story merge, background, and briefing output. Current InShort is a persistent agent-first queue with triage. Whether InShort keeps that codebase or rebuilds on Horizon stays [OD-17](../docs/open-decisions.md).

Locked constraints stay in force while this RFC is open:

- InShort stays a satellite Product. Regia and AI Biz do not absorb it.
- InShort publishes GHCR images and does not deploy itself.
- One database remains one tenant.
- Callers keep talking to InShort over HTTP. AI Biz Newsletters stays an adapter over that product.

## Proposal

If this RFC is accepted as a study record:

1. Record Horizon as the InShort product-direction study. See [Thysrael/Horizon](https://github.com/Thysrael/Horizon).
2. Keep the current InShort runtime, schema, images, and [ADR 0010](../adr/0010-inshort-publish-and-regia-host.md) contract until [OD-17](../docs/open-decisions.md) closes.
3. Open [OD-17](../docs/open-decisions.md) for the InShort implementation base:
   - fork Horizon and rebuild the InShort product contract on that fork
   - use Horizon as the base and build InShort on top of it
   - keep the current InShort codebase and borrow Horizon patterns
   - vendor selected Horizon pipeline stages into InShort without a long-lived fork
4. Treat "Horizon as the base image" as a candidate starting codebase. Do not change the InShort GHCR image names or publish contract in this RFC.
5. Keep Horizon out of Regia, AI Biz, and codice as a Data Biz runtime. A later accepted base still lives in the InShort product repo.

## Out of scope

- Accepting a Horizon fork
- Changing InShort schema, API, UI, or GHCR images
- Adding Hacker News, Reddit, Telegram, or live ingest scoring to current InShort
- Deploying Horizon
- Absorbing InShort into AI Biz or Regia
- Closing [OD-3](../docs/open-decisions.md), [OD-4](../docs/open-decisions.md), [OD-6](../docs/open-decisions.md), [OD-15](../docs/open-decisions.md), or [OD-16](../docs/open-decisions.md)

## Acceptance

This RFC stays proposed until the owner accepts or rejects it. Acceptance of the study does not close [OD-17](../docs/open-decisions.md). A later ADR records the chosen InShort base.
