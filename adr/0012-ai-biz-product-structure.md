# ADR 0012: AI Biz product structure is Comms, Tasks and Project Management, Marketing, CRM, and Data and Analytics

- Status: Accepted
- Date: 2026-12-28
- Amended: 2026-12-28; 2026-12-28 by [ADR 0013](0013-ai-biz-aggregator-usp.md)
- Related: [RFC 0003](../rfc/0003-ai-biz-product-structure.md), [RFC 0002](../rfc/0002-ai-biz-workspace.md), [RFC 0004](../rfc/0004-ai-biz-aggregator-usp.md), [ADR 0008](0008-ai-biz-workspace-product.md), [ADR 0009](0009-ai-biz-github-slug.md), [ADR 0010](0010-inshort-publish-and-regia-host.md), [ADR 0011](0011-cge-to-ai-biz-marketing.md), [ADR 0013](0013-ai-biz-aggregator-usp.md), [OD-3](../docs/open-decisions.md), [OD-12](../docs/open-decisions.md), [OD-14](../docs/open-decisions.md)

## Context

[ADR 0008](0008-ai-biz-workspace-product.md) locked AI Biz as a workspace Product with a flat v1 map: Mail, Calendar, CRM, Marketing, and Data. Later blocks were Tasks, Docs, Messages, Finance, and HR. Digest stayed unlocked in the AI Biz source tree. MeetingMinds stayed an older UI-first satellite.

The owner asked for a product structure that matches the working day. Newsletters through InShort sit under Marketing. Data and Analytics stays its own category. MeetingMinds can do speech-to-text and LLM summaries. It is a meeting extension, at most of Google Meet. It is not a Meetings product. Docs therefore moves with Tasks into a full Notion-like and Linear/JIRA-like category.

## Decision

- AI Biz keeps domain abstractions as the product model. HTTP/OpenAPI and MCP talk to the abstraction. Groups are the operator-facing map.
- The product structure is:
  - **Comms:** Mail client, Calendar client, and Messages client. Calendar client covers scheduled meetings as calendar events. [ADR 0013](0013-ai-biz-aggregator-usp.md) closed [OD-13](../docs/open-decisions.md): Messages client joins Comms.
  - **Tasks & Project Management:** Docs, a Notion-like documentation block, and Tasks, a Linear/JIRA-like project-management block.
  - **Marketing:** Newsletters, with InShort as the first adapter, and Content, with CGE as the middle layer and Buffer as the first channel behind CGE. [ADR 0011](0011-cge-to-ai-biz-marketing.md) still governs the CGE split.
  - **CRM:** CDB centralizes client info. Whether Comms writes Leads into CRM stays [OD-12](../docs/open-decisions.md).
  - **Data & Analytics:** DAPP. This stays its own category.
- v1 abstractions stay Mail client, Calendar client, CRM, Data, and Marketing Content. The Mail abstraction is named Mail client for now. The Calendar abstraction is named Calendar client for now. The Messages abstraction is named Messages client for now. Delivery order puts Newsletters through InShort on NEXT. Mail client, Calendar client, CRM, Data, Marketing Content, Docs, Tasks, Messages client, Finance, and HR wait in LATER.
- MeetingMinds stays a satellite product. AI Biz does not treat it as a Meetings abstraction or a first Meetings adapter. At most it is a Google Meet extension for speech-to-text and text summary.
- InShort, CDB, and DAPP stay satellite products in their own repos. AI Biz does not absorb those repos.
- InShort stays the newsletter satellite. Newsletters sit on the Marketing map. Runtime for Newsletters is NEXT.
- Finance and HR stay later blocks outside this grouping until a later map.
- Mail client studies [OpenWren](https://github.com/VinceGHER/openwren) for the UI and [Godwit](https://github.com/godwit-email/godwit) for AI-native mail features. Comms requires an operator UI. See [ADR 0013](0013-ai-biz-aggregator-usp.md).
- Tasks & Project Management takes inspiration from [Plane](https://github.com/makeplane/plane) and [Glideship](https://github.com/mickyarun/glideship).
- Docs takes [Baalda](https://github.com/naveedharri/baalda) as the Notion-alternative reference, with [AppFlowy](https://github.com/AppFlowy-IO/AppFlowy) and [AFFiNE](https://github.com/toeverything/AFFiNE) as further references.
- Calendar client takes [DayOtter](https://github.com/Dayotter/dayotter) as the calendar-client inspiration.

## Consequences

- [ADR 0008](0008-ai-biz-workspace-product.md) is amended: the v1 abstractions stay, and the operator-facing map is now Comms, Tasks & Project Management, Marketing, CRM, and Data & Analytics.
- Living codice docs record the grouped map and keep Digest as Newsletters under Marketing.
- AI Biz source-tree and product docs follow this map. Runtime implementation of LATER blocks still waits for the owner.
- Open questions stay in [OD-12](../docs/open-decisions.md). [OD-13](../docs/open-decisions.md) is closed: Messages client joins Comms. See [ADR 0013](0013-ai-biz-aggregator-usp.md). [OD-14](../docs/open-decisions.md) is closed: Office is replaced by Tasks & Project Management.
