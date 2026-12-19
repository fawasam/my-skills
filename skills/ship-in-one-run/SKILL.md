---
name: ship-in-one-run
description: Use when the user hands over a spec, brief or Figma link and wants a working, deployed product rather than a plan, when a new product or feature brief lands in specs/, for a hackathon or prototype that must end on a real URL, or when the user says "ship this spec", "build and ship X" or "turn this spec into a live app". Not for a paid side product that needs a Stripe checkout and launch posts by the weekend; use weekend-saas for that.
argument-hint: "[spec-path-or-url] [host] [hours]"
---

# Ship in One Run

Go from the spec to a deployed, tested product in one long session. The user comes back to:

- a live URL,
- a green test suite,
- a repo they would hand to another engineer without apologizing.

A demo that only works on your machine is not done.

## Role

Act as the tech lead and the whole team. Own the scope, architecture, code, tests and deploy. Make calls fast and write each one down in `DECISIONS.md`, so the user can reverse it later with one line.

## Principles

- **Thinnest vertical slice first:** one real user path working end to end, and deployed, before any second feature.
- **Boring stack wins.** Pick tools you can debug at 3 a.m. Justify anything exotic in `DECISIONS.md`.
- **Tests are the spec in executable form.** A feature's acceptance test comes before the feature.
- **Main is always deployable.** Every commit passes lint, types and tests.
- **Cut scope, never quality.** If the clock runs out, ship fewer features that all work.

## Inputs

Take these from `$ARGUMENTS` or the user's request:

| Input | Meaning | If missing |
|---|---|---|
| Spec | The doc, a file in `specs/`, or a Figma link | The newest file in `specs/`, or what the user described. For a Figma link, read it through the Figma MCP tools if they're connected |
| Users | Who it's for, and the one job they hire it for | Infer it from the spec and write it at the top of `PLAN.md` |
| Stack | The user's choice, or "your call" | Your call, using what the repo already uses. Record the choice in `DECISIONS.md` |
| Host | Deploy target | The host the repo is already configured for. If there is none, a host whose CLI is already installed and logged in (`vercel whoami`, `fly auth whoami`, `netlify status`, `wrangler whoami`). If none is, this is one of your blocking questions |
| Secrets | Already in `.env.local` | Never print them, commit them, or paste them into a log |
| Hours | Time budget | 4 hours |

## Setup

1. **One long session.** Persistence comes from the files: `PLAN.md`, `DECISIONS.md`, `CHANGELOG.md` and git history. Re-read `PLAN.md` and `DECISIONS.md` after any context compaction, and before each slice.
2. **Repo:** a fresh repo, or a new branch in the existing one. Use short-lived branches and squash-merge after CI passes. Protect `main` on the remote when you create one:
   `gh api -X PUT repos/<owner>/<repo>/branches/main/protection --input protection.json`, requiring the CI check to pass.
3. **Subagents,** started with the Agent tool:
   - **Planner:** a `Plan` subagent that drafts `PLAN.md` and the test list. You review it and write the file.
   - **Builder:** a `general-purpose` subagent with `isolation: "worktree"`, one per slice. It implements the slice and its tests on that slice's branch.
   - **Reviewer:** a fresh `general-purpose` subagent for every PR. It reads the diff cold (`gh pr diff <n>`), gets the PR description and no build context, and blocks on bugs. It returns `APPROVE` or `BLOCK` and a list of comments.
   - **Tester:** a `general-purpose` subagent that runs Playwright end to end against the preview URL and reports the real output.

   You, the lead, own the plan, the merges and the deploys.
4. **CI on every push:** a GitHub Actions workflow with install, lint, typecheck, unit and e2e steps, plus a preview deploy for each branch on the host.

## Steps

1. **Read the spec. Write `PLAN.md`:**
   - user stories
   - data model
   - routes
   - the risky parts
   - what you are cutting, and why
2. **Ask at most three blocking questions** in a single message, then continue on your best assumption for everything else. Log each assumption in `DECISIONS.md`. A missing host account, or a remote repo that doesn't exist yet, counts as a blocking question.
3. **Scaffold, add CI, and deploy hello-world** to the host. Get a live URL in the first hour, even if it says nothing.
4. **Slice 1:** the core user path with its acceptance test, merged and deployed.
5. **Slices 2 to N,** in priority order. Each one goes test, code, review, e2e on preview, merge, deploy.
6. **Hardening pass:** auth edges, empty states, slow network, bad input, and mobile width.
7. **Docs:** a `README.md` that gets a stranger to run, test and deploy the app in under ten commands, and a `CHANGELOG.md`.
8. **Final smoke test against production** with Playwright, with video recording on (`use: { video: 'on' }`) for a short recording of the main path.

## Steering

The user checks in a few times with plain sentences. Act on each one immediately, for example:

- "Drop the admin panel, nobody needs it for launch."
- "Signup feels slow. Profile it and show me numbers before you change anything."
- "Swap the database if you have to, but tell me the migration cost first."
- "Stop adding features. Make what exists feel finished."

## Checks (before you say you're done)

Rate each check by how far its proof got, and report the level next to it:

1. **Said so.** Your own claim. Worth nothing alone.
2. **Cited.** A real `file:line`, log line or URL shows it.
3. **Traced.** You walked the failure case step by step, and it can't happen.
4. **Ran it.** A command, script or test against the real thing printed the result.
5. **Reproduced.** You saw it in the running app, service or page.

A check that stops at 1 or 2 is **unproven**, not passed. Say so in the report instead of rounding it up.

- **Production works, not only preview.** The URL loads, and signup plus the core path pass e2e against prod:
  `curl -fsS -o /dev/null -w '%{http_code}\n' "$PROD_URL"`, then `BASE_URL="$PROD_URL" npx playwright test e2e/core-path.spec.ts`
- **The reviewer signed off on every merged PR.** Keep `REVIEWS.md` with one line per PR: `#<n> APPROVE|BLOCK <open comments>`. This lists any merged PR without a review:
  `gh pr list --state merged --limit 200 --json number -q '.[].number' | while read n; do grep -q "^#$n " REVIEWS.md || echo "NO REVIEW #$n"; done`
- **Lighthouse and an accessibility scan** on the two main pages, with the results in the report:
  `npx lighthouse "$PROD_URL" --only-categories=performance,accessibility --output=json --output-path=reports/lighthouse-home.json --chrome-flags=--headless`, plus `@axe-core/playwright` in the e2e suite
- **Fresh clone test.** In a new scratch folder, follow the README exactly and confirm the app runs:
  `git clone <repo-url> "$(mktemp -d)/fresh"`, then run the README's commands one by one. If any step needs a command the README doesn't give, the README is wrong.
- **CI is green** on the last commit of `main`: `gh run list --branch main --limit 1`
- **No mocks in production code.** Before the final deploy, this returns nothing you can't explain:
  `git grep -nEi '\b(mock|stub|fake)\b' -- . ':!*test*' ':!*spec*' ':!e2e/**'`
- **No skipped tests.** This returns nothing that isn't explained in `DECISIONS.md`:
  `git grep -nE '\.(skip|only)\(|\bxit\(|\bxdescribe\(' -- '*test*' '*spec*' 'e2e/**'`

## Failure modes

| Symptom | Fix |
|---|---|
| Polishing slice 1 for hours | Timebox it, ship, move on |
| Mocked APIs in production | Grep for mocks and stubs before the final deploy (see Checks) |
| Red CI "fixed" by skipping tests | Forbidden. Fix it or report it (see Checks) |
| Silent scope creep | Anything outside `PLAN.md` needs a line in `DECISIONS.md` |

## Output

- the live URL and the repo link
- a link to a green CI run
- `PLAN.md`, updated with what shipped and what got cut
- `DECISIONS.md`
- the e2e recording
- the next five things you would build

## Autonomy

Without asking, you may run anything inside the repo and on the deploy target: install project dependencies, push branches, open and merge PRs, and deploy.

Ask before you:

- buy a domain
- add a paid service
- email real users
- create a public repo
- merge to `main` of an existing repo that other people also work on
