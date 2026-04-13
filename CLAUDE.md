# Wiki Kit

This project IS an Obsidian wiki vault. The root directory is the vault. All markdown files except README.md and CLAUDE.md are wiki pages owned by the LLM.

Do not edit wiki pages (sources/, entities/, concepts/, synthesis/, index.md, log.md, overview.md) manually. Use the wiki skills: `/wiki-ingest`, `/wiki-query`, `/wiki-lint`.

---

# Project Wiki

LLM-maintained knowledge base. The wiki synthesizes raw source documents into interlinked markdown pages that compound over time. **The LLM owns all content in the wiki directories — do not edit wiki pages manually.**

## Config

Edit this section for your project:

- **Project:** My Project
- **Sources** (processed in this order for bulk ingest):
  1. `docs/prd.md` — product vision (establishes core entities)
  2. `docs/features/*.md` — feature specs
  3. `docs/research/*.md` — research and explorations
  4. `docs/architecture/*.md` — architecture and technical docs
  5. `docs/brand/*.md` — brand, voice, and copy guidelines
  6. `docs/*.md` — other docs at root level
  7. `feedback/` — user feedback (all `.md` files)
  8. `docs/roadmap.md` — roadmap and backlog
  9. `inbox/` — mixed-format drop zone (see Inbox section below)

## Architecture

- **Raw sources** (paths listed in Config above) — immutable, the wiki reads from them
- **Wiki** (project root: `sources/`, `entities/`, `concepts/`, `synthesis/`) — LLM-generated synthesis layer
- **Schema** (this file) — conventions and workflows

## Page Types

| Type | Directory | Purpose |
|------|-----------|---------|
| source | `sources/` | Summary of one raw document |
| entity | `entities/` | Specific feature, technology, or domain object |
| concept | `concepts/` | Pattern, principle, or approach |
| synthesis | `synthesis/` | Cross-cutting analysis or filed Q&A |

## Frontmatter

Every page requires YAML frontmatter:

```yaml
---
title: Human Readable Title
type: entity
tags: [feature, vision-kit, ocr]
sources: [visionkit-receipt-scanning, parsing-pipeline]
created: 2026-04-06
updated: 2026-04-06
---
```

- `title` — human-readable page name
- `type` — one of: source, entity, concept, synthesis
- `sources` — list of source summary page names this page draws from (omit for source pages)
- `tags` — freeform, lowercase, for Dataview queries
- `created` / `updated` — ISO dates

## Naming & Linking

- **Filenames:** lowercase kebab-case (`receipt-scanning.md`, `dual-ai-ml-pattern.md`)
- **Links:** `[[wikilinks]]` throughout (Obsidian-compatible)
- **Source citations:** `> Source: [[source-name]]` linking to the source summary page, not the raw file
- **Page size:** One entity/concept per page. Split if >500 lines.

## Special Files

- `index.md` — content catalog organized by category (Sources, Entities, Concepts, Synthesis). Each entry: `- [[page-name]] — one-line summary`. Updated on every ingest.
- `log.md` — chronological, append-only record of operations (ingests, queries, lints). Format: `## [YYYY-MM-DD] verb | subject`
- `overview.md` — high-level project synthesis, the wiki's "home page"

## Inbox

The `inbox/` directory is a drop zone for unstructured content. Supported formats:

- `.md`, `.txt` — read directly
- `.url` files or `links.md` — contain URLs to fetch via WebFetch
- Any other text-based file — read as plain text

Inbox items are processed during ingest. After processing, the file is moved to `inbox/processed/` with a date prefix (e.g., `inbox/processed/2026-04-13--original-name.md`). This prevents re-processing while keeping a record.

## Workflows

### Ingest (triggered by `/wiki-ingest`)

1. Read the raw source document
2. Surface key takeaways and discuss with user before writing
3. Create/update a source summary page in `sources/`
4. Create or update entity/concept pages with new information
5. Maintain `[[wikilinks]]` — every entity/concept mentioned should link to its page
6. Update `index.md` with any new pages
7. Append entry to `log.md`
8. Update `synthesis/overview.md` if it exists
9. Commit all changes together

When ingesting multiple sources, process in the order listed in the Config section above.

When re-ingesting a previously processed source, detect changes, discuss with user, and cascade updates to dependent entity/concept pages.

### Query (triggered by `/wiki-query`)

1. Read `index.md` to find relevant pages
2. Read those pages, synthesize an answer with citations
3. File the answer as a new page in `synthesis/` (skip only for trivial single-fact lookups)
4. Update index and log if new page created

### Lint (triggered by `/wiki-lint`)

1. Scan for orphan pages (no inbound `[[wikilinks]]`)
2. Check for stale claims superseded by newer sources
3. Flag contradictions between pages
4. Identify concepts mentioned but lacking their own page
5. Suggest sources worth seeking to fill gaps
6. Report findings, offer to fix

## Raw Source Locations

Defined in the Config section above. Update that section when your project structure changes.
