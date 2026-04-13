# Lean vs. Agile

> Two complementary but distinct approaches to software development — Lean focuses on eliminating waste and optimizing flow; Agile focuses on iterative delivery and responding to change.

## Overview

Lean and Agile are often mentioned together, sometimes used interchangeably. They share values — customer focus, iterative development, empowered teams — but come from different lineages and emphasize different things.

**Agile** emerged from software development. The Agile Manifesto (2001) was written by 17 software practitioners frustrated with heavyweight, plan-driven methodologies. Its focus: delivering working software iteratively, collaborating with customers, and adapting to change.

**Lean** in software emerged from manufacturing. The [Poppendiecks](../entities/mary-and-tom-poppendieck.md) translated Toyota's [production system](../frameworks/toyota-production-system.md) principles to software in 2003. Its focus: eliminating [waste](../concepts/waste-muda.md), optimizing the full [value stream](../concepts/value-stream.md), and creating flow.

They are not competitors. Agile is how you work within a team. Lean is how you optimize the system the team operates within.

## Comparison

| Dimension | Lean | Agile |
|---|---|---|
| **Origin** | Manufacturing ([Toyota](../frameworks/toyota-production-system.md), 1950s) | Software development (Manifesto, 2001) |
| **Core question** | How do we eliminate waste and maximize flow? | How do we deliver value iteratively and adapt to change? |
| **Scope** | End-to-end [value stream](../concepts/value-stream.md) — from idea to customer | Team-level development process |
| **Unit of progress** | Flow efficiency, lead time, waste reduction | Working software delivered per iteration |
| **Key practice** | [Kanban](../frameworks/kanban.md) (flow, WIP limits) | Scrum (sprints, roles, ceremonies) |
| **Planning** | Continuous flow, replenish as needed | Time-boxed iterations (sprints) |
| **Batch size** | As small as possible, continuously | Sprint-sized batches |
| **Metrics** | Lead time, cycle time, flow efficiency | Velocity, burndown, sprint goals |
| **Change management** | Evolutionary, start from current state | Often requires team restructuring |
| **Waste concept** | Central and explicit (7+1 types) | Implicit (working software > documentation) |
| **Optimization target** | The whole system | The team's delivery capability |

## Key Points

- **Lean is a superset in scope**. Agile optimizes team delivery; Lean optimizes the entire pipeline from business need to customer value. You can (and should) use both.
- **Kanban is Lean; Scrum is Agile**. [Kanban](../frameworks/kanban.md) focuses on flow and WIP limits (Lean principles). Scrum focuses on time-boxed sprints and defined roles (Agile practice). Many teams use "Scrumban" — sprints with WIP limits.
- **Lean asks "should we build this at all?"** Agile assumes a backlog and asks "how do we build it well?" This is why the [Lean Startup](../entities/the-lean-startup.md) methodology ([BML](../concepts/build-measure-learn.md), [MVP](../concepts/minimum-viable-product.md)) is distinctly Lean, not Agile — it questions what to build, not just how.
- **Agile can create waste that Lean catches**: a team doing perfect Scrum can still build the wrong product. Lean's emphasis on [validated learning](../concepts/validated-learning.md) and waste elimination catches this.
- **Lean is harder to adopt** because it requires seeing the whole system. Agile is easier to start with because it's team-scoped.
- **Both share**: customer focus, iterative approach, empowered teams, continuous improvement.

> **isskar.fr application**: Don't choose one or the other. Use Lean thinking (waste elimination, value stream optimization, validated learning) to decide *what* to build and *why*. Use Agile practices (Scrum or Kanban) to organize *how* the team builds it.

## Connections

- [Lean Thinking](../concepts/lean-thinking.md) — the philosophy behind Lean
- [Kanban](../frameworks/kanban.md) — Lean's primary team-level practice
- [Toyota Production System](../frameworks/toyota-production-system.md) — Lean's origin
- [Lean Software Development](../entities/lean-software-development.md) — the book bridging Lean and software
- [Build-Measure-Learn](../concepts/build-measure-learn.md) — distinctly Lean (not Agile)
- [Value Stream](../concepts/value-stream.md) — Lean's system-level perspective
- [Continuous Improvement (Kaizen)](../concepts/continuous-improvement-kaizen.md) — shared value, Lean heritage

## Sources

- Seeded from general knowledge. Key references: Agile Manifesto (2001), *Lean Software Development* (Poppendieck, 2003), *Kanban* (Anderson, 2010).

---
*Last updated: 2026-04-13*
