# spanska8 — Victor's Spanish trainer

Static web app (no build step). `index.html` loads three scripts in order:
`data.js` → `data-kb.js` → `app.js`. All logic reads `DATA.areas`.

## Two sources of vocab — keep them separate

1. **`data.js`** — hand-curated thematic areas (Färger, Veckodagar…). **Edit
   directly** to fix or add curated content. Format: `{ es, sv }` inside
   `words:` / `sentences:` arrays.
2. **`data-kb.js`** — **AUTO-GENERATED, never edit by hand.** Built from
   Victor's KB files `~/victor-kb/school/spanska/vocab_*.md`, one area per file.
   It `push`es its areas onto `DATA.areas`, so `data.js` is never touched by the
   sync.

## Adding Spanish words

- **From Victor's KB:** add/edit a `~/victor-kb/school/spanska/vocab_*.md` file.
  Line format: `- **spanska**: svenska`. First `# heading` becomes the area
  name; `*Datum: YYYY-MM-DD*` is shown in the description. The sync cron picks
  it up automatically (see below), or run it now:
  `python3 ~/.hermes/profiles/2-victor/scripts/spanska-kb-gen.py`
- **Directly in the app:** edit `data.js`.

## After ANY change — always

```bash
cd ~/repos/spanska8
node run-tests.mjs          # must print "... 0 failed" (exit 0)
git add -A && git commit -m "..." && git push
```

Changes only appear in the live app after **commit + push** to
`git@github.com:acke/spanska8.git`.

## Automatic KB → app sync

A `no_agent` cron on the **2-victor** profile runs
`scripts/spanska-kb-sync.sh`: regenerates `data-kb.js`, and if it changed, runs
the tests and commits + pushes. If nothing changed it stays silent. So new KB
vocab flows to the app on its own; you only need the manual steps above when
editing `data.js` by hand.

## Before you push
When asked to push or open a PR, first review everything that would go out, against the target branch.
Check:
- Performance: repeated calls, growing loops, blocking work, missing limits or timeouts. Use the repo's performance tool if it has one.
- Security: input handling, permissions, secrets, new endpoints.
- Docs: is anything now wrong or missing?
- Observability: can someone tell in production whether it works (errors, logs, metrics, analytics)?
- Test spec: how to test it, in which environment, with what special setup (for example VDC).
- PR split: can a part ship or be reverted on its own?
- Feature flag: should this be behind one?
Follow this repo's own rules for PRs, testing and deployment.
Report only what matters or is missing, one line each, with the file. Do not list what passed.
Then ask whether to fix first or push as is. If you found nothing, say so in one line and push.
