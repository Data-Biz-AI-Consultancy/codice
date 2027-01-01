# Open decisions

These items were left TBD on 2026-12-23. Do not treat a guess in another repo as the decision.

| ID | Decision | Options / notes |
|---|---|---|
| OD-1 | Den repo name | `Den` or `The-Den` |
| OD-3 | Default OSS license | TBD. Org default stays open. The `ai-biz` repository is already public and still needs a LICENSE. InShort license is MIT and does not close this default. See [ADR 0010](../adr/0010-inshort-publish-and-regia-host.md) |
| OD-4 | Hosted DAPP placement | Hetzner also runs DAPP, or DAPP lives only on Den |
| OD-5 | `skills` visibility | Private at first, or public for non-secret operator skills |
| OD-6 | OSS timing for current private products | Deferred for remaining current private products. InShort MIT license is decided. The InShort GitHub visibility flip is a later operator step. See [ADR 0010](../adr/0010-inshort-publish-and-regia-host.md) |
| OD-10 | Proton Mail Bridge placement for the Hetzner AI Biz instance | Sidecar on the Hetzner host, or a private tunnel to a Bridge that stays on loopback |
| OD-12 | Whether AI Biz Comms writes CRM Leads | Mail client already may write contacts, companies, and activities. Leads from Comms stay undecided |
| OD-15 | OpenCloud host, deploy ownership, and runtime pin | Cloud Drive is OpenCloud. See [ADR 0014](../adr/0014-opencloud-cloud-drive.md). Host, controller, reverse proxy, backup, and image or source pin stay undecided |
| OD-16 | Document and office editor solution | Deferred. OpenCloud is the Cloud Drive. Docs stay the later AI Biz Notion-like block. The editor, office suite, and live-collab tool stay undecided. See [ADR 0014](../adr/0014-opencloud-cloud-drive.md) |
| OD-17 | Later InShort use of Horizon | Open. [Horizon](https://github.com/Thysrael/Horizon) is a reference. The 2026-12-30 evaluation prefers the current InShort agent-first queue. Options if later work expands scope: keep the current InShort codebase and borrow Horizon patterns; fork Horizon and rebuild the InShort contract on that fork; or vendor selected Horizon pipeline stages into InShort. Current schema, API, and GHCR contract stay until this closes. See [RFC 0006](../rfc/0006-inshort-horizon-reference.md) and [ADR 0010](../adr/0010-inshort-publish-and-regia-host.md) |
| OD-18 | Later AI Biz Tasks use of Plane | Open. Linear API ticket pull is the proposed first Tasks adapter. [Plane](https://github.com/makeplane/plane) stays a project-management reference. Options if later work expands scope: keep a greenfield Tasks implementation and borrow Plane patterns; vendor selected Plane code or UI elements into AI Biz; or fork Plane and rebuild the Tasks contract on that fork. Plane is AGPL-3.0, so a code or UI borrow needs a license review. Tasks stay LATER until this closes or the owner asks. See [RFC 0007](../rfc/0007-ai-biz-tasks-linear-plane.md) and [ADR 0012](../adr/0012-ai-biz-product-structure.md) |

## Closed

| ID | Decision | Resolution |
|---|---|---|
| OD-2 | Operator monolith rename target | Closed: the node is named **Regia**. GitHub slug `Regia`. Runtime `jager_*` names stay until a later production cutover. The live n8n hostname is `n8n.databizaitech.com`. See [ADR 0007](../adr/0007-regia-operator-monolith-name.md) and [ADR 0017](../adr/0017-n8n-public-hostname.md). |
| OD-7 | `codice` visibility | Closed: `codice` is public. It documents hosts, runners, and deploy ownership by design. See [ADR 0005](../adr/0005-codice-repo.md). |
| OD-8 | CGE placement | Closed: the public CGE product surface is AI Biz Marketing; private CGE runtime stays in Regia. Buffer stays a channel adapter behind CGE. See [ADR 0011](../adr/0011-cge-to-ai-biz-marketing.md). |
| OD-9 | AI Biz GitHub slug | Closed: the product name is **AI Biz**. GitHub slug `ai-biz`. Repository [Data-Biz-AI-Consultancy/ai-biz](https://github.com/Data-Biz-AI-Consultancy/ai-biz). See [ADR 0009](../adr/0009-ai-biz-github-slug.md). |
| OD-11 | InShort OSS license | Closed: InShort is MIT. Org-wide default remains [OD-3](open-decisions.md). GitHub visibility flip is a later operator step. See [ADR 0010](../adr/0010-inshort-publish-and-regia-host.md). |
| OD-13 | Whether Messages / DM join Comms | Closed: Messages client joins Comms. Adapter inventory stays later, including which IM networks come first. See [ADR 0013](../adr/0013-ai-biz-aggregator-usp.md). |
| OD-14 | Office scope beyond Docs | Closed: Office is replaced by Tasks & Project Management. Docs is the Notion-like block. Tasks is the Linear/JIRA-like block. See [ADR 0012](../adr/0012-ai-biz-product-structure.md). |
| OD-19 | OpenPencil hostname, reverse proxy, image pin, backup, and remaining deploy contract | Closed: Regia hosts OpenPencil on the Hetzner CX33 Fedora box. Caddy fronts `openpencil.databizaitech.com` and `openpencil-s3.databizaitech.com`. The Cloud image pin is `0.19.0`. Back up PostgreSQL and the SeaweedFS volume together. See [ADR 0016](../adr/0016-openpencil-regia-host.md). |

When an open decision is closed, add an ADR and update this table.
