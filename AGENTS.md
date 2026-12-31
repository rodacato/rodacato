# Working on this repo

This repo is Adrian Castillo's GitHub profile: `README.md` and the screenshots it can use. Projects and the CV live at notdefined.dev (`/projects`, `/cv`), and that site is the source of truth.

| Path | Purpose |
|------|---------|
| `README.md` | GitHub profile: short, public, points to notdefined.dev |
| `assets/<project>/screenshots/` | Project screenshots |

If a local `CLAUDE.local.md` exists, read it too.

## Keeping it consistent

There is no automated sync, on purpose: the data changes a few times a year. The old `.notdefined.yml` + `sync-projects.sh` system was removed; do **not** rebuild it.

Change the canonical place in [`rodacato/notdefined`](https://github.com/rodacato/notdefined) first, then mirror it here:

| What changed | Canonical place | Mirror here |
|---|---|---|
| A flagship project | `src/content/projects/<slug>.md` | Its entry in *What I use every day*, *What I'm learning with* or *Just for fun* |
| A job, a date, the title or the years | `src/data/cv.ts` + `src/data/site.ts` | The header and the *Currently* line |
| Stack, tooling or infra | The stack section in `src/pages/about.astro` | *Tech Stack*, if it is a headline change |

- Link to `notdefined.dev/projects` instead of copying full descriptions, and to `notdefined.dev/cv` instead of keeping a CV here.
- *What I use every day* leads and stays at two or three projects; the rest get one entry each.
- When a fact changes, search both repos for the old value.

## Writing the README

- It sounds like a person. Keep the humor; remove what is generic.
- Every claim can be checked: a link, a pattern, a decision.
- Never stretch a fact to fit a role.
- No placeholder URLs, broken links, links to private repos or "coming soon".
