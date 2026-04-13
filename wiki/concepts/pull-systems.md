# Pull Systems

> A workflow model where work is started only when there is demand for it — the opposite of push-based planning where work is scheduled in advance regardless of capacity.

## Overview

Pull systems are a foundational concept from the [Toyota Production System](../frameworks/toyota-production-system.md), rooted in [Taiichi Ohno](../entities/taiichi-ohno.md)'s observation of American supermarkets: shelves are restocked only when items are taken by customers, not on a fixed schedule. Applied to manufacturing, this became just-in-time (JIT) production — produce only what the next step in the process needs, when it needs it.

In software and tech, a pull system means teams don't work from a pre-loaded queue of assigned tasks pushed onto them by management. Instead, work is pulled from a prioritized backlog by the team when they have capacity. This is the core mechanism behind [Kanban](../frameworks/kanban.md): a developer finishes a task, looks at the "ready" column, and pulls the next highest-priority item.

Pull systems reduce [waste](waste-muda.md) — specifically inventory (WIP), overproduction, and waiting — by aligning production rate with actual demand.

## Key Points

- **Pull vs. push**: In a push system, work is assigned based on a plan (sprint planning, roadmaps, Gantt charts). In a pull system, work is started based on capacity and demand. Most effective teams use a hybrid, but lean toward pull.
- **WIP limits enforce pull**. Without limits on work-in-progress, a "pull" system degrades into a push system with different labels. [Kanban](../frameworks/kanban.md) boards with WIP limits are the canonical implementation.
- **Reduces multitasking**. Pull systems naturally limit context switching because you finish before pulling new work.
- **Exposes bottlenecks**. When a downstream step can't pull, work piles up at the bottleneck — making it visible. This is a feature, not a bug.
- **Just-in-time (JIT)** is the manufacturing expression of pull. In software, [Continuous Deployment](continuous-deployment.md) is a form of JIT — code is deployed when ready, not batched into scheduled releases.
- **Applies to planning too**: instead of planning quarters of work upfront, plan just enough to keep the pipeline full. Replenish the backlog in small batches.

> **isskar.fr application**: If the team uses sprints, consider whether work is truly pulled or pushed. Can developers pull the next most important item when they finish? Are WIP limits in place? A team of 4 shouldn't have 12 items in progress simultaneously.

## Connections

- [Toyota Production System](../frameworks/toyota-production-system.md) — where pull originated as JIT
- [Kanban](../frameworks/kanban.md) — the primary implementation of pull in software
- [Lean Thinking](lean-thinking.md) — pull is the fourth principle
- [Waste (Muda)](waste-muda.md) — pull reduces overproduction, inventory, and waiting waste
- [Value Stream](value-stream.md) — pull systems optimize flow through the value stream
- [Continuous Deployment](continuous-deployment.md) — JIT for software delivery

## Sources

- Seeded from general knowledge. Key references: *Toyota Production System* (Ohno, 1988), *Kanban* (Anderson, 2010).

---
*Last updated: 2026-04-13*
