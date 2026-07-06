# Citation Conventions

The goal of citation is to make claims traceable without adding heavy tooling.

## Source References

Cite raw files with relative markdown links:

```markdown
[Source title](../../raw/source-file.md)
```

If a source page exists under `wiki/sources/`, link both the source summary and the raw file when useful.

## Wiki References

Cite internal wiki pages with Obsidian-style links when browsing is the goal:

```markdown
[[concepts/example-concept]]
```

Use markdown links when exact path clarity matters:

```markdown
[Example concept](../concepts/example-concept.md)
```

## Source-Backed Claims

When a statement depends on a raw source, make the source visible nearby. Good places include:

- a `Sources` section
- a bullet-level citation
- a source list in frontmatter
- a sentence naming the source summary page

## Synthesis Claims

Mark synthesis as synthesis. Do not imply that a conclusion appears directly in a source when it is an inference across multiple sources.

Useful phrases:

- "Synthesis:"
- "The wiki currently suggests..."
- "Inference from the cited sources:"
- "This remains uncertain because..."

## Uncertainty

State uncertainty directly:

- "Source support is weak."
- "The claim appears in one source only."
- "Newer sources may supersede this."
- "The sources disagree."
- "This is an open question."

Record important uncertainty in `wiki/contradictions.md`.

## Prohibited Citation Behavior

- Do not fabricate citations.
- Do not cite a page you have not read during the current operation when precision matters.
- Do not remove source references merely because they are repetitive.
- Do not collapse conflicting claims into a single confident statement.
