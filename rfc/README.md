# RFCs

RFCs are proposed changes to the Data Biz code: architecture, contracts, repo classes, or deploy ownership.

| Kind | Meaning |
|---|---|
| RFC | A proposal, still open for argument |
| ADR | A decision that has been accepted |

## Flow

1. Open an RFC in this directory.
2. Discuss it in a pull request.
3. If accepted, add or update an ADR and the affected docs.
4. If rejected, close the RFC and leave the current ADRs unchanged.

Accepted decisions move to [`adr/`](../adr/). [ADR 0006](../adr/0006-nexus-operator-monolith.md) records that Regia is the private operator monolith. [ADR 0007](../adr/0007-regia-operator-monolith-name.md) records the name and the GitHub slug `Regia`. [ADR 0008](../adr/0008-ai-biz-workspace-product.md) records AI Biz as a workspace Product. [ADR 0009](../adr/0009-ai-biz-github-slug.md) records the GitHub slug `ai-biz`. [ADR 0010](../adr/0010-inshort-publish-and-regia-host.md) records that InShort is a publish-only product and that Regia hosts the instance. [ADR 0011](../adr/0011-cge-to-ai-biz-marketing.md) records that the public CGE product surface is AI Biz Marketing and that private CGE runtime stays in Regia. [ADR 0012](../adr/0012-ai-biz-product-structure.md) records the AI Biz product structure: Comms, Tasks & Project Management, Marketing, CRM, and Data & Analytics. [ADR 0013](../adr/0013-ai-biz-aggregator-usp.md) records the aggregator USP and that Messages client joins Comms. [ADR 0014](../adr/0014-opencloud-cloud-drive.md) records OpenCloud as the Cloud Drive and leaves document solutions later. [ADR 0015](../adr/0015-openpencil-diagram-boards.md) records OpenPencil as the diagram and whiteboard tool. [ADR 0016](../adr/0016-openpencil-regia-host.md) records that Regia hosts it on the Hetzner CX33 box. [ADR 0017](../adr/0017-n8n-public-hostname.md) records that the live n8n hostname is `n8n.databizaitech.com`.

## RFC index

| RFC | Title | Status |
|---|---|---|
| [0001](0001-nexus-rename-regia.md) | Name the operator monolith Regia | Accepted |
| [0002](0002-ai-biz-workspace.md) | Propose the AI-first workspace product AI Biz | Accepted |
| [0003](0003-ai-biz-product-structure.md) | Group the AI Biz workspace map | Accepted |
| [0004](0004-ai-biz-aggregator-usp.md) | Make AI Biz the AI-native aggregator for business functions | Accepted |
| [0005](0005-opencloud-cloud-drive.md) | Treat OpenCloud as the Cloud Drive | Accepted |
| [0006](0006-inshort-horizon-reference.md) | Record Horizon as an InShort reference | Proposed |
| [0007](0007-ai-biz-tasks-linear-plane.md) | Pull Linear tickets through the Tasks API and keep Plane as a reference | Proposed |
| [0008](0008-openpencil-diagram-boards.md) | Treat OpenPencil as the diagram and whiteboard tool | Accepted |
