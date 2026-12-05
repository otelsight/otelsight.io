# otelsight.io

The website of [otelsight](https://github.com/otelsight/otelsight), served at
[otelsight.io](https://otelsight.io): the landing page and the documentation, built with
[Astro Starlight](https://starlight.astro.build/).

## Where the docs live

The documentation is written in the otelsight repository under
[`docs/`](https://github.com/otelsight/otelsight/tree/main/docs), next to the code it describes.
This repository holds only the site around it: `scripts/sync-docs.mjs` copies those pages in at
build time, so to fix or add a docs page, open a pull request on
[otelsight/otelsight](https://github.com/otelsight/otelsight).

Changes here are for the landing page (`src/pages/index.astro`), the theme, the sidebar
(`astro.config.mjs`) and the build.

## Build locally

You need Node.js 22.23 or newer and a checkout of otelsight with its git history (the page dates
come from it):

```shell
git clone https://github.com/otelsight/otelsight
npm ci
npm run dev     # local preview with live reload
npm run build   # the static site, into dist/
```

The build reads the otelsight checkout from `./otelsight`; set `OTELSIGHT_DIR` to use another path.

## Deployment

`.github/workflows/deploy.yml` builds the site and publishes it to GitHub Pages on every push to
`main`, when otelsight's docs change, and once a day.

## Contributing

See otelsight's [CONTRIBUTING.md](https://github.com/otelsight/otelsight/blob/main/CONTRIBUTING.md).
