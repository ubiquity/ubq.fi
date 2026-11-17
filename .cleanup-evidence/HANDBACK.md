# HANDBACK — plan-m-homepage-copy (027-homepage-copy)

- Worker: DeepSeek flash/max, workspace-write/ask. Task complete; no Git commits/pushes/branches/worktrees, no installs/tests/builds/servers, no child workers or background jobs.
- Worktree: `/home/codex/repos/ubiquity/ubq.fi/.codex-worktrees/plan-m-homepage-copy-a5864d2d463`
- Branch: `codex/plan-m-homepage-copy-a5864d2d463`; base `70fa2f1c42d0fcddd0d79be6b121e35e4de3fda2` (verified `git log -1`).
- Source: `ubiquity/ubq.fi` PR #49, head `14f6ee5b7688260d33d62428eaf106b215799ee9`; donor `/home/codex/repos/ubiquity/pr-cleanup-2026/reviews/ubq.fi/evidence/pr49.diff`; report `/home/codex/repos/ubiquity/pr-cleanup-2026/reviews/ubq.fi/REPORT.md`.
- Read before edit: repo has no `AGENTS.md`/`DECISIONS.md`/`CLAUDE.md`; read `/home/codex/.codex/agents/deepseek-harness.md` and `/home/codex/.codex/agents/html-css-house-style.md`. Emil design skill not applied (not in the session skill catalog); copy-only change, no design capability needed — existing markup/`#devpool-overlay` structure untouched.

## Change applied (owned write)

`static/index.html` only, 2 insertions / 2 deletions:

```diff
@@ -237,12 +237,12 @@
           <div id="devpool-overlay">
             <header>
               <h2>Contribute</h2>
-              <aside>Discover the future of DAO work.</aside>
+              <aside>Find paid GitHub tasks and contribute to UbiquityOS.</aside>
             </header>
             <figure>
               <div id="fetch-total-rewards-target"></div>
               <h3
-                ><a href="https://work.ubq.fi/"><input type="button" value="Visit the Open Work Directory" /></a
+                ><a href="https://work.ubq.fi/"><input type="button" value="Explore Open Tasks" /></a
               ></h3>
```

- Markup/layout/style/behavior, `https://work.ubq.fi/` link, `#devpool-overlay` id, and surrounding tags unchanged. No redesign, env/flags, dependencies, tests, or unrelated cleanup.
- Exactness proof: `git rev-parse HEAD:static/index.html` = `78cbb30586eb1481709f7beea04579470e154d8d` (PR pre-image `78cbb30`) and `git hash-object static/index.html` = `e2183f644f08b09ebfe4872683dd98a95b06f541` (PR post-image `e2183f6`); `git diff` is byte-identical to `pr49.diff`.
- `git status --short --branch` shows only `M static/index.html`; `git diff --check` exit 0. Formatter not run (two string replacements).

## Validation commands for primary registration/relay (not run by worker)

No test suite covers static copy; these are the existing supported checks.

1. Spell check — exact existing repo task (deno.json `"cspell"`; CI `.github/workflows/cspell.yml` runs exactly this), glob includes `static/index.html`:

```bash
deno task cspell
```

2. Smallest real served-HTML proof — existing supported tooling only (`deno task serve` -> `serve.ts`, serves `static/` at `/`, read-only; `curl` from host). Run from the worktree root; expected exit 0 (three assertions: new aside, new button value, unchanged link):

```bash
PORT=8137 deno task serve >/tmp/ubq-serve.log 2>&1 & srv=$!; for i in $(seq 1 50); do curl -fsS http://127.0.0.1:8137/ -o /tmp/ubq-served-home.html && break; sleep 0.1; done; kill $srv; grep -qF '<aside>Find paid GitHub tasks and contribute to UbiquityOS.</aside>' /tmp/ubq-served-home.html && grep -qF 'value="Explore Open Tasks"' /tmp/ubq-served-home.html && grep -qF 'href="https://work.ubq.fi/"' /tmp/ubq-served-home.html
```

For `evidence.ts` registration, the same argv is `["bash","-c","PORT=8137 deno task serve >/tmp/ubq-serve.log 2>&1 & srv=$!; for i in $(seq 1 50); do curl -fsS http://127.0.0.1:8137/ -o /tmp/ubq-served-home.html && break; sleep 0.1; done; kill $srv; grep -qF '<aside>Find paid GitHub tasks and contribute to UbiquityOS.</aside>' /tmp/ubq-served-home.html && grep -qF 'value=\"Explore Open Tasks\"' /tmp/ubq-served-home.html && grep -qF 'href=\"https://work.ubq.fi/\"' /tmp/ubq-served-home.html"]` with `cwd: "."`. A plain `grep` of `static/index.html` is not served proof; the server is required. Port 8137 (non-default) chosen to avoid the 8080 default; primary owns host preflight (deno/curl availability, free port).

## Concerns / next action

- None blocking. Contingency: `UbiquityOS` in cspell (words list has `Ubiqui`/`devpool`); no expected issue but command 1 is the registered authority. Optional `deno task knip` is not needed (no code paths change).
- Next action: primary registers/relays the two commands above, then integrates the 2-line diff. PR #49 is already closed; no closure mutation.

Stop reason: assignment complete (edit + exact validation commands identified for relay); no unsafe/repeated-failing/no-progress behavior encountered.
