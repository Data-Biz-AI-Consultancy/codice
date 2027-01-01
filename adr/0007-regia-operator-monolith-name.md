# ADR 0007: The operator monolith is named Regia

- Status: Accepted
- Date: 2026-12-23
- Amended: 2026-12-24 and 2027-01-02 by [ADR 0017](0017-n8n-public-hostname.md)
- Related: [RFC 0001](../rfc/0001-nexus-rename-regia.md), [ADR 0006](0006-nexus-operator-monolith.md), [ADR 0011](0011-cge-to-ai-biz-marketing.md), [OD-2](../docs/open-decisions.md)

## Context

[ADR 0006](0006-nexus-operator-monolith.md) recorded the private operator monolith under the temporary name Nexus. [OD-2](../docs/open-decisions.md) left the real name for a separate discussion. `Command Center` was only a placeholder.

## Decision

- The private operator monolith is named **Regia**.
- The GitHub slug is `Regia`.
- Spoken set: **La Passione / La Regia / Den**.
- `Command Center` is unused.
- The GitHub repository is `Regia`, formerly `regia` and `nexus`. GitHub keeps the old URLs as redirects.
- GHCR `jager`, compose `jager-main`, and Docker network `jager_network` stay until a later production cutover.
- The live n8n hostname is `n8n.databizaitech.com`. See [ADR 0017](0017-n8n-public-hostname.md).

## Consequences

- Living codice docs use **Regia** as the current node name.
- Docs may still mention Nexus and Jager as continuity names until the runtime cutover.
- ADR 0006 remains the monolith decision. This ADR records the name. CGE placement is [ADR 0011](0011-cge-to-ai-biz-marketing.md).
