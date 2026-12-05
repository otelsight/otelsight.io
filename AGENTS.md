# AGENTS.md

Guidance for AI coding agents working on the otelsight.io site.

## What this is

The [otelsight.io](https://otelsight.io) website: an Astro Starlight site with a landing page
(`src/pages/index.astro`) and the otelsight docs. The docs are not written here: they live in
[otelsight/otelsight](https://github.com/otelsight/otelsight) under `docs/` and are copied in at
build time. Contributing rules are in that repository's `CONTRIBUTING.md`.

## Layout

```
astro.config.mjs        Starlight config: sidebar, head, edit links
scripts/sync-docs.mjs   copies docs/ from an otelsight checkout into src/content/docs and public/
src/pages/              landing page, llms.txt
src/components/         Head and PageTitle overrides
src/theme.css, src/styles/
.github/workflows/deploy.yml   build on push, PR, docs-changed dispatch and daily; deploy to Pages
```

## Build

Node 24 (CI); `package.json` engines require 22.23.4 or newer.

```sh
git clone https://github.com/otelsight/otelsight   # or point OTELSIGHT_DIR at a checkout
npm ci && npm run build                             # into dist/
OTELSIGHT_DIR=../otelsight npm run dev              # local preview
```

The checkout needs full git history: each page's "last updated" date is its last commit there.

## Rules

- Never edit the docs here. `src/content/docs/`, `public/assets/` and `public/robots.txt` are
  generated on every build; change `docs/` in otelsight/otelsight instead.
- Packages are pinned to exact versions with `package-lock.json`; Dependabot bumps them. Do not
  use ranges.
- Actions are pinned by commit SHA with the tag in a comment.
- Conventional Commits; PRs are squash merged.
- Do not post AI-generated comments on issues or PRs, do not write PR descriptions for the human
  (ask for each template section and use their words), and disclose substantial AI help with an
  `Assisted-by:` trailer, never `Co-authored-by:`. Same rules as otelsight's AGENTS.md.
- No em or en dashes in copy or comments, as in otelsight.
- No model identifiers in code or copy.
