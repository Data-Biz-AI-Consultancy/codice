# ADR 0016: Regia hosts OpenPencil on the Hetzner CX33 box

- Status: Accepted
- Date: 2027-01-01
- Related: [ADR 0006](0006-nexus-operator-monolith.md), [ADR 0010](0010-inshort-publish-and-regia-host.md), [ADR 0015](0015-openpencil-diagram-boards.md), [OD-16](../docs/open-decisions.md), [OD-19](../docs/open-decisions.md)

## Context

[ADR 0015](0015-openpencil-diagram-boards.md) records OpenPencil as the diagram and whiteboard tool and leaves Hetzner deploy later as [OD-19](../docs/open-decisions.md). The owner has since confirmed that Regia runs on a Hetzner CX33 Fedora box: 4 shared vCPU, 8 GB RAM, and 80 GB NVMe. That box already runs n8n, Postgres, Caddy, the Cloudflare tunnel, and hosted InShort. OpenPencil Cloud is light enough to join that stack for the Boards use case.

OpenPencil Cloud is an external image, `ghcr.io/open-pencil/cloud`. It needs PostgreSQL, an S3-compatible bucket, SMTP for verified accounts, and a reverse proxy in front of both the app and the object store. Regia already owns that host, Caddy on 80/443, and the GitOps runner.

## Decision

- Regia hosts OpenPencil on the current Hetzner CX33 Fedora box. OpenPencil stays an external design and board runtime. It is not a Data Biz product repo, node, or util.
- Regia Caddy fronts two hostnames:
  - `openpencil.databizaitech.com` for the Cloud app, editor, and collaboration relay
  - `openpencil-s3.databizaitech.com` for SeaweedFS object storage, because browsers upload straight to the bucket
- Regia pins `ghcr.io/open-pencil/cloud:0.19.0`. Floating `latest` is not a deploy pin. SeaweedFS stays `chrislusf/seaweedfs:4.41` and Postgres stays `postgres:17-alpine`.
- Deploy is `service=openpencil` on the Regia runner. A Regia release does not deploy OpenPencil, DAPP, or InShort.
- Enrollment stays `approval`. Password sign-up stays on. SMTP is required, because Cloud verifies the address before approval or the first administrator grant.
- Guest view stays on and guest edit stays off, so a share link can show a board.
- Document and office editor solutions stay later as [OD-16](../docs/open-decisions.md). The AI Biz product map stays unchanged.
- Back up PostgreSQL and the SeaweedFS volume together. A restore needs both.
- [OD-19](../docs/open-decisions.md) is closed by this ADR.

## Consequences

- Living docs record the hosted OpenPencil contract. Implementation lands in Regia. The first public deploy still needs DNS or a Cloudflare tunnel hostname, the listed secrets, and the first administrator bootstrap.
- A later image bump changes the pin. It does not reopen this host, proxy, or backup choice unless the owner asks.
- CX33 is enough for OpenPencil plus n8n at the current operator load. Shared vCPU is the limit for a busy concurrent design studio, not for drawing boards and showing them.

## Status of related docs

[ADR 0015](0015-openpencil-diagram-boards.md) still records the tool choice. Living docs: [target architecture](../docs/target-architecture.md), [CI/CD contract](../docs/ci-cd-contract.md), and [open decisions](../docs/open-decisions.md).
