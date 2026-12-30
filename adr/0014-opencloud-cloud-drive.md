# ADR 0014: OpenCloud is the Cloud Drive; document solutions stay later

- Status: Accepted
- Date: 2026-12-30
- Related: [RFC 0005](../rfc/0005-opencloud-cloud-drive.md), [ADR 0008](0008-ai-biz-workspace-product.md), [ADR 0012](0012-ai-biz-product-structure.md), [OD-15](../docs/open-decisions.md), [OD-16](../docs/open-decisions.md)

## Context

Data Biz wants a Cloud Drive whose files stay files. Golden working formats start with Markdown, TXT, and CSV. Rich office files, when they appear, should stay ODT, ODS, and ODP. Parquet and Iceberg stay DAPP lake formats.

Collaboration tools that store documents in a database or encrypted pad were too hard to take with you. Nextcloud was the closest full suite and too bulky; forking a Mini Nextcloud would add ongoing maintenance. Seafile remains a strong Drive, with server-side Git-like block storage. OpenCloud stores a normal folder tree and keeps Markdown as `.md`.

The owner narrowed the decision: treat OpenCloud as the Cloud Drive, and worry about document solutions later.

## Decision

- [OpenCloud](https://github.com/opencloud-eu/opencloud) is the Data Biz Cloud Drive.
- OpenCloud is an external Drive runtime. It is not a Data Biz product, node, or util, and it is not added to [repo classification](../docs/repo-classification.md).
- Files on the Drive stay files. Markdown stays `.md`. TXT and CSV stay first-class. ODT, ODS, and ODP stay the intended rich office formats when that later work starts. Parquet and Iceberg stay DAPP lake formats.
- Document and office editor solutions stay later. [OD-16](../docs/open-decisions.md) holds that choice. OpenCloud built-in text, Markdown, or office apps do not lock the editor.
- Nextcloud All-in-One stays an AI Biz packaging study. Data Biz does not fork Nextcloud. Nextcloud is not the Cloud Drive.
- The AI Biz product map stays Comms, Tasks & Project Management, Marketing, CRM, and Data & Analytics. See [ADR 0012](0012-ai-biz-product-structure.md). Docs stay the later Notion-like block. This ADR does not add a Drive abstraction to AI Biz.
- LM-Artifacts stays an API/MCP-first artifact drive. It is not the Cloud Drive.
- OpenCloud host, deploy ownership, and runtime pin stay open as [OD-15](../docs/open-decisions.md). This ADR does not deploy OpenCloud.

## Consequences

- Drive work can point at OpenCloud without choosing an editor, host, or AI Biz Drive block.
- AI Biz Docs work stays LATER and stays behind the Docs abstraction.
- A later RFC is required to choose the document editor, to place OpenCloud on a host, or to add Drive to the AI Biz map.
- Backups and restore, when OpenCloud is deployed, must keep the file tree and the metadata OpenCloud stores beside those files.

## Status of related docs

[RFC 0005](../rfc/0005-opencloud-cloud-drive.md) is accepted. Living docs: [target architecture](../docs/target-architecture.md) and [open decisions](../docs/open-decisions.md). Product copy lives in [ai-biz](https://github.com/Data-Biz-AI-Consultancy/ai-biz).
