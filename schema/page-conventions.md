# Page Conventions

These rules apply to files under `wiki/`.

## File Naming

Use lowercase kebab-case for wiki pages:

```text
example-concept.md
open-question-about-memory.md
source-title-or-slug.md
```

Prefer descriptive names over dates unless chronology is the main organizing principle.

## Frontmatter

Use YAML frontmatter for wiki pages where it adds structure:

```yaml
---
type: concept
status: seed
created: 2026-07-06
updated: 2026-07-06
tags: []
sources: []
---
```

Common fields:

- `type`: page type, such as `source`, `concept`, `entity`, `question`, `synthesis`, `overview`, `index`, `log`, `registry`, or `template`
- `status`: page maturity or maintenance state
- `created`: ISO date when the page was created
- `updated`: ISO date when the page was last materially changed
- `tags`: simple topical tags
- `sources`: source references that support the page

## Status Values

- `seed`: initial stub or early synthesis
- `draft`: incomplete and not yet stable
- `active`: useful and maintained
- `stale`: may need review because newer information might supersede it
- `archived`: kept for history, not actively maintained

## Link Conventions

Use Obsidian-style wiki links for internal knowledge navigation:

```markdown
[[overview]]
[[concepts/example-concept]]
[[entities/example-organization]]
```

Use ordinary markdown links when the exact file path matters:

```markdown
[Founding idea](../llm-kiwi.md)
[Raw source](../../raw/example.md)
```

## Page Creation Rules

When creating a wiki page:

1. Start from the closest template in `wiki/_templates/`.
2. Add frontmatter.
3. Link related pages.
4. Add source references when claims come from raw sources.
5. Update `wiki/index.md`.
6. Append to `wiki/log.md` when the page is part of a meaningful operation.

## Page Update Rules

When materially updating a wiki page:

1. Update the `updated` date.
2. Preserve useful prior synthesis unless it has been superseded.
3. Mark stale or contradicted claims instead of silently deleting important history.
4. Add or revise cross-links.
5. Update `wiki/contradictions.md` when conflicts or evidence gaps matter.

## Directory Roles

- `wiki/sources/`: source summaries
- `wiki/concepts/`: recurring ideas, frameworks, methods, claims, themes
- `wiki/entities/`: people, organizations, places, products, projects, tools, systems
- `wiki/questions/`: durable questions and investigations
- `wiki/synthesis/`: comparisons, analyses, maps, timelines, decisions, compiled answers
- `wiki/_templates/`: reusable page templates
