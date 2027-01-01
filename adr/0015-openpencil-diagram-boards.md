# ADR 0015: OpenPencil is the diagram and whiteboard tool; deploy stays later

- Status: Accepted
- Date: 2027-01-01
- Related: [RFC 0008](../rfc/0008-openpencil-diagram-boards.md), [ADR 0012](0012-ai-biz-product-structure.md), [ADR 0014](0014-opencloud-cloud-drive.md), [ADR 0016](0016-openpencil-regia-host.md), [OD-16](../docs/open-decisions.md), [OD-19](../docs/open-decisions.md)

## Context

Data Biz needs a self-hosted FigJam-style surface to draw diagrams and show them to people. The owner evaluated open-source options and ran OpenPencil and Penpot locally. After that hands-on pass, the owner chose OpenPencil.

OpenPencil is an MIT design editor with FigJam-style Boards. OpenPencil Cloud is Apache-2.0 and can be self-hosted. Boards open and save `.jam` files that Figma reads. `.jam` stays a Figma format used for round-trip. SVG, PNG, and PDF stay the open interchange formats.

Penpot was the other local trial and was rejected for this job. Excalidraw and draw.io remain simpler alternatives for sketches or cleaner diagrams. They are not the chosen tool.

[OD-16](../docs/open-decisions.md) still holds the document and office editor. OpenPencil is a design and board tool. It does not close that later editor choice. OpenCloud remains the Cloud Drive. See [ADR 0014](0014-opencloud-cloud-drive.md).

## Decision

- [OpenPencil](https://github.com/open-pencil/open-pencil) is the Data Biz diagram and whiteboard tool.
- The working use case is Boards: draw diagrams and show them to people.
- OpenPencil is an external design and board runtime. It is not a Data Biz product, node, or util, and it is not added to [repo classification](../docs/repo-classification.md).
- Penpot is not the chosen whiteboard. Excalidraw and draw.io stay evaluated alternatives.
- Document and office editor solutions stay later. [OD-16](../docs/open-decisions.md) holds that choice.
- The AI Biz product map stays Comms, Tasks & Project Management, Marketing, CRM, and Data & Analytics. See [ADR 0012](0012-ai-biz-product-structure.md). Docs stay the later Notion-like block. This ADR does not add a Design or Boards abstraction to AI Biz.
- The owner intends to launch OpenPencil on the Hetzner machine. Hostname, reverse proxy, image pin, backup, and deploy ownership are locked in [ADR 0016](0016-openpencil-regia-host.md). This ADR does not deploy OpenPencil.

## Consequences

- Diagram and board work can point at OpenPencil without deploying it, choosing a hostname, or adding an AI Biz Design block.
- AI Biz Docs work stays LATER and stays behind the Docs abstraction.
- [ADR 0016](0016-openpencil-regia-host.md) places OpenPencil on the Regia Hetzner box and closes [OD-19](../docs/open-decisions.md).
- Backups and restore, when OpenPencil is deployed, must keep board files and the Cloud metadata stored beside those files.

## Status of related docs

[RFC 0008](../rfc/0008-openpencil-diagram-boards.md) is accepted. Living docs: [target architecture](../docs/target-architecture.md) and [open decisions](../docs/open-decisions.md). Product copy lives in [ai-biz](https://github.com/Data-Biz-AI-Consultancy/ai-biz).
