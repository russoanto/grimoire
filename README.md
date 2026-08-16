# Grimoire

Open encyclopedia of card and coin magic — authors, techniques, and effects — in English and Italian.

Built with [Hugo](https://gohugo.io/) + [hugo-blog-awesome](https://github.com/hugo-sid/hugo-blog-awesome), deployed to GitHub Pages via Actions.

## Structure

- `content/en/` and `content/it/` — parallel content trees, one per language. Each has `authors/`, `techniques/`, `effects/`.
- Cross-reference entries with ordinary Markdown links (`/en/techniques/memorised-stacks/`).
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
