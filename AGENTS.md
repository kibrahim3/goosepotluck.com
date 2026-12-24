# AGENTS.md

Instructions for any AI agent working in this repo, whoever is running it.

## The repo

- `docs/` is the live site. Pushing to `main` publishes it to https://goosepotluck.com.
- Do not delete `docs/CNAME`; it holds the custom domain.
- This repo is public. Keep secrets and private details out of every file, including `DECISIONS.md`.

## DECISIONS.md

**Before you start:** read the Current State and Directory Structure sections. Search the Decisions Log for your topic (for example `grep '\[home\]' DECISIONS.md`) instead of reading all of it.

**When you make a meaningful decision, change direction, or finish a task,** update the file in the same commit as the work:

1. Add an entry to the end of the Decisions Log.
2. Update the matching line in Current State.
3. Update Directory Structure if key files were added, moved, or removed.

### Log entry format

```
- **YYYY-MM-DD -- [area] -- Contributor** What was decided or done, and why.
```

Example:

```
- **2026-12-23 -- [hosting] -- Kyrellos** Serve with GitHub Pages from `docs/` rather than the repo root, so project notes are not published on the domain.
```

- **Contributor** is the person you are working for, not the agent or model. Use the name they go by in earlier entries. If they have none, use the first name from `git config user.name`. If that is unset or unclear, ask them; do not guess.
- **area** is a short lowercase tag. Reuse an existing one when it fits (`hosting`, `home`, `assets`, `docs`).
- The log is append-only, newest last. Never delete or rewrite earlier entries, including other people's. If a decision is reversed, add a new entry that says so.
- If a merge conflict touches the log, keep both sides' entries.
