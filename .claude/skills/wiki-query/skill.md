---
name: wiki-query
description: Ask questions against the project wiki. Searches the wiki, synthesizes answers with citations, and files answers as new synthesis pages to compound the wiki's knowledge.
user_invocable: true
---

# Wiki Query

Answers questions by searching and synthesizing wiki content. Files answers as synthesis pages by default — the wiki compounds through queries.

## Input

The user provides a question (e.g., "How does feature X work?", "What are the tradeoffs of our architecture?", "Compare approach A to approach B").

## Schema

Read `CLAUDE.md` for page conventions before proceeding.

## Workflow

1. **Read `index.md`** to find relevant pages
2. **Read the relevant pages** — follow `[[wikilinks]]` to gather full context
3. **Synthesize an answer** with citations:
   - Reference wiki pages as `[[page-name]]`
   - Be specific — quote or paraphrase, don't just point
   - Note any gaps or contradictions found
   - Look for cross-cutting connections the user may not have asked about
4. **File as synthesis page by default**: create a new page in `synthesis/`
   - Skip filing ONLY if the answer is a trivial single-fact lookup that a single existing page already answers directly
   - The wiki compounds through queries — most answers add value by connecting pages in new ways
5. **For filed pages**:
   - Descriptive kebab-case filename
   - Full frontmatter with `type: synthesis`
   - Include the original question as a heading
   - Update `index.md` and append to `log.md`
   - Commit with message: `wiki: query — <short question summary>`

## Answer Format

Present the answer directly to the user in conversational markdown. The answer is also filed as a synthesis page — mention it: "Filed as [[page-name]] in the wiki." If the query was trivial and no page was filed, say so briefly.
