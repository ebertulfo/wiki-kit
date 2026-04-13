---
name: wiki-ingest
description: Ingest raw source documents into the project wiki. Use when adding new sources, updating the wiki after doc changes, or bulk-seeding. Accepts a source path, "inbox/" for the drop zone, or "all" for bulk processing.
user_invocable: true
---

# Wiki Ingest

Processes raw source documents into the wiki — creating source summaries, updating entity/concept pages, and maintaining cross-references.

## Input

The user provides either:
- A specific source path (e.g., `docs/research/some-topic.md`)
- `inbox/` to process the mixed-format drop zone
- `all` to bulk-ingest every source

## Schema

Read `CLAUDE.md` for all page conventions, frontmatter format, naming rules, linking style, and **source path configuration** before proceeding.

## Single Source Workflow

1. **Read the raw source document** completely
2. **Discuss before writing** — surface key takeaways for the user:
   - Present 5-10 key findings: important facts, decisions, entities, concepts, open questions
   - Highlight anything that contradicts or extends existing wiki content
   - Ask the user: "Anything to adjust, emphasize, or skip before I write the wiki pages?"
   - Wait for user input before proceeding
   - Incorporate the user's guidance into the pages you create
3. **Create/update source summary** in `sources/`:
   - Filename: kebab-case derived from source name (e.g., `docs/prd.md` → `sources/prd.md`)
   - Include: key findings, decisions, data points, open questions
   - Link to raw file: `> Raw: \`path/to/source.md\``
4. **Create or update entity pages** in `entities/`:
   - For each feature, technology, tool, or domain object mentioned substantively
   - If the page exists, integrate new information (don't duplicate, synthesize)
   - If the page doesn't exist and the entity is significant, create it
5. **Create or update concept pages** in `concepts/`:
   - For each pattern, principle, or approach mentioned substantively
   - Same create/update logic as entities
6. **Maintain wikilinks**: every entity or concept mentioned in any page should be a `[[wikilink]]` if its page exists
7. **Update `index.md`**: add entries for any new pages under the correct category
8. **Append to `log.md`**:
   ```markdown
   ## [YYYY-MM-DD] ingest | Source Title
   - Created: [[page1]], [[page2]]
   - Updated: [[page3]], [[page4]]
   ```
9. **Update `synthesis/overview.md`** if it exists:
   - Re-read the current overview page
   - Integrate any new high-level information from this source
   - Don't rewrite from scratch — update the relevant sections
   - If overview.md doesn't exist yet, skip (it's created during bulk ingest)

## Inbox Workflow

When the source path is `inbox/` or a file within `inbox/`:

1. **Scan `inbox/`** for unprocessed items (everything NOT in `inbox/processed/`)
2. **For each item**, determine type:
   - `.md` or `.txt` files: read content directly
   - `.url` files: read the URL from the file, fetch content via WebFetch
   - `links.md`: parse for URLs (one per line or as markdown links), fetch each via WebFetch
   - Other text files: read as plain text
3. **Process each item** through the Single Source Workflow above
4. **Move processed items** to `inbox/processed/` with date prefix:
   `inbox/processed/YYYY-MM-DD--original-filename.ext`

For URL-sourced content, the source summary page should note the URL as its raw source:
`> Raw: <https://example.com/article>`

## Bulk Workflow (`all`)

Read the **Config** section in `CLAUDE.md` for the source paths and processing order. Process each source path in the listed order — each builds on prior pages.

After all sources are ingested, create/update:
- `synthesis/overview.md` — high-level project synthesis home page (created fresh for bulk, incrementally updated for single-source ingests)

## Re-ingest Workflow

When re-ingesting a source that already has a source summary page:

1. **Read the raw source document** completely
2. **Read the existing source summary** page
3. **Detect changes**: compare the raw source against the existing summary
4. **Discuss with user**: present what's new, what changed, what was removed
5. **Update the source summary** — revise, don't rewrite from scratch. Preserve existing structure where content hasn't changed.
6. **Cascade updates to entity/concept pages**: for each entity or concept affected by the changes, update those pages too. Remove claims that are no longer supported; add new information.
7. **Update the `updated` date** in frontmatter of all modified pages
8. **Log the re-ingest**:
   ```markdown
   ## [YYYY-MM-DD] re-ingest | Source Title
   - Changed: brief summary of what changed
   - Updated: [[page1]], [[page2]]
   ```

## Quality Checks

Before finishing:
- Every new page has complete frontmatter (title, type, tags, sources, created, updated)
- Every `[[wikilink]]` points to an existing page
- No orphan pages (every page has at least one inbound link from index or another page)
- Source summary pages link back to entity/concept pages they inform

## Commit

Commit all wiki changes together with message: `wiki: ingest <source name>` (or `wiki: initial seed` for bulk).
