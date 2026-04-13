# Wiki Kit

LLM-maintained knowledge base you can drop into any project. Uses Claude Code skills to ingest your docs into an interlinked Obsidian wiki that compounds knowledge over time.

## Quick Start

1. Copy this repo's contents into your project root (or clone it as a subdirectory)
2. Edit `CLAUDE.md` — update the **Config** section with your project name and source paths
3. Run `/wiki-ingest all` to seed the wiki from your docs
4. Open the project root as an Obsidian vault to browse

## Your Job vs. the LLM's Job

| You | The LLM |
|-----|---------|
| Curate raw source documents | Read and extract structure from them |
| Direct the analysis during ingest | Write source summaries, entity pages, concept pages |
| Ask good questions | Synthesize answers across the wiki |
| Review what the wiki produces | Maintain wikilinks, index, and cross-references |
| Decide what matters | Keep pages consistent and up to date |

You bring judgment. The LLM brings thoroughness. The wiki is the compounding artifact between you.

## Usage Guide

### Seeding the wiki for the first time

Drop your docs into the source paths configured in `CLAUDE.md` (default: `docs/`), then:

```
/wiki-ingest all
```

This processes every source in order — foundational docs first (PRD, architecture), then features, research, and so on. The LLM will discuss key takeaways from each source before writing pages.

### Adding a new source

When you have a new document:

```
/wiki-ingest docs/path/to/new-doc.md
```

The LLM reads the doc, surfaces key takeaways, waits for your input, then writes/updates wiki pages. Existing pages get new information integrated — no duplication.

### Using the inbox

For quick drops — messy notes, URLs, transcripts, any text:

1. Drop files into `inbox/`
2. Run `/wiki-ingest inbox/`

The system handles multiple formats:
- `.md` and `.txt` files are read directly
- `.url` files contain a URL to fetch
- `links.md` holds a list of URLs (one per line)
- Other text files are read as plain text

Processed items move to `inbox/processed/` so they don't get re-ingested.

### Asking questions

```
/wiki-query How does feature X relate to Y?
```

The LLM searches the wiki, follows wikilinks for context, and synthesizes an answer with citations. Answers are filed as synthesis pages by default — the wiki grows from your questions too.

Compound questions produce the richest results: "Compare X to Y", "What are the tradeoffs of our architecture?", "How do these three features interact?"

### When sources change

Re-run ingest on the changed source:

```
/wiki-ingest docs/path/to/updated-doc.md
```

The LLM detects what changed, shows you a diff summary, and cascades updates to all affected entity/concept pages.

### Health checks

```
/wiki-lint
```

Run periodically to catch drift. Checks for orphan pages, broken links, stale claims, contradictions, missing pages, frontmatter issues, and coverage gaps. Offers to fix everything it finds.

## Tips

- **Ingest foundational docs first** — PRD and architecture establish the core entities that later sources build on
- **Ask compound questions** — "Compare X to Y" files better synthesis pages than "What is X?"
- **Use the Obsidian graph view** — spot disconnected clusters that need cross-linking
- **Run lint after major ingest batches** — catches issues before they compound
- **Re-ingest when lint flags stale sources** — keeps the wiki current

## How It Works

```
Raw Docs (your source paths)  +  Inbox (inbox/)
                |
            /wiki-ingest
                |
    Source Summaries (sources/)
                |  (extract topics)
    Entities (entities/)  +  Concepts (concepts/)
                |  (synthesize across docs)
    Synthesis (synthesis/)
                |
    Wiki Index (index.md)
```

- **Raw sources** are immutable — the wiki reads from them, never writes back
- **The LLM owns all wiki content** — don't edit wiki pages manually
- **Wikilinks** (`[[page-name]]`) connect everything — Obsidian renders the graph
- **The wiki compounds** — every ingest and query adds to the knowledge base

## Page Types

| Type | Directory | What goes here |
|------|-----------|----------------|
| source | `sources/` | Summary of one raw document |
| entity | `entities/` | A feature, technology, tool, or domain object |
| concept | `concepts/` | A pattern, principle, or approach |
| synthesis | `synthesis/` | Cross-cutting analysis or filed Q&A |

## Skills

| Skill | Command | What it does |
|-------|---------|-------------|
| **Ingest** | `/wiki-ingest` | Process a source doc, `inbox/`, or `all` into wiki pages |
| **Query** | `/wiki-query` | Ask a question, get a cited answer filed as synthesis |
| **Lint** | `/wiki-lint` | Health check — orphans, broken links, stale claims, gaps |

## Configuration

All config lives in `CLAUDE.md` under the **Config** section:

- **Project** — your project name
- **Sources** — ordered list of source paths for bulk ingest

The skills read this config at runtime. Update it when your project structure changes.

## Obsidian Setup

The `.obsidian/app.json` configures:
- Wikilinks (not markdown links)
- Backlinks panel enabled
- Preview mode by default
- Non-wiki directories hidden from file explorer

Open the project root as a vault in Obsidian. The graph view shows all page connections.

## Requirements

- [Claude Code](https://claude.ai/claude-code) with skills support
- [Obsidian](https://obsidian.md) for browsing (optional but recommended)
