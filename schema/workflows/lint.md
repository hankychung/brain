# Lint Workflow

Use this workflow to health-check the knowledge base.

Linting is not only formatting. It checks whether the wiki is still coherent, navigable, source-supported, and useful.

## Steps

1. Read `wiki/index.md`.
2. Read `wiki/log.md` recent entries.
3. Scan wiki files for pages missing from the index.
4. Identify orphan pages with few or no inbound links.
5. Identify important concepts or entities mentioned repeatedly without their own page.
6. Identify claims that lack source support.
7. Review `wiki/contradictions.md` for unresolved or stale entries.
8. Look for pages marked `stale` or pages with old `updated` dates in active areas.
9. Check whether recent meaningful operations were logged.
10. Produce a lint report and file it under `wiki/synthesis/` when it has durable value.
11. Apply small maintenance fixes when safe, such as index additions or missing links.
12. Append a `lint` or `maintenance` entry to `wiki/log.md` when changes are made.

## Suggested Checks

Use shell tools where helpful:

```bash
rg -n "\[\[" wiki
rg -n "^type:|^status:|^updated:" wiki
rg -n "^## \[" wiki/log.md
```

## Lint Report Sections

A lint report should include:

- summary
- index issues
- link issues
- citation issues
- contradiction issues
- stale pages
- missing pages to consider
- recommended maintenance actions

## Log Format

Use:

```markdown
## [YYYY-MM-DD] lint | Wiki health check
```

or:

```markdown
## [YYYY-MM-DD] maintenance | Short maintenance title
```

## Guardrails

- Do not rewrite large parts of the wiki during lint unless the user asks.
- Do not resolve contradictions by deleting one side without explanation.
- Do not create pages for every passing mention.
- Do not add external tooling as part of lint unless requested.
