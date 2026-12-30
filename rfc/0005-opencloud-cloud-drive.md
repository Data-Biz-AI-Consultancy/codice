# RFC 0005: Treat OpenCloud as the Cloud Drive

- Status: Accepted
- Date: 2026-12-30
- Accepted: 2026-12-30
- Related: [ADR 0008](../adr/0008-ai-biz-workspace-product.md), [ADR 0012](../adr/0012-ai-biz-product-structure.md), [ADR 0014](../adr/0014-opencloud-cloud-drive.md), [OD-15](../docs/open-decisions.md), [OD-16](../docs/open-decisions.md)

## Summary

Propose that [OpenCloud](https://github.com/opencloud-eu/opencloud) is the Data Biz Cloud Drive. Document and office editor solutions stay later. Nextcloud All-in-One stays a packaging study.

## Context

The owner wants a Google Workspace alternative that treats open file formats as first-class citizens. Golden files start with Markdown, TXT, and CSV, then ODT, ODS, and ODP. Parquet and Iceberg stay a data-lake topic in DAPP.

Evaluated collaboration and drive tools had split gaps:

- CryptPad, Etherpad, HedgeDoc, and similar pad editors keep documents in a database or encrypted pad store, so files are not portable enough.
- Nextcloud Files stores real files and Nextcloud Text keeps Markdown as `.md`. The stack is bulky for a solo-founder or SME Drive. A Mini Nextcloud fork was considered and rejected as extra maintenance.
- Seafile is a strong Drive. Server-side storage is Git-like blocks and commits, so recovery goes through clients, `seaf-fuse`, or `seaf-fsck --export`.
- OpenCloud keeps files as a normal folder tree, stores metadata beside those files, and can keep Markdown as `.md`. Built-in text editing and office apps exist, and they are outside this Drive decision.

AI Biz stays the AI-native aggregator for business functions. Docs stays the later Notion-like block on the Tasks & Project Management map. LM-Artifacts stays an API/MCP-first artifact drive. Neither replaces a Cloud Drive.

## Proposal

If this RFC is accepted:

1. Record OpenCloud as the Cloud Drive for Data Biz. See [OpenCloud](https://github.com/opencloud-eu/opencloud).
2. Treat OpenCloud as an external Drive runtime. It is not a Data Biz product repo, node, or util.
3. Keep document and office editor solutions later. OpenCloud text, Markdown, or office apps do not lock that later choice.
4. Keep Nextcloud All-in-One as an AI Biz packaging study. Do not fork Nextcloud.
5. Keep the AI Biz product map unchanged: Comms, Tasks & Project Management, Marketing, CRM, and Data & Analytics. Docs stay LATER.
6. Open [OD-15](../docs/open-decisions.md) for OpenCloud host, deploy ownership, and runtime pin.
7. Open [OD-16](../docs/open-decisions.md) for the document and office editor solution.
8. After acceptance, add [ADR 0014](../adr/0014-opencloud-cloud-drive.md) and update the living docs.

## Out of scope

- Deploying OpenCloud
- Choosing a host, reverse proxy, or backup plan for OpenCloud
- Adding a Drive block to the AI Biz product map
- Choosing the Docs editor, office suite, or collaboration editor
- Changing DAPP lake formats
- Closing [OD-3](../docs/open-decisions.md), [OD-4](../docs/open-decisions.md), [OD-10](../docs/open-decisions.md), or [OD-12](../docs/open-decisions.md)

## Acceptance

Accepted on 2026-12-30. See [ADR 0014](../adr/0014-opencloud-cloud-drive.md).
