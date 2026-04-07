---
name: wiki-ingest
description: Ingest raw source documents into the project wiki. Use when adding new sources, updating the wiki after doc changes, or bulk-seeding. Accepts a source path or "all" for bulk processing.
user_invocable: true
---

# Wiki Ingest

Processes raw source documents into the wiki — creating source summaries, updating entity/concept pages, and maintaining cross-references.

## Input

The user provides either:
- A specific source path (e.g., `docs/research/some-topic.md`)
- `all` to bulk-ingest every source

## Schema

Read `wiki/CLAUDE.md` for all page conventions, frontmatter format, naming rules, linking style, and **source path configuration** before proceeding.

## Single Source Workflow

1. **Read the raw source document** completely
2. **Create/update source summary** in `wiki/sources/`:
   - Filename: kebab-case derived from source name (e.g., `docs/prd.md` → `wiki/sources/prd.md`)
   - Include: key findings, decisions, data points, open questions
   - Link to raw file: `> Raw: \`path/to/source.md\``
3. **Create or update entity pages** in `wiki/entities/`:
   - For each feature, technology, tool, or domain object mentioned substantively
   - If the page exists, integrate new information (don't duplicate, synthesize)
   - If the page doesn't exist and the entity is significant, create it
4. **Create or update concept pages** in `wiki/concepts/`:
   - For each pattern, principle, or approach mentioned substantively
   - Same create/update logic as entities
5. **Maintain wikilinks**: every entity or concept mentioned in any page should be a `[[wikilink]]` if its page exists
6. **Update `wiki/index.md`**: add entries for any new pages under the correct category
7. **Append to `wiki/log.md`**:
   ```markdown
   ## [YYYY-MM-DD] ingest | Source Title
   - Created: [[page1]], [[page2]]
   - Updated: [[page3]], [[page4]]
   ```

## Bulk Workflow (`all`)

Read the **Config** section in `wiki/CLAUDE.md` for the source paths and processing order. Process each source path in the listed order — each builds on prior pages.

After all sources are ingested, create/update:
- `wiki/synthesis/overview.md` — high-level project synthesis home page

## Quality Checks

Before finishing:
- Every new page has complete frontmatter (title, type, tags, sources, created, updated)
- Every `[[wikilink]]` points to an existing page
- No orphan pages (every page has at least one inbound link from index or another page)
- Source summary pages link back to entity/concept pages they inform

## Commit

Commit all wiki changes together with message: `wiki: ingest <source name>` (or `wiki: initial seed` for bulk).
