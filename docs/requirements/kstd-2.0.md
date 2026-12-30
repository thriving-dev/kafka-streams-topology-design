# KSTD 2.0 requirements

What KSTD 2.0 has to do, derived from [draft 1](../design/11_drafts/20261228_kstd-v2_draft-1.md) and [draft 2](../design/11_drafts/20261228_kstd-v2_draft-2.md). The drafts cover how to build it. **†** marks a point that neither draft states.

## Goal

A Kafka Streams developer turns a topology into a [KSTD](https://kstd.thriving.dev/guide/kstd-standard/) diagram good enough for their documentation, without drawing it by hand, and keeps it current as the code changes.

**Users**

- **Developer:** explores a topology and traces what feeds a join.
- **Maintainer:** commits the diagram beside the code and regenerates it in CI.
- **Reader:** sees it in a README or docs page, with no KSTD tooling.

## Functional requirements

| ID | Requirement | Priority |
| --- | --- | --- |
| F1 | Build a diagram from pasted `topology.describe()` output of several Kafka versions, and report what it cannot parse | Must |
| F2 | Preserve sources, sinks, processors, sub-topologies, state stores (incl. shared and global), repartition topics, pattern subscriptions and dynamic sinks | Must |
| F3 | Show a **physical** view: the processor graph as Kafka describes it | Must |
| F4 | Lay out the diagram automatically, following the layout rules below | Must |
| F5 | Draw in KSTD notation, recognisable to someone who knows the standard | Must |
| F6 | Export a standalone SVG that renders offline and in a README | Must |
| F7 | Offer paste, generate and download in the browser | Must |
| F8 | Run headlessly in CI | Must |
| F9 | Show a **logical** view: processors grouped into DSL operators, each traceable to its processors | Should |
| F10 | Apply annotations kept with the code (title, labels, schemas, descriptions, operator types) and report stale ones | Should |
| F11 | Let the user choose the level of detail | Should |
| F12 | Add a header, a legend and optional footer descriptions | Should |
| F13 | Support pan, zoom, inspection and highlighting of a join's inputs and stores | Should |
| F14 | Export PNG | Should |

**Later,** not part of the first release: editable Excalidraw export, designing topologies before code exists (KSTD Modeling Language), structured export from Java applications, themes, topology comparison, live metrics, manual placement.

## Layout rules

- Data flows left to right, with external sources on the left and sinks on the right.
- A repartition topic sits between the sub-topologies it connects.
- Topology and sub-topologies are nested frames. Parallel streams align as implicit swimlanes.
- Join inputs keep a stable order.
- State stores sit near their processors. Their links look different from data flow and do not affect processing order.
- Long names fit, symbols do not overlap, edges avoid unrelated symbols and crossings are few.

## Quality requirements

| ID | Requirement |
| --- | --- |
| Q1 | **Private:** generation runs locally, with no upload and no backend |
| Q2 | **Reproducible:** the same input and tool version give an identical SVG. The header date comes from input, not the clock † |
| Q3 | **Consistent:** the on-screen view and the exported file share one geometry |
| Q4 | **Honest:** never guess an operator. Show unrecognised processors as generic and flag ambiguity |
| Q5 | **Safe:** text taken from a topology is escaped |

## Constraints and non-goals

- 2.0 builds on the existing standard. The Excalidraw library stays for whiteboarding, and the website stays.
- Not in 2.0: drawing or editing inside the generator; deriving business meaning, filter logic or schemas from the topology; other stream processors †.

## Success criteria

- An experienced Kafka Streams developer would put the generated diagram in their documentation without touching it.
- First milestone: WordCount and a multi-input topology (join, repartition, shared store, long names) render from structured data with no manual positioning, and hold up beside the hand-drawn originals.

## Open questions

1. **Operator symbols:** `TopologyDescription` exposes no operator type (checked in Kafka 4.4.0), and KSTD recommends naming processors. Named steps will often render as generic processors unless annotated, even with a Java exporter built on that API. Is that acceptable?
2. **Default detail:** the physical view shows internals that the [design principles](https://kstd.thriving.dev/guide/design-principles/) advise leaving out. What should users see first?
3. **Stable keys †:** generated processor names are numbered, so inserting a step renames later ones. What do annotations and ordering key on?
4. **Licensing †:** the repository is GPL-3.0. Which license covers a Java library that applications link against, and the artwork embedded in users' SVGs?
