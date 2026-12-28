# KSTD design roadmap

## KSTD 2.0 — Generate diagrams from Kafka Streams

A developer should be able to paste the output of `topology.describe()`, explore an automatically arranged KSTD diagram and export the same view for documentation.

| Status | Design | Next decision |
| --- | --- | --- |
| Proposed · 2026-12-28 | [Draft 2 — Interactive diagrams and portable SVG](11_drafts/20261228_kstd-v2_draft-2.md) | Compare React Flow and standalone SVG on WordCount and a multi-input topology. Decide whether to adopt React Flow and ELK.js after reviewing layout quality and export fidelity. |

**First milestone** — Render both fixtures from structured data, with no manual positioning. [Prototype acceptance criteria](11_drafts/20261228_kstd-v2_draft-2.md#prototype-and-acceptance-criteria) define what to check before investing in the parser, playground and CLI.

**Background** — [Draft 1 — Topology generation and automatic layout](11_drafts/20261228_kstd-v2_draft-1.md) explores the semantic model, Excalidraw-first rendering, modeling language and developer integrations. Draft 2 revisits the renderer for a code-first workflow.
