# Kanban

> A visual workflow management method that uses WIP limits and pull-based flow to optimize delivery — adapted from Toyota's manufacturing system to knowledge work.

## Overview

Kanban (看板, Japanese for "visual signal" or "card") originated in the [Toyota Production System](toyota-production-system.md) as a scheduling system for just-in-time manufacturing. Workers used physical cards to signal that they were ready for more materials — a [pull system](../concepts/pull-systems.md) that prevented overproduction.

David J. Anderson adapted Kanban for software development and knowledge work in his 2010 book *Kanban: Successful Evolutionary Change for Your Technology Business*. The software version is less prescriptive than Scrum: instead of fixed sprints and defined roles, Kanban focuses on visualizing work, limiting work-in-progress (WIP), and managing flow.

Kanban is one of the most direct translations of [Lean Thinking](../concepts/lean-thinking.md) to software. Its WIP limits directly combat [waste](../concepts/waste-muda.md) (inventory, waiting, context switching), and its focus on flow aligns with [value stream](../concepts/value-stream.md) optimization.

## How to Use

### Core Practices

1. **Visualize the workflow**: Create a board with columns representing stages of your process (e.g., Backlog → Ready → In Progress → Review → Done). Every work item is a card on the board.

2. **Limit WIP**: Set a maximum number of items allowed in each column. This is the key discipline. When a column is at its limit, no new work can enter until something moves out. Common starting point: WIP limit = number of team members × 1.5.

3. **Manage flow**: Track how long items take to move across the board (lead time). Identify bottlenecks (where cards pile up). Optimize for smooth, fast flow.

4. **Make policies explicit**: Define what "ready" means for each column transition. When is a code review complete? What does "done" mean?

5. **Implement feedback loops**: Regular cadences — daily standup (at the board), replenishment meeting, delivery review — keep the system healthy.

6. **Improve collaboratively, evolve experimentally**: Use data (lead time, throughput, WIP age) to drive improvements. Change one thing at a time.

### Getting Started

- Start with your current process. Don't reorganize first — map what you actually do now.
- Add WIP limits gradually. Start generous, then tighten as the team adapts.
- Track lead time for every item. This is your primary performance metric.

## Key Points

- **WIP limits are the mechanism** that turns a task board into a Kanban system. Without limits, it's just a visual board.
- **Stop starting, start finishing**. WIP limits force teams to finish work before starting new work. This reduces context switching and speeds up delivery.
- **Kanban is evolutionary**, not revolutionary. You don't need to change roles, titles, or team structures to start. Begin with what you do now.
- **Lead time** (time from request to delivery) is the key metric, not velocity or story points.
- **Bottlenecks become visible**: when a column fills to its WIP limit, upstream work stops. This creates pressure to resolve the bottleneck — exactly as intended.
- **Classes of service**: different work types (expedite, standard, intangible, fixed-date) can have different flow rules.
- **Kanban vs. Scrum**: Kanban has no sprints, no required roles, no fixed ceremonies. It's a method for evolutionary improvement, not a framework for project management. See [Lean vs. Agile](../comparisons/lean-vs-agile.md).

> **isskar.fr application**: Start with a simple board: To Do → In Progress (WIP limit: 3-4) → Review → Done. Track how long items spend in each column. After 2 weeks, the data will show where your process slows down.

## Connections

- [Toyota Production System](toyota-production-system.md) — where Kanban originated
- [Pull Systems](../concepts/pull-systems.md) — Kanban is a pull system implementation
- [Lean Thinking](../concepts/lean-thinking.md) — Kanban embodies flow and pull principles
- [Waste (Muda)](../concepts/waste-muda.md) — WIP limits reduce inventory, waiting, and context-switching waste
- [Value Stream](../concepts/value-stream.md) — Kanban boards visualize and optimize the value stream
- [Value Stream Mapping](value-stream-mapping.md) — complementary tool for analyzing the full delivery pipeline
- [Lean vs. Agile](../comparisons/lean-vs-agile.md) — Kanban's position relative to Scrum and other agile methods

## Sources

- Seeded from general knowledge. Key references: *Kanban* (Anderson, 2010), *Toyota Production System* (Ohno, 1988).

---
*Last updated: 2026-04-13*
