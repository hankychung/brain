# Principles

These principles instantiate the LLM Wiki pattern from `llm-kiwi.md` for this repository.

## 1. Persistent Compounding Wiki

The wiki is not a temporary answer cache. It is a persistent artifact that should become more useful over time.

Each source, question, synthesis, correction, and contradiction should strengthen the existing structure instead of starting over from raw documents on every query.

## 2. Raw Sources Are The Source Of Truth

Files under `raw/` are curated source material. They are read-only by default.

The LLM may quote, cite, summarize, and analyze raw sources, but must not alter them unless the user explicitly requests a source-file edit.

## 3. The LLM Owns Wiki Maintenance

The user should not have to perform the bookkeeping that makes a knowledge base useful.

The LLM maintains:

- source summaries
- concept pages
- entity pages
- question pages
- synthesis pages
- cross-links
- contradictions
- index entries
- log entries

## 4. Cross-Links Are Knowledge Infrastructure

Links are not decoration. They encode relationships.

When creating or editing a page, add links to relevant source, concept, entity, question, contradiction, and synthesis pages. Prefer links that help future navigation and graph review.

## 5. Contradictions And Uncertainty Are First-Class

Do not hide uncertainty by smoothing over conflicts.

When a new source challenges an existing claim, update the affected page and add an entry to `wiki/contradictions.md`. If the evidence is weak, partial, stale, or ambiguous, say so directly.

## 6. Index And Log Are Mandatory Infrastructure

`wiki/index.md` is the content map. It should help the LLM and the user decide what to read next.

`wiki/log.md` is the chronological operation record. It should help future sessions understand what changed recently and why.

Every meaningful ingest, filed query, synthesis, lint pass, and maintenance action should update the log. Every new or renamed page should update the index.

## 7. Durable Answers Should Be Filed

Some questions produce answers with long-term value: comparisons, explanations, decisions, maps, timelines, or recurring research threads.

Do not leave those only in chat. File them under `wiki/questions/` or `wiki/synthesis/`, then update the index and log.

## 8. Markdown-First, Tool-Optional

The base system should work with ordinary files, Git, and markdown.

Optional tools such as Obsidian, Dataview, Marp, qmd, MCP servers, or embedding search can be added later. Do not make them required for the initial knowledge base.

## 9. Schema Evolves With Practice

The schema is not frozen. If repeated use reveals a better workflow, naming rule, template, or maintenance habit, update the schema so the improvement persists.
