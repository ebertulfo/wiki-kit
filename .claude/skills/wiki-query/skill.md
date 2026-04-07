---
name: wiki-query
description: Ask questions against the project wiki. Searches the wiki, synthesizes answers with citations, and optionally files valuable answers as new synthesis pages.
user_invocable: true
---

# Wiki Query

Answers questions by searching and synthesizing wiki content.

## Input

The user provides a question (e.g., "How does feature X work?", "What are the tradeoffs of our architecture?", "Compare approach A to approach B").

## Schema

Read `wiki/CLAUDE.md` for page conventions before proceeding.

## Workflow

1. **Read `wiki/index.md`** to find relevant pages
2. **Read the relevant pages** — follow `[[wikilinks]]` to gather full context
3. **Synthesize an answer** with citations:
   - Reference wiki pages as `[[page-name]]`
   - Be specific — quote or paraphrase, don't just point
   - Note any gaps or contradictions found
4. **Assess filing value**: Is this answer worth keeping?
   - Yes if: it's a novel synthesis, comparison, or analysis not already captured
   - No if: it's a simple lookup that the wiki pages already answer directly
5. **If filing**: create a new page in `wiki/synthesis/`
   - Descriptive kebab-case filename
   - Full frontmatter with `type: synthesis`
   - Update `wiki/index.md` and append to `wiki/log.md`

## Answer Format

Present the answer directly to the user in conversational markdown. If a synthesis page was created, mention it: "Filed as [[page-name]] in the wiki."
