# Lean Software Development (Book)

> The book that translated Lean manufacturing principles to the software industry — establishing the seven principles of Lean Software Development.

## Overview

*Lean Software Development: An Agile Toolkit* was published in 2003 by [Mary and Tom Poppendieck](mary-and-tom-poppendieck.md). It is the foundational text for applying [Lean Thinking](../concepts/lean-thinking.md) to software development, predating [The Lean Startup](the-lean-startup.md) by eight years.

The book takes each major principle from Lean manufacturing and translates it into the software development context, providing concrete "thinking tools" for each. Where [Taiichi Ohno](taiichi-ohno.md) eliminated waste on a factory floor, the Poppendiecks showed how to eliminate waste in a software delivery process — partially done work, unnecessary features, handoffs, waiting, and defects.

## Key Ideas

### The Seven Principles

| Principle | Manufacturing Origin | Software Translation |
|---|---|---|
| **Eliminate waste** | Remove muda from production | Remove partially done work, extra features, extra process, task switching, waiting, motion, defects |
| **Amplify learning** | Rapid feedback, quality circles | Short iterations, pair programming, user feedback, set-based design |
| **Decide as late as possible** | Last responsible moment, options thinking | Defer commitment, keep designs flexible, explore alternatives |
| **Deliver as fast as possible** | Reduce cycle time, small batches | Short iterations, [continuous deployment](../concepts/continuous-deployment.md), limit WIP |
| **Empower the team** | Respect for people, worker autonomy | Self-organizing teams, technical decisions by developers |
| **Build integrity in** | Jidoka, poka-yoke | Automated testing, refactoring, continuous integration |
| **Optimize the whole** | System thinking, value stream | Measure end-to-end, not local efficiency; think in [value streams](../concepts/value-stream.md) |

### Software Waste Taxonomy

The Poppendiecks mapped [Ohno's seven wastes](../concepts/waste-muda.md) to software:

1. **Partially done work** — Code written but not deployed. Features not yet in users' hands.
2. **Extra processes** — Unnecessary documentation, approvals, sign-offs.
3. **Extra features** — Functionality nobody asked for or uses. The biggest waste in software.
4. **Task switching** — Context switching between projects destroys productivity.
5. **Waiting** — Waiting for decisions, reviews, environments, deployments.
6. **Motion** — Handoffs between teams, unnecessary communication chains.
7. **Defects** — Bugs, especially those found late.

## Key Points

- **The book bridges two worlds**: Lean manufacturing (1950s–1990s) and Agile software (2001 Manifesto). It shows that Agile practices have deep roots in manufacturing wisdom.
- **"Thinking tools"**: Each chapter provides specific tools — not just principles but practical techniques teams can adopt.
- **Set-based concurrent engineering** is one of the most distinctive ideas: explore multiple approaches in parallel, narrowing late. This contrasts with typical agile's pick-one-and-iterate approach.
- **The follow-up**, *Implementing Lean Software Development: From Concept to Cash* (2006), goes deeper into practical implementation.
- **Influence**: This book influenced [Kanban](../frameworks/kanban.md) (David Anderson credits the Poppendiecks), DevOps, and indirectly the Lean Startup.

> **isskar.fr application**: The seven principles provide a practical checklist for evaluating your development process. Go through each one and ask: where are we wasting effort? Where are we building features nobody needs? Where does work sit idle waiting for the next step?

## Connections

- [Mary and Tom Poppendieck](mary-and-tom-poppendieck.md) — the authors
- [Lean Thinking](../concepts/lean-thinking.md) — the philosophy the book translates
- [Toyota Production System](../frameworks/toyota-production-system.md) — the system it draws from
- [Waste (Muda)](../concepts/waste-muda.md) — the software waste taxonomy
- [Kanban](../frameworks/kanban.md) — influenced by this work
- [Value Stream](../concepts/value-stream.md) — "optimize the whole" principle
- [Lean vs. Agile](../comparisons/lean-vs-agile.md) — the book positions Lean as complementary to Agile

## Sources

- Seeded from general knowledge. Key reference: *Lean Software Development: An Agile Toolkit* (Poppendieck & Poppendieck, Addison-Wesley, 2003).

---
*Last updated: 2026-04-13*
