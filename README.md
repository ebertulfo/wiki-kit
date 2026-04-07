# Wiki Kit

LLM-maintained knowledge base you can drop into any project. Uses Claude Code skills to ingest your docs into an interlinked Obsidian wiki that compounds knowledge over time.

## Quick Start

1. Copy this repo's contents into your project root (or clone it as a subdirectory)
2. Edit `wiki/CLAUDE.md` — update the **Config** section with your project name and source paths
3. Run `/wiki-ingest all` to seed the wiki from your docs
4. Open `wiki/` as an Obsidian vault to browse

## How It Works

```
Raw Docs (your source paths)
        |
    /wiki-ingest
        |
Source Summaries (wiki/sources/)
        | (extract topics)
Entities (wiki/entities/) + Concepts (wiki/concepts/)
        | (synthesize across docs)
Synthesis (wiki/synthesis/)
        |
Wiki Index (wiki/index.md)
```

- **Raw sources** are immutable — the wiki reads from them, never writes back
- **The LLM owns all wiki content** — don't edit wiki pages manually
- **Wikilinks** (`[[page-name]]`) connect everything — Obsidian renders the graph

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
| **Ingest** | `/wiki-ingest` | Process a source doc (or `all`) into wiki pages |
| **Query** | `/wiki-query` | Ask a question, get a cited answer, optionally file it |
| **Lint** | `/wiki-lint` | Health check — orphans, broken links, stale claims, gaps |

## Configuration

All config lives in `wiki/CLAUDE.md` under the **Config** section:

- **Project** — your project name
- **Sources** — ordered list of source paths for bulk ingest

The skills read this config at runtime. Update it when your project structure changes.

## Obsidian Setup

The `wiki/.obsidian/app.json` configures:
- Wikilinks (not markdown links)
- Backlinks panel enabled
- Preview mode by default
- Strict line breaks

Open `wiki/` as a vault in Obsidian. The graph view shows all page connections.

## Requirements

- [Claude Code](https://claude.ai/claude-code) with skills support
- [Obsidian](https://obsidian.md) for browsing (optional but recommended)
