# RFC 0003: Group the AI Biz workspace map

- Status: Accepted
- Date: 2026-12-28
- Accepted: 2026-12-28
- Amended: 2026-12-28; 2026-12-28 by [RFC 0004](0004-ai-biz-aggregator-usp.md)
- Related: [RFC 0002](0002-ai-biz-workspace.md), [RFC 0004](0004-ai-biz-aggregator-usp.md), [ADR 0008](../adr/0008-ai-biz-workspace-product.md), [ADR 0009](../adr/0009-ai-biz-github-slug.md), [ADR 0010](../adr/0010-inshort-publish-and-regia-host.md), [ADR 0011](../adr/0011-cge-to-ai-biz-marketing.md), [ADR 0012](../adr/0012-ai-biz-product-structure.md), [ADR 0013](../adr/0013-ai-biz-aggregator-usp.md), [OD-3](../docs/open-decisions.md), [OD-12](../docs/open-decisions.md), [OD-14](../docs/open-decisions.md)

## Summary

Propose a product structure for AI Biz that groups the workspace into **Comms**, **Tasks & Project Management**, **Marketing**, **CRM**, and **Data & Analytics**. Domain abstractions stay the product model. Groups are the operator-facing map. Adapters still sit behind abstractions.

## Context

[RFC 0002](0002-ai-biz-workspace.md) and [ADR 0008](../adr/0008-ai-biz-workspace-product.md) locked a flat v1 map: Mail, Calendar, CRM, Data, and Marketing. Later blocks were Tasks, Docs, Messages, Finance, and HR. Digest with InShort stayed an unlocked source-tree placeholder. MeetingMinds stayed an older satellite product.

The owner wants the product to read as a business day: communications, project work, marketing, client records, and data. MeetingMinds is a meeting extension for speech-to-text and LLM summaries. It is not a Meetings product. Docs and Tasks belong together as Notion-like and Linear/JIRA-like blocks.

## Proposal

If this RFC is accepted:

1. Keep abstractions first. Callers still talk to Mail client, Calendar, Newsletters, Content, CRM, Data, Docs, Tasks, and Messages. Groups do not replace those abstractions.
2. Record this operator-facing map:
   - **Comms:** Mail client and Calendar. Messages stay to be confirmed. Mail client studies OpenWren for the UI and Godwit for AI-native mail. Calendar takes DayOtter as the calendar-client inspiration.
   - **Tasks & Project Management:** Docs as a Notion-like block, and Tasks as a Linear/JIRA-like block. Inspiration: Plane and Glideship. Docs reference: Baalda, with AppFlowy and AFFiNE.
   - **Marketing:** Newsletters through InShort, and Content through CGE with Buffer behind CGE.
   - **CRM:** CDB centralizes client info. Whether Comms writes Leads stays open.
   - **Data & Analytics:** DAPP. Its own category.
3. Keep v1 abstractions as Mail client, Calendar, CRM, Data, and Marketing Content. The Mail abstraction is named Mail client for now. Put Newsletters through InShort on NEXT. Docs, Tasks, Messages, and the other remaining runtime work wait in LATER.
4. Keep InShort, CDB, and DAPP as satellite products. MeetingMinds stays a satellite and, at most, a Google Meet extension. Do not absorb those repos.
5. After acceptance, add [ADR 0012](../adr/0012-ai-biz-product-structure.md) and update the living docs.

## Out of scope

- [OD-3](../docs/open-decisions.md) default OSS license
- Implementing Newsletters, Docs, Tasks, or Messages runtime
- Absorbing MeetingMinds, InShort, CDB, or DAPP
- Closing Messages confirmation or Comms-to-Leads in this RFC

## Acceptance

Accepted on 2026-12-28. See [ADR 0012](../adr/0012-ai-biz-product-structure.md). Amended the same day after the owner rejected MeetingMinds as a Meetings product and asked for Tasks & Project Management plus a separate Data & Analytics category. Amended again the same day: Newsletters through InShort are NEXT, and the other planned runtime work waits in LATER. The Mail abstraction is named Mail client for now. [RFC 0004](0004-ai-biz-aggregator-usp.md) and [ADR 0013](../adr/0013-ai-biz-aggregator-usp.md) later recorded the aggregator USP, closed Messages client into Comms, and required an operator UI on Comms. The Calendar and Messages abstractions are named Calendar client and Messages client for now.
