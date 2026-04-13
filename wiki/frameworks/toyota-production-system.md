# Toyota Production System (TPS)

> The manufacturing system developed at Toyota that became the foundation for all Lean methodology — built on two pillars: just-in-time production and autonomation (jidoka).

## Overview

The Toyota Production System (TPS) is where Lean begins. Developed primarily by [Taiichi Ohno](../entities/taiichi-ohno.md) at Toyota Motor Corporation from the 1940s through the 1970s, TPS is a production philosophy designed to eliminate [waste](../concepts/waste-muda.md), improve quality, and reduce lead times. It was later studied and codified by Western researchers — James Womack, Daniel Jones, and Daniel Roos called it "Lean production" in *The Machine That Changed the World* (1990).

TPS is not a set of tools. It's a thinking system. The tools (kanban cards, andon cords, 5 whys) are expressions of deeper principles: respect for people, continuous improvement, and a relentless focus on eliminating anything that doesn't create value for the customer.

Every Lean practice in software — [Kanban](kanban.md), [Value Stream Mapping](value-stream-mapping.md), [continuous improvement](../concepts/continuous-improvement-kaizen.md), even the [Build-Measure-Learn](../concepts/build-measure-learn.md) loop — traces its intellectual lineage to TPS.

## How to Use

TPS is a philosophy, not a recipe. To apply it in a tech context:

1. **Start with the two pillars**:
   - **Just-in-Time (JIT)**: Produce only what's needed, when it's needed, in the amount needed. In software: don't build features in advance "just in case." Implement [pull systems](../concepts/pull-systems.md).
   - **Jidoka (autonomation)**: Build quality in at every step. Stop and fix problems when they occur, don't push defects downstream. In software: automated tests catch defects at the source; broken builds stop the line.

2. **Practice the supporting principles**:
   - **Genchi genbutsu** (go and see): Don't manage from dashboards alone. Read the code, watch users, talk to customers.
   - **Kaizen** ([continuous improvement](../concepts/continuous-improvement-kaizen.md)): Every team member improves their work, every day.
   - **Respect for people**: The people doing the work understand it best. Empower them to improve it.
   - **Heijunka** (level production): Smooth out work demand instead of lurching between crises. In software: maintain a steady development pace.

3. **Use the tools as needed**:
   - **Kanban cards** → [Kanban boards](kanban.md)
   - **Andon cord** → Build alerts, CI/CD failure stops
   - **5 Whys** → Root cause analysis for incidents
   - **Poka-yoke** (error-proofing) → Type systems, linters, input validation
   - **Standard work** → Documented processes, runbooks

## Key Points

- **TPS is a culture, not a toolset**. Copying the tools without the thinking produces "cargo cult Lean."
- **Two pillars**: JIT (eliminate inventory/WIP) and Jidoka (stop and fix, don't pass defects forward).
- **Respect for people** is equal in importance to process improvement. Toyota trusts workers to stop the line; many tech companies don't trust engineers to deploy.
- **The 14 principles** of The Toyota Way (Jeffrey Liker, 2004) provide a comprehensive framework: long-term philosophy, right process/right results, people development, continuous learning.
- **TPS inspired**: Lean manufacturing, Lean software, Kanban, DevOps, and ultimately the Lean Startup.

> **isskar.fr application**: Don't try to "implement TPS." Instead, adopt its thinking: when something goes wrong, ask "why?" five times to find the root cause. When a process feels wasteful, trace the value stream. When the team is overloaded, limit WIP. The principles are universal.

## Connections

- [Lean Thinking](../concepts/lean-thinking.md) — the codification of TPS principles for any industry
- [Taiichi Ohno](../entities/taiichi-ohno.md) — primary creator of TPS
- [Waste (Muda)](../concepts/waste-muda.md) — the seven wastes identified in TPS
- [Kanban](kanban.md) — originated as a scheduling tool within TPS
- [Pull Systems](../concepts/pull-systems.md) — the JIT mechanism in TPS
- [Continuous Improvement (Kaizen)](../concepts/continuous-improvement-kaizen.md) — core TPS practice
- [Value Stream Mapping](value-stream-mapping.md) — tool for analyzing TPS-style production flow

## Sources

- Seeded from general knowledge. Key references: *Toyota Production System* (Ohno, 1988), *The Toyota Way* (Liker, 2004), *The Machine That Changed the World* (Womack, Jones & Roos, 1990).

---
*Last updated: 2026-04-13*
