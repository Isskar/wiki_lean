# Continuous Deployment

> The practice of automatically deploying every code change that passes automated tests to production — enabling rapid feedback and short Build-Measure-Learn cycles.

## Overview

Continuous Deployment (CD) is the practice of shipping code changes to production automatically, as soon as they pass the automated test suite. It's the logical endpoint of continuous integration (CI) and a key enabler of Lean in software: if the goal is to reduce [waste](waste-muda.md) and shorten the [value stream](value-stream.md), then a deploy process that takes weeks is an enormous bottleneck.

In the Lean context, CD is the tech implementation of a [pull system](pull-systems.md) for software delivery — code flows to production when it's ready, not in scheduled batches. It directly accelerates the [Build-Measure-Learn](build-measure-learn.md) loop: the faster you can get changes in front of real users, the faster you learn.

[Eric Ries](../entities/eric-ries.md) was an early advocate, arguing in [The Lean Startup](../entities/the-lean-startup.md) that continuous deployment is not just an engineering practice but a business strategy. It reduces the batch size of work to its smallest possible unit, making problems visible immediately and learning continuous.

## Key Points

- **Small batches**: Deploy small changes frequently rather than large releases infrequently. Smaller batches mean less risk, easier debugging, and faster feedback. This mirrors the Lean manufacturing principle of reducing lot size.
- **Automated testing is non-negotiable**. CD without a strong test suite is reckless. The tests are your safety net — they replace the manual QA gate.
- **Feature flags** decouple deployment from release. You can deploy code to production without exposing it to users, then gradually roll it out. This enables experimentation and A/B testing.
- **Monitoring and rollback**: CD requires robust monitoring (you need to know immediately if something breaks) and fast rollback capability.
- **Andon cord in software**: just as Toyota workers could stop the production line when they spotted a defect, CD teams need the ability (and culture) to halt deployments when issues are detected. This is the digital [andon](../frameworks/toyota-production-system.md).
- **CD vs. Continuous Delivery**: Continuous Delivery means code is always *ready* to deploy. Continuous Deployment means it's automatically *deployed*. The distinction matters — Delivery still has a manual gate.

> **isskar.fr application**: Even before full CD, reduce deploy friction. If deploys happen weekly, move to daily. If daily, move to on-merge. Each reduction in cycle time accelerates learning. Start with a solid CI pipeline and add CD incrementally.

## Connections

- [Build-Measure-Learn](build-measure-learn.md) — CD accelerates the BML loop
- [Pull Systems](pull-systems.md) — CD is a pull-based delivery model
- [Value Stream](value-stream.md) — CD shortens the value stream from commit to production
- [Waste (Muda)](waste-muda.md) — CD eliminates waiting waste in the deployment process
- [The Lean Startup](../entities/the-lean-startup.md) — CD as a business strategy, not just engineering
- [Lean Thinking](lean-thinking.md) — small batches and flow are core Lean principles

## Sources

- Seeded from general knowledge. Key references: *The Lean Startup* (Ries, 2011), *Continuous Delivery* (Humble & Farley, 2010).

---
*Last updated: 2026-04-13*
