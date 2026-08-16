# Grimoire

Open encyclopedia of card and coin magic — authors, techniques, and effects — in English and Italian.

Built with [Hugo](https://gohugo.io/) + [Hextra](https://github.com/imfing/hextra) (docs-style theme: sidebar nav, full-text search), deployed to GitHub Pages via Actions.

## Structure

- `content/en/` and `content/it/` — parallel content trees, one per language. Each has `authors/`, `techniques/`, `effects/`.
- English is the default language and lives unprefixed at `/`; Italian lives under `/it/`.
- Each section's `_index.md` sets `cascade.type = 'docs'` so entries get the sidebar/docs layout — keep that when adding a new section.
- Cross-reference entries with the `ref` shortcode, not hardcoded paths — it resolves to the current language automatically: `{{</* ref "authors/erdnase.md" */>}}`.
- Use `tags` in front matter to group related entries across sections.

## Local dev

```bash
git submodule update --init --recursive   # first clone only
hugo server -D
```

## New entry

```bash
hugo new en/authors/<slug>.md
hugo new it/authors/<slug>.md
# same pattern for techniques/ and effects/
```

Archetypes set `draft = true` — clear it before publishing.
