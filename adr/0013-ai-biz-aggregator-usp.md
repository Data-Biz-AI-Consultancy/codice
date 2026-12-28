# ADR 0013: AI Biz is the AI-native aggregator for business functions; Messages client joins Comms

- Status: Accepted
- Date: 2026-12-28
- Related: [RFC 0004](../rfc/0004-ai-biz-aggregator-usp.md), [RFC 0003](../rfc/0003-ai-biz-product-structure.md), [RFC 0002](../rfc/0002-ai-biz-workspace.md), [ADR 0008](0008-ai-biz-workspace-product.md), [ADR 0012](0012-ai-biz-product-structure.md), [OD-12](../docs/open-decisions.md), [OD-13](../docs/open-decisions.md)

## Context

[ADR 0008](0008-ai-biz-workspace-product.md) locked AI Biz as a workspace Product with domain abstractions. [ADR 0012](0012-ai-biz-product-structure.md) grouped the operator-facing map. The published USP was one workspace where callers talk to those abstractions.

The owner clarified the product value. AI Biz is the aggregator for all business functions. Email client, DM clients, and calendars are part of that aggregator. Docs and Tasks also integrate named tools such as Notion, Confluence, Linear, and JIRA. Abstractions stay critical: callers talk to the function, and named tools stay adapters.

[OD-13](../docs/open-decisions.md) asked whether Messages / DM join Comms. An aggregator that includes DMs needs Messages on the Comms map. A Comms client needs an operator UI.

## Decision

- The USP is: AI Biz is the AI-native aggregator for all business functions. A human operator is the ICP. Agents help. The moat is having those functions in one place. Buffer aggregates social networks for publishing. Metapack aggregates carriers for logistics. AI Biz aggregates mail, DMs, calendars, docs, tasks, CRM, marketing, and data.
- Abstractions stay critical. Callers talk to Mail client, Messages client, Calendar client, Docs, Tasks, Newsletters, Content, CRM, and Data. Named tools stay adapters. Groups stay the operator-facing map.
- Messages client joins Comms. [OD-13](../docs/open-decisions.md) is closed. Comms holds Mail client, Calendar client, and Messages client. Calendar client covers scheduled meetings as calendar events. The Calendar and Messages abstractions are named Calendar client and Messages client for now.
- Messages client adapter inventory stays later, including which IM networks come first. WhatsApp, Telegram, Slack, and similar networks sit behind the Messages client abstraction when adapters land.
- Docs adapter inventory stays later. Notion, Confluence, and similar tools sit behind the Docs abstraction when adapters land.
- Tasks adapter inventory stays later. Linear, JIRA, and similar tools sit behind the Tasks abstraction when adapters land.
- Comms requires an operator UI for Mail client, Calendar client, and Messages client. HTTP/OpenAPI and MCP stay required. Other groups stay headless-first. A UI stays optional on those other groups.
- v1 abstractions stay Mail client, Calendar client, CRM, Data, and Marketing Content. Delivery order stays: Newsletters through InShort on NEXT. Mail client, Calendar client, Messages client, CRM, Data, Marketing Content, Docs, Tasks, Finance, and HR wait in LATER.
- [OD-12](../docs/open-decisions.md) stays open.

## Consequences

- [ADR 0008](0008-ai-biz-workspace-product.md) and [ADR 0012](0012-ai-biz-product-structure.md) are amended: Messages client joins Comms, the USP is aggregation through abstractions, and Comms requires an operator UI.
- Living codice docs record the USP, the Messages client close, and the Comms UI rule.
- AI Biz source-tree and product docs follow this USP. Runtime implementation of LATER blocks still waits for the owner.
- Messages client, Docs, and Tasks adapter inventory remains later product work.
