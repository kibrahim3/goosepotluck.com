# DECISIONS.md

## Current State
- **site**: coming-soon page in `docs/index.html` (drawing, lowercase text, monospace font); real content pending.
- **hosting**: GitHub Pages, `main` branch, `docs/` folder, custom domain goosepotluck.com. DNS at Porkbun.

## Directory Structure
```
.
|-- AGENTS.md        rules for contributors' AI agents
|-- CLAUDE.md        imports AGENTS.md for Claude Code
|-- DECISIONS.md
|-- README.md
|-- art/             full-size originals; the 32 MB drawing is gitignored (local only)
`-- docs/            published site root
    |-- .nojekyll    serve files as-is, no Jekyll build
    |-- CNAME        custom domain (do not delete)
    |-- index.html
    `-- marco-mcallister-drawing.jpg    1400 px web copy
```

## Decisions Log
- **2026-12-23 -- [hosting] -- Kyrellos** Serve with GitHub Pages from `docs/` rather than the repo root, so project notes are not published on the domain. Apex goosepotluck.com is primary; www redirects to it.
- **2026-12-23 -- [hosting] -- Kyrellos** HTTPS enforced. The certificate was only issued after removing and re-adding the custom domain, because the domain was set before DNS pointed at GitHub.
- **2026-12-23 -- [home] -- Kyrellos** Coming-soon page: Marco McAllister drawing with "goose potluck" above and "coming soon" below, all lowercase. Font is the system monospace stack used by the live pages of kyrellos.com (not the Fraunces/Space Grotesk set in its style guide, which is only used in mockups). White background so the drawing blends in.
- **2026-12-23 -- [assets] -- Kyrellos** Only a 1400 px copy of the drawing is committed; the 13076 x 19330 original stays in `art/`, gitignored, to keep the repo small and the full-resolution art unpublished.
- **2026-12-23 -- [docs] -- Kyrellos** Added `AGENTS.md` so every contributor's agent keeps this log in one format, with the contributor's name on each entry. Existing entries were labeled to match.
