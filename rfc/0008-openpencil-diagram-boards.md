# RFC 0008: Treat OpenPencil as the diagram and whiteboard tool

- Status: Accepted
- Date: 2027-01-01
- Accepted: 2027-01-01
- Related: [ADR 0012](../adr/0012-ai-biz-product-structure.md), [ADR 0014](../adr/0014-opencloud-cloud-drive.md), [ADR 0015](../adr/0015-openpencil-diagram-boards.md), [OD-15](../docs/open-decisions.md), [OD-16](../docs/open-decisions.md), [OD-19](../docs/open-decisions.md)

## Summary

Propose that [OpenPencil](https://github.com/open-pencil/open-pencil) is the Data Biz tool for diagrams, boards, and showing those boards to other people. Document and office editor solutions stay later. This RFC does not deploy OpenPencil.

## Context

The owner wants a self-hosted FigJam-style surface: draw a diagram, keep the board, and show it to people. Figma Design remains a separate product-UI concern. The working need is the whiteboard.

A 2027-01-01 evaluation compared OpenPencil, Penpot, Excalidraw, draw.io, AFFiNE, and related tools. The owner ran OpenPencil locally, including FigJam-style Boards, then ran Penpot locally for comparison. After that hands-on pass, the owner chose OpenPencil and rejected Penpot.

OpenPencil facts that matter for this decision:

- The editor is MIT. OpenPencil Cloud is Apache-2.0 and can be self-hosted from `ghcr.io/open-pencil/cloud`.
- Boards provide sticky notes, shapes, connectors, and sections, and they open and save `.jam` files that Figma reads.
- The editor can run local-first. Cloud adds accounts, live collaboration, and share links.
- Built-in AI chat and MCP let the operator or an agent drive the canvas. Hosted OpenPencil Cloud AI credits are not required for a self-hosted instance.

`.jam` is a Figma FigJam format. OpenPencil uses it for round-trip. SVG, PNG, and PDF stay the open interchange formats when a board must leave the tool.

Penpot remains a mature Figma Design alternative. It is not the chosen Data Biz whiteboard after this evaluation. Excalidraw stays a simpler sketch option. draw.io stays a cleaner diagram option. Neither replaces OpenPencil as the chosen tool.

AI Biz stays the AI-native aggregator for business functions. Docs stays the later Notion-like block. OpenCloud stays the Cloud Drive. OpenPencil does not become an AI Biz product block, a Data Biz repo, or the document editor.

## Proposal

If this RFC is accepted:

1. Record OpenPencil as the Data Biz diagram and whiteboard tool. See [OpenPencil](https://github.com/open-pencil/open-pencil).
2. Treat OpenPencil as an external design and board runtime. It is not a Data Biz product repo, node, or util.
3. Keep the working use case on Boards: draw diagrams and show them to people.
4. Keep Penpot, Excalidraw, and draw.io as evaluated alternatives, not as the chosen tool.
5. Keep document and office editor solutions later as [OD-16](../docs/open-decisions.md). OpenPencil does not close that choice.
6. Keep the AI Biz product map unchanged: Comms, Tasks & Project Management, Marketing, CRM, and Data & Analytics. Docs stay LATER.
7. Record that the owner intends to launch OpenPencil on the Hetzner machine in a later change.
8. Open [OD-19](../docs/open-decisions.md) for OpenPencil hostname, reverse proxy, image pin, backup, and the remaining deploy contract.
9. After acceptance, add [ADR 0015](../adr/0015-openpencil-diagram-boards.md) and update the living docs.

## Out of scope

- Deploying OpenPencil to Hetzner or any other host
- Choosing a hostname, reverse proxy, backup plan, or runtime pin
- Choosing the Docs editor, office suite, or collaboration editor
- Adding a Design or Boards block to the AI Biz product map
- Closing [OD-3](../docs/open-decisions.md), [OD-4](../docs/open-decisions.md), [OD-15](../docs/open-decisions.md), [OD-16](../docs/open-decisions.md), [OD-17](../docs/open-decisions.md), or [OD-18](../docs/open-decisions.md)

## Acceptance

Accepted on 2027-01-01. See [ADR 0015](../adr/0015-openpencil-diagram-boards.md). Host, proxy, pin, and backup later closed in [ADR 0016](../adr/0016-openpencil-regia-host.md).
