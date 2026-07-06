# Query Workflow

Use this workflow when the user asks a question against the knowledge base.

The wiki should be consulted before raw sources unless the question is specifically about a raw file or requires verification.

## Steps

1. Read `wiki/index.md`.
2. Identify candidate pages by category, title, and summary.
3. Read the most relevant wiki pages.
4. Read `wiki/contradictions.md` if the question touches claims that may be disputed, stale, or uncertain.
5. Read raw sources only when needed to verify, quote, or deepen a claim.
6. Answer with links to relevant wiki pages and source references.
7. Distinguish source-backed claims from synthesis.
8. State uncertainty and evidence gaps directly.
9. If the answer has durable value, file it under `wiki/questions/` or `wiki/synthesis/`.
10. If new wiki content was created or materially updated, update `wiki/index.md` and append to `wiki/log.md`.

## Durable Answer Criteria

File an answer back into the wiki when it is:

- a comparison likely to be reused
- a synthesis across multiple pages or sources
- a decision record
- a timeline or map
- an answer to a recurring question
- a new conceptual connection
- a correction to an existing claim

## Answer Shape

A good answer should include:

- direct answer first
- relevant wiki links
- source references when claims depend on sources
- uncertainty or contradictions
- suggested follow-up only when useful

## Filing Locations

- Use `wiki/questions/` for named investigations or question-centered pages.
- Use `wiki/synthesis/` for analysis, comparisons, timelines, maps, and compiled answers.
- Update `wiki/concepts/` or `wiki/entities/` when the answer materially changes a concept or entity page.

## Log Format

If wiki content is created or materially updated, use:

```markdown
## [YYYY-MM-DD] query | Question or answer title
```

If the query is answered without wiki changes, a log entry is optional.

## Guardrails

- Do not answer solely from memory when the wiki likely contains relevant context.
- Do not cite unread pages for precise claims.
- Do not file every trivial answer.
- Do not bury durable synthesis in chat history.
