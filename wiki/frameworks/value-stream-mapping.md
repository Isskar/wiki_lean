# Value Stream Mapping (VSM)

> A visual analysis tool for documenting, analyzing, and improving the flow of materials and information required to deliver a product or service to the customer.

## Overview

Value Stream Mapping is a Lean management tool originally used in manufacturing to map the flow of materials and information through a production system. It makes the invisible visible: where [waste](../concepts/waste-muda.md) hides, where work sits idle, where handoffs create delays.

In software and tech, VSM maps the journey from "someone has an idea" to "the user gets value." The typical tech value stream includes stages like ideation, prioritization, design, development, code review, testing, deployment, and monitoring. VSM reveals a sobering truth: in most organizations, the actual work time is a tiny fraction of the total lead time. The rest is waiting.

VSM is the primary tool for implementing the second principle of [Lean Thinking](../concepts/lean-thinking.md): "identify the [value stream](../concepts/value-stream.md)."

## How to Use

### Step-by-Step

1. **Select the value stream to map**. Choose one end-to-end flow: e.g., "feature request to production deployment" or "customer bug report to fix deployed."

2. **Map the current state** (as-is):
   - Walk the actual process. Don't map from a conference room — go see how work actually flows (gemba).
   - Draw each step as a process box. Include: who does it, how long it takes (process time), and how long work waits before this step (wait time).
   - Mark handoffs between teams or individuals.
   - Calculate total lead time = sum of all process times + wait times.
   - Calculate flow efficiency = total process time / total lead time.

3. **Identify waste**:
   - Waiting time between steps (the biggest source of waste in most orgs).
   - Rework loops (defects sent back upstream).
   - Unnecessary approvals or handoffs.
   - Batching that introduces delay.

4. **Design the future state**:
   - Eliminate or shorten wait times.
   - Remove unnecessary steps.
   - Combine steps or eliminate handoffs.
   - Introduce [pull](../concepts/pull-systems.md) and WIP limits.

5. **Implement improvements** incrementally. Don't try to reach the future state in one leap.

### Key Metrics

| Metric | Definition | Target |
|---|---|---|
| **Lead time** | Wall-clock time from request to delivery | Minimize |
| **Process time** | Time someone is actively working | — |
| **Wait time** | Time work sits idle between steps | Minimize |
| **Flow efficiency** | Process time / Lead time | >25% is good; most orgs start at 5-15% |
| **Handoffs** | Number of times work changes hands | Minimize |

## Key Points

- **Flow efficiency is usually shocking**. Most teams discover that work is idle 85-95% of the time. The bottleneck is almost never "developers aren't coding fast enough."
- **Handoffs are hidden waste**. Every handoff introduces delay (queuing), information loss, and context switching.
- **Map reality, not the ideal**. The point is to see what's actually happening, not what the process document says should happen.
- **Include both information flow and work flow**. In software, the information flow (requirements, feedback, decisions) is often the bigger bottleneck.
- **VSM is a team exercise**. Everyone involved in the stream should participate in the mapping.

> **isskar.fr application**: Map your feature delivery process end-to-end. Measure how long a typical feature takes from idea to production. Then measure how much of that time someone was actually working on it. The gap is your opportunity.

## Connections

- [Value Stream](../concepts/value-stream.md) — the concept VSM visualizes
- [Lean Thinking](../concepts/lean-thinking.md) — VSM implements the second principle
- [Waste (Muda)](../concepts/waste-muda.md) — VSM reveals where waste hides
- [Kanban](kanban.md) — Kanban boards manage flow within the value stream
- [Pull Systems](../concepts/pull-systems.md) — pull and WIP limits improve flow identified by VSM
- [Continuous Deployment](../concepts/continuous-deployment.md) — shortens the delivery end of the value stream

## Sources

- Seeded from general knowledge. Key references: *Learning to See* (Rother & Shook, 1999), *Value Stream Mapping* (Martin & Osterling, 2014).

---
*Last updated: 2026-04-13*
