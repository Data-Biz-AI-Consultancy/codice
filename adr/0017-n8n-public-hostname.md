# ADR 0017: The live n8n hostname is n8n.databizaitech.com

- Status: Accepted
- Date: 2027-01-02
- Related: [ADR 0004](0004-oss-and-rename-deferred.md), [ADR 0006](0006-nexus-operator-monolith.md), [ADR 0007](0007-regia-operator-monolith-name.md), [ADR 0016](0016-openpencil-regia-host.md)

## Context

[ADR 0007](0007-regia-operator-monolith-name.md) named the operator monolith **Regia** and left runtime hostname `nexus.databizaitech.com` on a later production cutover. The owner has now chosen the public n8n name `n8n.databizaitech.com`. Squarespace DNS already has A and AAAA records for that name, pointing at the Hetzner CX33 box. Production Caddy, n8n, and the current Cloudflare tunnel hostname still use `nexus.databizaitech.com`, so the new name does not serve the editor until Regia is updated and released.

## Decision

- The live n8n editor, webhook, and Caddy hostname is `n8n.databizaitech.com`.
- Regia Caddy fronts that name on 80/443. Compose sets `N8N_HOST`, `N8N_EDITOR_BASE_URL`, and the default `N8N_WEBHOOK_URL` to the same host.
- `nexus.databizaitech.com` is no longer the production n8n hostname.
- Runtime `jager_*` names, GHCR `jager`, compose `jager-main`, and Docker network `jager_network` stay until a later runtime rename.
- A Regia release deploys this hostname change. It does not deploy OpenPencil, DAPP, or InShort.

## Consequences

- Living docs record `n8n.databizaitech.com` as the production n8n URL.
- Implementation lands in Regia. After the release, Caddy can issue the Let's Encrypt certificate for the new name.
- If the Cloudflare tunnel stays in the request path, its public hostname must also become `n8n.databizaitech.com`. Direct A/AAAA records to the CX33 box do not need that tunnel hostname.
- [ADR 0004](0004-oss-and-rename-deferred.md) and [ADR 0007](0007-regia-operator-monolith-name.md) are amended: the hostname cutover is no longer deferred. The remaining `jager_*` runtime rename stays later.
