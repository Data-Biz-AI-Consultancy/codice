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
| OD-17 | InShort implementation base | Open. [Horizon](https://github.com/Thysrael/Horizon) is the product-direction study. The 2026-12-30 evaluation found Horizon useful as inspiration; that run is a scheduled CLI digest, while InShort is a persistent agent-first queue. Likely options: fork Horizon and rebuild the InShort contract on that fork; use Horizon as the base and build InShort on top; keep the current InShort codebase and borrow Horizon patterns; or vendor selected Horizon pipeline stages. Current schema, API, and GHCR contract stay until this closes. See [RFC 0006](../rfc/0006-inshort-horizon-reference.md) and [ADR 0010](../adr/0010-inshort-publish-and-regia-host.md) |

## Closed

| ID | Decision | Resolution |
|---|---|---|
| OD-2 | Operator monolith rename target | Closed: the node is named **Regia**. GitHub slug `Regia`. Runtime `jager_*` names and hostname `nexus.databizaitech.com` stay until a later production cutover. See [ADR 0007](../adr/0007-regia-operator-monolith-name.md). |
| OD-7 | `codice` visibility | Closed: `codice` is public. It documents hosts, runners, and deploy ownership by design. See [ADR 0005](../adr/0005-codice-repo.md). |
| OD-8 | CGE placement | Closed: the public CGE product surface is AI Biz Marketing; private CGE runtime stays in Regia. Buffer stays a channel adapter behind CGE. See [ADR 0011](../adr/0011-cge-to-ai-biz-marketing.md). |
| OD-9 | AI Biz GitHub slug | Closed: the product name is **AI Biz**. GitHub slug `ai-biz`. Repository [Data-Biz-AI-Consultancy/ai-biz](https://github.com/Data-Biz-AI-Consultancy/ai-biz). See [ADR 0009](../adr/0009-ai-biz-github-slug.md). |
| OD-11 | InShort OSS license | Closed: InShort is MIT. Org-wide default remains [OD-3](open-decisions.md). GitHub visibility flip is a later operator step. See [ADR 0010](../adr/0010-inshort-publish-and-regia-host.md). |
| OD-13 | Whether Messages / DM join Comms | Closed: Messages client joins Comms. Adapter inventory stays later, including which IM networks come first. See [ADR 0013](../adr/0013-ai-biz-aggregator-usp.md). |
| OD-14 | Office scope beyond Docs | Closed: Office is replaced by Tasks & Project Management. Docs is the Notion-like block. Tasks is the Linear/JIRA-like block. See [ADR 0012](../adr/0012-ai-biz-product-structure.md). |

When an open decision is closed, add an ADR and update this table.
