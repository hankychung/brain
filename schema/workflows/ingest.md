# Ingest Workflow

Use this workflow when the user asks to process a source from `raw/` into the wiki.

Prefer ingesting one source at a time unless the user explicitly requests batch ingest.

## Inputs

- One raw source path under `raw/`
- Optional user guidance about emphasis, questions, or target domain

## Steps

1. Read `wiki/index.md`.
2. Read this workflow.
3. Read the raw source.
4. Identify source metadata: title, author or creator if present, date if present, source type, and raw path.
5. Extract key claims, evidence, entities, concepts, questions, and possible contradictions.
6. Create or update a source summary under `wiki/sources/` using `wiki/_templates/source.md`.
7. Update relevant concept pages under `wiki/concepts/`.
8. Update relevant entity pages under `wiki/entities/`.
9. Add durable open questions under `wiki/questions/` when the source raises questions worth tracking.
10. Update or create synthesis pages under `wiki/synthesis/` when the source changes the larger picture.
11. Register contradictions, stale claims, or evidence gaps in `wiki/contradictions.md`.
12. Update `wiki/index.md`.
13. Append an entry to `wiki/log.md`.
14. Report changed files, key takeaways, contradictions, and suggested next sources or questions.

## Source Summary Requirements

A source summary should include:

- what the source is
- why it matters
- key claims
- useful evidence
- related concepts
- related entities
- open questions
- contradictions or caveats
- downstream wiki pages updated during ingest

## Log Format

Use:

```markdown
## [YYYY-MM-DD] ingest | Source title
```

Include:

- raw source path
- created pages
- updated pages
- contradictions or evidence gaps
- follow-up questions

## Guardrails

- Do not modify the raw source.
- Do not over-create pages for one-off names or trivial mentions.
- Do not hide contradictions.
- Do not leave the index stale.
- Do not skip the log entry.
