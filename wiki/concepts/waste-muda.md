# Waste (Muda)

> Any activity that consumes resources without creating value for the customer — the central enemy in Lean methodology.

## Overview

In Lean methodology, waste (Japanese: *muda*) is defined as any activity that consumes time, effort, or materials without adding value from the customer's perspective. [Taiichi Ohno](../entities/taiichi-ohno.md) originally identified seven types of waste in the [Toyota Production System](../frameworks/toyota-production-system.md). An eighth — unused talent — was added later.

Eliminating waste is not about working harder or cutting corners. It's about seeing clearly which activities contribute to what the customer values and which don't. In a tech context, waste takes different forms than on a factory floor, but the principle is identical: if it doesn't create value, question whether it should exist.

Understanding waste is the diagnostic step of [Lean Thinking](lean-thinking.md). You can't improve what you can't see.

## Key Points

### The 7+1 Wastes — Adapted for Tech

| # | Manufacturing Waste | Tech Translation | Example |
|---|---|---|---|
| 1 | **Transport** | Unnecessary handoffs | Code review across 4 teams before deploy |
| 2 | **Inventory** | Work in progress (WIP) | 30 open feature branches, none shipped |
| 3 | **Motion** | Context switching | Developer on 5 projects simultaneously |
| 4 | **Waiting** | Blocked work | PR waiting 3 days for review |
| 5 | **Overproduction** | Building unneeded features | Features nobody requested or uses |
| 6 | **Over-processing** | Gold-plating | Premature optimization, over-engineering |
| 7 | **Defects** | Bugs, rework | Production incidents requiring hotfixes |
| 8 | **Unused talent** | Underutilized skills | Senior engineers doing only maintenance |

- **Overproduction is the worst waste** because it generates all other types. Building features nobody needs creates inventory, requires motion (context switching), produces defects, and wastes talent.
- **WIP is the silent killer** in software teams. High WIP means everything takes longer due to context switching and queuing delays. [Kanban](../frameworks/kanban.md) directly addresses this with WIP limits.
- Waste is **not always obvious**. Meetings, status reports, approval processes — these feel productive but often add no customer value.

> **isskar.fr application**: Audit your current development process. For each regular activity (standups, code reviews, deploy process, planning), ask: does this directly contribute to delivering value to our users? If not, can we eliminate or simplify it?

## Connections

- [Lean Thinking](lean-thinking.md) — the philosophy that centers on waste elimination
- [Toyota Production System](../frameworks/toyota-production-system.md) — where the seven wastes were first identified
- [Value Stream](value-stream.md) — mapping the stream reveals where waste hides
- [Value Stream Mapping](../frameworks/value-stream-mapping.md) — the tool for making waste visible
- [Kanban](../frameworks/kanban.md) — directly addresses WIP waste through limits
- [Continuous Improvement (Kaizen)](continuous-improvement-kaizen.md) — the ongoing practice of reducing waste

## Sources

- Seeded from general knowledge. Key reference: *Toyota Production System* (Ohno, 1988).

---
*Last updated: 2026-04-13*
