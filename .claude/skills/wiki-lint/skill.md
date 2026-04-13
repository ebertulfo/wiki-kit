---
name: wiki-lint
description: Health-check the project wiki. Scans for orphan pages, stale claims, contradictions, missing pages, and gaps. Use periodically to keep the wiki healthy.
user_invocable: true
---

# Wiki Lint

Periodic health check for the wiki. Identifies issues and offers to fix them.

## Schema

Read `CLAUDE.md` for page conventions and **source path configuration** before proceeding.

## Checks

Run each check and collect findings:

### 1. Orphan Pages
Scan all wiki pages. A page is orphaned if no other page links to it via `[[wikilink]]` (index.md entries don't count — there should be organic links too).

### 2. Broken Links
Find `[[wikilinks]]` that point to pages that don't exist.

### 3. Missing Pages
Scan page content for entity/concept names that are mentioned repeatedly but don't have their own page yet. Suggest which ones deserve a page.

### 4. Stale Claims
Compare source summary pages against their raw sources. Flag any summaries that may be outdated (raw source has been modified more recently than the wiki page's `updated` date).

### 5. Contradictions
Look for pages that make conflicting claims about the same entity or concept.

### 6. Frontmatter Issues
Check every page for:
- Missing required fields (title, type, tags, created, updated)
- Invalid type values
- Empty tags

### 7. Coverage Gaps
Read the **Config** section in `CLAUDE.md` for source paths. Check those locations for documents that have no corresponding source summary page in `sources/`.

## Report

Present findings as a structured report:

```markdown
## Wiki Health Report — YYYY-MM-DD

### Orphan Pages (N)
- [[page]] — no inbound links

### Broken Links (N)
- [[missing-page]] referenced from [[source-page]]

### Missing Pages (N)
- "entity name" mentioned N times, no page exists

### Stale Sources (N)
- [[source-page]] — raw source updated YYYY-MM-DD, wiki page YYYY-MM-DD

### Contradictions (N)
- [[page-a]] says X, [[page-b]] says Y

### Frontmatter Issues (N)
- [[page]] — missing: tags

### Coverage Gaps (N)
- `path/to/doc.md` — no source summary
```

## Fixes

After presenting the report, offer to fix issues:
- Create missing pages (with stub content to be enriched on next ingest)
- Fix broken links (remove or create target page)
- Update stale source summaries (suggest running `/wiki-ingest <source-path>` to trigger re-ingest)
- Fix frontmatter issues
- Add links to orphan pages

Apply fixes, update index and log, commit.
