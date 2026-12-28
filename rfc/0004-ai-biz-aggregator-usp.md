# RFC 0004: Make AI Biz the AI-native aggregator for business functions

- Status: Accepted
- Date: 2026-12-28
- Accepted: 2026-12-28
- Related: [RFC 0002](0002-ai-biz-workspace.md), [RFC 0003](0003-ai-biz-product-structure.md), [ADR 0008](../adr/0008-ai-biz-workspace-product.md), [ADR 0012](../adr/0012-ai-biz-product-structure.md), [ADR 0013](../adr/0013-ai-biz-aggregator-usp.md), [OD-12](../docs/open-decisions.md), [OD-13](../docs/open-decisions.md)

## Summary

Propose that the AI Biz USP is the AI-native aggregator for all business functions. Abstractions stay critical. Mail client, Messages client, and Calendar client are part of that aggregator. Docs and Tasks also aggregate named tools such as Notion, Confluence, Linear, and JIRA. Messages client joins Comms. Comms requires an operator UI. Delivery order keeps Newsletters through InShort on NEXT.

## Context

[RFC 0002](0002-ai-biz-workspace.md) locked domain abstractions as the product thesis. [RFC 0003](0003-ai-biz-product-structure.md) grouped the workspace map. The published USP is one workspace talking to domain abstractions.

The owner now treats aggregation as the product value. Buffer aggregates social networks for publishing. Metapack aggregates carriers for logistics. AI Biz aggregates business functions: email, DMs, calendars, docs, tasks, CRM, marketing, and data. Callers still talk to abstractions. Named tools stay adapters.

[OD-13](../docs/open-decisions.md) left Messages to be confirmed. An aggregator that includes DMs needs Messages client in Comms. A client for mail, calendar, and DMs needs an operator UI. HTTP/OpenAPI and MCP stay required.

## Proposal

If this RFC is accepted:

1. Record the USP: AI Biz is the AI-native aggregator for all business functions. The moat is having those functions in one place. Abstractions stay the product model.
2. Keep callers talking to Mail client, Messages client, Calendar client, Docs, Tasks, Newsletters, Content, CRM, and Data. Named tools such as Gmail, WhatsApp, Telegram, Slack, Google Calendar, Notion, Confluence, Linear, and JIRA stay adapters.
3. Close [OD-13](../docs/open-decisions.md): Messages client joins Comms. Adapter inventory stays later, including which IM networks come first.
4. Require an operator UI on Comms. Other groups stay headless-first, with a UI optional. HTTP/OpenAPI and MCP stay required on every block.
5. Keep delivery order: Newsletters through InShort stay NEXT. Mail client, Calendar client, Messages client, and the other remaining runtime work stay in LATER.
6. After acceptance, add [ADR 0013](../adr/0013-ai-biz-aggregator-usp.md) and update the living docs.

## Out of scope

- [OD-3](../docs/open-decisions.md) default OSS license
- Implementing Newsletters, Comms, Docs, Tasks, or Messages runtime
- Choosing first Messages adapters
- Closing [OD-12](../docs/open-decisions.md) Comms-to-Leads
- Changing the v1 abstraction lock: Mail client, Calendar client, CRM, Data, and Marketing Content

## Acceptance

Accepted on 2026-12-28. See [ADR 0013](../adr/0013-ai-biz-aggregator-usp.md).
