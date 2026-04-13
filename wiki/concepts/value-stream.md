# Value Stream

> The complete sequence of activities — from initial idea to delivered value in the customer's hands — through which a product or service flows.

## Overview

A value stream is the end-to-end set of steps required to deliver value to a customer. In manufacturing, this might be raw materials flowing through a factory to become a finished product. In software, it's the journey from a user need being identified to working software in production that addresses it.

The concept is central to [Lean Thinking](lean-thinking.md) because it forces you to look at the whole system, not just your team's piece. Most [waste](waste-muda.md) in organizations hides at the boundaries — in handoffs between teams, in queues waiting for approvals, in translation between formats. You can't see this waste by looking at individual teams; you have to trace the full stream.

The second principle of [Lean Thinking](lean-thinking.md) is "identify the value stream." The tool for doing this is [Value Stream Mapping](../frameworks/value-stream-mapping.md).

## Key Points

- **Value-adding vs. non-value-adding**: Every step in the stream is either adding value (the customer would pay for it), necessary but non-value-adding (compliance, security), or pure waste (waiting, rework). In most organizations, value-adding time is a shockingly small fraction of total lead time — often under 5%.
- **Lead time vs. process time**: Lead time is wall-clock time from request to delivery. Process time is the time someone is actually working on it. The ratio reveals how much time is spent waiting.
- **Flow efficiency** = process time / lead time. A typical software organization has 15-30% flow efficiency. The rest is waiting.
- **Optimize the whole, not the parts**. Making one team faster can actually slow the overall stream if it creates a bottleneck elsewhere.
- **Every tech company has multiple value streams**: feature delivery, bug fixing, infrastructure changes, customer onboarding. Each can be mapped and improved independently.

> **isskar.fr application**: Map your primary value stream — from "user reports a need" to "feature live in production." Measure the lead time. Identify where work sits idle. That's where the biggest improvements are.

## Connections

- [Lean Thinking](lean-thinking.md) — value stream identification is the second principle
- [Value Stream Mapping](../frameworks/value-stream-mapping.md) — the visual tool for analyzing a value stream
- [Waste (Muda)](waste-muda.md) — waste hides in the non-value-adding steps of the stream
- [Kanban](../frameworks/kanban.md) — visualizes and manages flow within the value stream
- [Pull Systems](pull-systems.md) — pull-based flow through the value stream
- [Continuous Deployment](continuous-deployment.md) — shortens the value stream from commit to production

## Sources

- Seeded from general knowledge. Key reference: *Lean Thinking* (Womack & Jones, 1996).

---
*Last updated: 2026-04-13*
