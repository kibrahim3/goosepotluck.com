# DECISIONS.md

## Current State
- **site**: placeholder page in `docs/index.html`; real content pending.
- **hosting**: GitHub Pages, `main` branch, `docs/` folder, custom domain goosepotluck.com. DNS at Porkbun.

## Directory Structure
```
.
|-- DECISIONS.md
|-- README.md
`-- docs/            published site root
    |-- .nojekyll    serve files as-is, no Jekyll build
    |-- CNAME        custom domain (do not delete)
    `-- index.html
```

## Decisions Log
- **2026-12-23 -- [hosting]** Serve with GitHub Pages from `docs/` rather than the repo root, so project notes are not published on the domain. Apex goosepotluck.com is primary; www redirects to it.
