# Raw Sources

This directory contains immutable source documents for the Lean in Tech wiki.

## How to add a source

1. Choose the appropriate subdirectory:
   - `books/` — Book excerpts, chapter notes, summaries
   - `articles/` — Blog posts, web articles, newsletters
   - `papers/` — Academic papers, research reports
   - `notes/` — Personal notes, meeting notes, isskar.fr-specific documents
   - `talks/` — Conference talk transcripts, video notes

2. Name the file descriptively in kebab-case:
   - `lean-startup-ch01-vision.md`
   - `paul-graham-do-things-that-dont-scale.md`
   - `isskar-retrospective-2026-q1.md`

3. Use markdown format. Include metadata at the top:
   ```
   # {Title}
   - **Author**: {Name}
   - **Source**: {URL or publication}
   - **Date**: {YYYY-MM-DD}
   - **Type**: book-excerpt | article | paper | note | talk
   ```

4. After adding, ask the LLM to ingest it: "Ingest raw/articles/my-new-article.md"

## Rules
- **Never modify** a file after committing it. If you need to correct something, add a new version.
- The LLM reads these files but never modifies them.
