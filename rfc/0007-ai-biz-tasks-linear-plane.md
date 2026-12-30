# RFC 0007: Pull Linear tickets through the Tasks API and keep Plane as a reference

- Status: Proposed
- Date: 2026-12-30
- Related: [RFC 0003](0003-ai-biz-product-structure.md), [RFC 0004](0004-ai-biz-aggregator-usp.md), [ADR 0008](../adr/0008-ai-biz-workspace-product.md), [ADR 0012](../adr/0012-ai-biz-product-structure.md), [ADR 0013](../adr/0013-ai-biz-aggregator-usp.md), [OD-3](../docs/open-decisions.md), [OD-18](../docs/open-decisions.md)

## Summary

Propose that AI Biz Tasks treats Linear API ticket pull as the first adapter when Tasks lands. After a local run of Plane Community Edition on 2026-12-30, the owner said the Linear importer is not available on that edition. [Plane](https://github.com/makeplane/plane) stays a project-management reference. Later borrowing of Plane code or UI stays open. This RFC does not accept a Plane fork, a Plane runtime, or Tasks implementation.

## Context

[ADR 0012](../adr/0012-ai-biz-product-structure.md) locked Tasks as the Linear/JIRA-like block under Tasks & Project Management. [ADR 0013](../adr/0013-ai-biz-aggregator-usp.md) kept Linear, JIRA, and similar tools as adapters behind the Tasks abstraction. Delivery order still puts Newsletters through InShort on NEXT. Tasks wait in LATER.

A 2026-12-30 local evaluation ran Plane Community Edition v1.5.3. Community Edition exposes OpenAI-backed AI settings. Plane documents the Linear importer for Plane Cloud and self-hosted Commercial Edition. That importer is absent from the Community stack. The owner then said the important AI Biz work is Linear integration through the API so Tasks can pull tickets, and that later work may borrow selected Plane code and UI elements.

Locked constraints stay in force while this RFC is open:

- Callers talk to the Tasks abstraction. HTTP/OpenAPI and MCP stay the required surfaces.
- Linear stays an adapter. Linear does not become the product model.
- AI Biz does not absorb Plane, and does not run Plane as the Tasks product.
- Plane is AGPL-3.0. Any later code or UI borrow needs a license review. [OD-3](../docs/open-decisions.md) stays open.
- Tasks runtime stays LATER until the owner asks.

## Proposal

If this RFC is accepted as a direction record:

1. Record Linear as the first Tasks adapter. The adapter talks to the Linear API and pulls tickets into the Tasks model.
2. Keep JIRA and other trackers as later adapter candidates behind the same abstraction.
3. Keep [Plane](https://github.com/makeplane/plane) as the project-management reference for work items, cycles, modules, views, and pages. Keep Glideship as the AI-native project-management inspiration.
4. Open [OD-18](../docs/open-decisions.md) for later use of Plane:
   - keep a greenfield Tasks implementation and borrow Plane patterns
   - vendor selected Plane code or UI elements into AI Biz
   - fork Plane and rebuild the Tasks contract on that fork
5. Keep Tasks on LATER. This RFC does not start Tasks runtime, Linear credentials, or a Plane deploy.
6. Keep Plane out of Regia, AI Biz, and codice as a Data Biz runtime. A later accepted borrow still lives in the AI Biz product repo.

## Out of scope

- Implementing Tasks, a Linear adapter, or a Plane UI
- Accepting a Plane fork or vendoring Plane code in this RFC
- Moving Tasks from LATER to NEXT
- Deploying Plane
- Closing [OD-3](../docs/open-decisions.md)
- Changing the v1 abstraction lock: Mail client, Calendar client, CRM, Data, and Marketing Content

## Acceptance

This RFC stays proposed until the owner accepts or rejects it. Acceptance of the direction record does not close [OD-18](../docs/open-decisions.md). A later ADR records how Tasks uses Linear and whether AI Biz borrows Plane.
