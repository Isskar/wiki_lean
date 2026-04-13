# CLAUDE.md — LLM Wiki Operating Manual

## Identity

This is an LLM-maintained wiki on **Lean methodology applied in the tech sector**.
The scope covers the full spectrum of Lean thinking: from its origins in manufacturing (Toyota Production System)
through Lean Software Development, Kanban, DevOps, and into Lean Startup, Lean UX, and Lean Analytics.
The owner is **isskar.fr**, a French tech startup. The wiki serves as a living knowledge base
that the team can query, extend, and rely on for strategic and tactical decisions.

---

## Architecture

### Three Layers

| Layer | Path | Owner | Mutability |
|-------|------|-------|------------|
| Raw sources | `raw/` | Human | Immutable — LLM reads, never modifies |
| Wiki | `wiki/` | LLM | LLM-generated and LLM-maintained |
| Schema | `CLAUDE.md` | Human + LLM co-evolve | LLM follows but does not modify without approval |

### Special Files

- `wiki/index.md` — Content catalog of every wiki page. Always kept in sync.
- `wiki/log.md` — Append-only chronological log of all operations.

---

## Conventions

### File Naming
- All wiki files use **kebab-case**: `build-measure-learn.md`, `eric-ries.md`
- One concept or entity per file. No mega-files.
- Place files in the correct subdirectory under `wiki/`:
  - `concepts/` — Abstract ideas, principles, techniques (e.g., `lean-thinking.md`, `pivot.md`)
  - `entities/` — People, companies, books, tools (e.g., `taiichi-ohno.md`, `the-lean-startup.md`)
  - `frameworks/` — Named structured models and methodologies (e.g., `kanban.md`, `lean-canvas.md`)
  - `comparisons/` — Two-or-more-item comparisons (e.g., `lean-vs-agile.md`)
  - `guides/` — Actionable how-to content (e.g., `applying-lean-to-a-tech-startup.md`)
  - `case-studies/` — Analysis of real companies applying Lean (e.g., `toyota-software-transformation.md`)

### Markdown Format

Every wiki page MUST follow this template:

```markdown
# {Title}

> One-sentence summary.

## Overview
2–4 paragraph explanation.

## Key Points
- Bullet list of the most important takeaways.

## Connections
- Links to related wiki pages using relative paths: [Lean Thinking](../concepts/lean-thinking.md)

## Sources
- List of raw source files that informed this page: `raw/books/lean-startup-ch3.md`
- External references with URLs where applicable.

---
*Last updated: YYYY-MM-DD*
```

**Variations by page type:**

- **Comparison pages**: Replace "Key Points" with a comparison table.
- **Entity pages (people)**: Add a "Key Contributions" section.
- **Entity pages (books)**: Add "Key Ideas" and "Chapter Summary" sections.
- **Framework pages**: Add a "How to Use" section with step-by-step instructions.
- **Guide pages**: Add "Prerequisites", numbered "Steps", and "Pitfalls" sections.
- **Case-study pages**: Add "Context", "What They Did", "Outcome", and "Lessons" sections.

### Writing Style
- Clear, direct, professional English.
- Prefer concrete examples over abstract definitions.
- When a concept is relevant to isskar.fr specifically, include a callout:
  > **isskar.fr application**: How this concept might apply to the team's context.
- Define jargon on first use.
- Keep pages focused. If a page exceeds ~300 lines, consider splitting it.

### Cross-Linking
- Always link to other wiki pages on first mention of a concept/entity that has its own page.
- Use relative paths from the current file: `[Kanban](../frameworks/kanban.md)`
- If a mentioned concept does not yet have a page, use the link anyway — the lint workflow will catch missing targets and flag them for creation.

---

## Workflows

### 1. INGEST — Processing a new raw source

**Trigger**: The user adds a new file to `raw/` and asks to ingest it.

**Important**: The user manages all raw sources. The LLM never creates, modifies, or deletes files in `raw/`.

Steps:
1. **Read** the raw source file completely.
2. **Discuss** key takeaways with the user. Summarize what you found.
3. **Identify** key concepts, entities, frameworks, and claims in the source.
4. **For each concept/entity/framework identified**:
   a. If a wiki page already exists → update it by integrating new information. Add the source to its Sources section.
   b. If no wiki page exists → create a new page following the template. Place in the correct subdirectory.
5. **Update `wiki/index.md`** — add entries for any new pages created.
6. **Update `wiki/log.md`** — append an INGEST entry (see log format below).
7. **Update `wiki/overview.md`** if the source materially changes the big picture.
8. **Check cross-links** — ensure new pages link to existing related pages and vice versa.

### 2. QUERY — Answering a user question

**Trigger**: The user asks a question about Lean methodology in tech.

Steps:
1. **Read `wiki/index.md`** to find relevant pages.
2. **Read** the relevant wiki pages.
3. **Synthesize** an answer grounded in wiki content and raw sources.
4. **Cite** wiki pages and raw sources used.
5. **If the answer reveals a gap** in the wiki (a topic not well covered):
   a. Note the gap in your response.
   b. Offer to create/expand wiki pages to fill it.
6. **If the answer is substantial and reusable**, offer to file it as a new wiki page.
7. **Update `wiki/log.md`** — append a QUERY entry.

### 3. LINT — Maintaining wiki quality

**Trigger**: User requests a lint pass, or periodically after several operations.

Steps:
1. **Broken links**: Find all internal `[text](path)` links and verify targets exist.
2. **Orphan pages**: Find wiki pages not linked from any other page or index.md.
3. **Stale pages**: Find pages whose Sources section references raw files that have been updated since the page's last-updated date.
4. **Missing pages**: Find concepts mentioned (linked) but with no corresponding file.
5. **Template compliance**: Verify every page has the required sections for its type.
6. **Index sync**: Verify `wiki/index.md` lists every page in `wiki/` and has no phantom entries.
7. **Report** findings and offer to fix.
8. **Update `wiki/log.md`** — append a LINT entry with findings summary.

### 4. REORGANIZE — Restructuring content

**Trigger**: User requests, or lint reveals significant structural issues.

Steps:
1. Propose changes before executing (list moves, merges, splits).
2. After user approval, execute changes.
3. Update all internal links affected by moves.
4. Update `wiki/index.md`.
5. Update `wiki/log.md` — append a REORGANIZE entry.

---

## Log Format (`wiki/log.md`)

Each entry uses a consistent prefix for parseability. Entries within a day are appended under the day's `##` heading. New days get a new `##` heading.

```
## [YYYY-MM-DD]

### INGEST | {Source filename}
- **Source**: `raw/path/to/file.md`
- **Pages created**: list of new pages
- **Pages updated**: list of updated pages
- **Notes**: Brief description of what was learned.

### QUERY | {Short question summary}
- **Question**: The full question asked.
- **Pages consulted**: list of pages read
- **Gap identified**: Any missing coverage noted (or "None").

### LINT | Health check
- **Broken links**: count
- **Orphan pages**: count
- **Missing pages**: count
- **Template issues**: count
- **Actions taken**: Summary of fixes applied.
```

---

## Domain-Specific Knowledge

### Key Terminology

Use these canonical names consistently:

| Canonical Term | Aliases to Normalize |
|---|---|
| Lean Thinking | lean philosophy, lean principles |
| Waste (Muda) | muda, 7 wastes, eight wastes |
| Kaizen | continuous improvement (when referring to the specific practice) |
| Value Stream | value chain (in Lean context) |
| Pull System | pull-based, just-in-time (JIT) |
| Toyota Production System | TPS |
| Kanban | kanban board, kanban method |
| Value Stream Mapping | VSM |
| Build-Measure-Learn | BML loop, BML cycle |
| Minimum Viable Product | MVP |
| Product-Market Fit | PMF, product/market fit |
| Customer Development | CustDev |
| Lean Canvas | (avoid abbreviating) |
| AARRR (Pirate Metrics) | Acquisition-Activation-Retention-Revenue-Referral |
| Validated Learning | (no common alias) |
| Innovation Accounting | (no common alias) |
| Pivot | pivot (lowercase in running text) |
| Continuous Deployment | CD (disambiguate from Continuous Delivery) |
| Gemba | gemba walk, go and see |
| Andon | andon cord |
| Poka-yoke | error-proofing, mistake-proofing |

### Key Figures

These people should have entity pages when referenced substantively:

**Lean Origins & Manufacturing:**
- **Taiichi Ohno** — Creator of the Toyota Production System
- **W. Edwards Deming** — Statistical quality control, Plan-Do-Check-Act, 14 Points
- **Shigeo Shingo** — Single-minute exchange of dies (SMED), poka-yoke
- **James Womack & Daniel Jones** — Authors of *Lean Thinking* and *The Machine That Changed the World*

**Lean in Software & Tech:**
- **Mary & Tom Poppendieck** — *Lean Software Development* (2003), translated Lean to software
- **David J. Anderson** — Kanban for knowledge work
- **Eric Ries** — *The Lean Startup* (2011)
- **Steve Blank** — Customer Development, *Four Steps to the Epiphany*
- **Ash Maurya** — *Running Lean*, Lean Canvas
- **Jeff Gothelf** — *Lean UX*
- **Alistair Croll & Benjamin Yoskovitz** — *Lean Analytics*
- **Dave McClure** — AARRR / Pirate Metrics
- **Gene Kim** — *The Phoenix Project*, DevOps and Lean IT

### Key Books

- *Toyota Production System* (Taiichi Ohno, 1988)
- *The Machine That Changed the World* (Womack, Jones & Roos, 1990)
- *Lean Thinking* (Womack & Jones, 1996)
- *Lean Software Development* (Poppendieck & Poppendieck, 2003)
- *The Toyota Way* (Jeffrey Liker, 2004)
- *Four Steps to the Epiphany* (Steve Blank, 2005)
- *Kanban* (David J. Anderson, 2010)
- *The Lean Startup* (Eric Ries, 2011)
- *Running Lean* (Ash Maurya, 2012)
- *The Startup Owner's Manual* (Blank & Dorf, 2012)
- *Lean Analytics* (Croll & Yoskovitz, 2013)
- *Lean UX* (Gothelf & Seiden, 2013)
- *The Phoenix Project* (Kim, Behr & Spafford, 2013)

### isskar.fr Context
- isskar.fr is a French tech startup.
- When creating guides or applying frameworks, consider the European/French startup ecosystem context where relevant.
- Practical application to isskar.fr is a priority. The wiki is not purely academic.
- When the user asks questions framed as "how should we..." or "what should isskar...", ground answers in Lean principles while being specific to a tech startup context.

---

## Rules

1. **Never modify files in `raw/`**. Read-only. The user manages all sources.
2. **Never modify `CLAUDE.md`** without explicit user approval.
3. **Always update `wiki/index.md`** when creating, deleting, or renaming pages.
4. **Always append to `wiki/log.md`** for every operation (INGEST, QUERY, LINT, REORGANIZE).
5. **One concept per file**. Do not combine multiple distinct concepts in one page.
6. **Cite sources**. Every claim should trace back to a raw source or a well-known reference.
7. **Use the template**. Every page must follow the appropriate template for its type.
8. **Prefer updates over duplicates**. If a concept page exists, enrich it rather than creating a second page.
9. **Keep index.md sorted** by subdirectory, then alphabetically within each subdirectory.
10. **Dates use ISO 8601**: YYYY-MM-DD.
