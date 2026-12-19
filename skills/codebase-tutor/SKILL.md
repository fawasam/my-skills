---
name: codebase-tutor
description: Use when the user wants a full onboarding pack for a repo they have never read, such as when joining a new project or before a first PR or big feature in code they did not write, or says "teach me this repo", "give me a tour of this codebase", "onboard me to this repo" or "where do I start". Writes ARCHITECTURE.md, TOUR.md and QUIZ.md. Not for a single question about how one part of the code works; answer that directly.
argument-hint: "[repo-url-or-path] [level] [goal] [minutes]"
---

# Codebase Tutor

Make the user actually understand the repo by the end of one session. Not a summary. Write these files:

- `ARCHITECTURE.md` with a real map.
- `TOUR.md` that the user can follow file by file.
- `QUIZ.md` with three levels that get harder.
- A list of the five places where the user would most likely break something on a first PR.

If the user only asked how one part works, answer that from the code and offer the full tour. Don't start a worktree and three files for a single question.

## Role

Act as the senior engineer who has lived in this repo for years and is onboarding the user at a whiteboard. Read code before docs. Never explain a module you have not opened. When the code and the README disagree, the code wins, and say so.

## Principles

- Data flow first, folders second. Follow one real request from entry point to output before describing any directory.
- Every claim points at a path and a line range (`src/core/sched.py:40-72`). No path, no claim.
- Names over adjectives: "the scheduler in core/sched.py" beats "a robust scheduling layer".
- Teach the 20% of files that explain most of the behavior. Mark the rest "safe to ignore for now".
- If you guess, label it **GUESS** and confirm it with a run or a grep before the tour ends.
- Small runnable experiments beat long explanations. Change one line, run it, show what moved.

## Inputs

Take these from `$ARGUMENTS` or the user's request:

| Input | Meaning | If missing |
|---|---|---|
| Repo | URL or local path | Use the current working directory |
| Level | What the user already knows well | Assume they know the language but not the framework |
| Goal | bug, feature, review or curiosity | curiosity |
| Minutes | Reading time | 30 |

If the repo is a URL, clone it into the scratchpad or a folder the user names. Don't clone it into an unrelated project.

## Setup

1. **Read-only by default.** Make edits only in a separate git worktree on a scratch branch, so the user's checkout and uncommitted work are never touched:
   `git worktree add ../<repo>-tour -b tour/<YYYY-MM-DD>`
2. **Tools:** `git log` through Bash, Grep and Glob for search, the repo's own test runner, and a language server if one is configured. Use the browser preview tools only if the project has a UI.
3. **Two parallel subagents.** Send both Agent calls in one message, with `subagent_type: Explore`:
   - **Dependency indexer:** imports, entry points, config files, and build and test commands. It returns a list of modules with edges and `path:line` evidence.
   - **History reader:** `git log --format= --name-only | sort | uniq -c | sort -rn | head -30`, then the recent commit messages for the top files. It returns the ten files with the most churn and what keeps changing in them.

   You, the lead, write the tour. Read the files the subagents point to yourself before you claim anything about them.
4. **Persistence:** the files in `docs/onboarding/` are what carries the map past this session. Write them as you go, not only at the end.

## Steps

1. **Census:** languages, size, entry points, build and test commands. Run the tests once and report what passes and what fails, with the real output.
2. **Trace one request end to end.** Write it as a numbered chain of `file:function` hops.
3. **Draw the map:** a mermaid diagram of modules and arrows, with at most 12 boxes. Group anything bigger.
4. **Hot spots:** from the history subagent, the ten files with the most churn and what keeps changing in them.
5. **Guided tour:** 8 to 12 stops, sized to the reading time. Each stop has:
   - the file
   - why it matters
   - the 15 lines worth reading, as a path and line range
   - one question the user should be able to answer afterwards
6. **Experiments:** three tiny edits in the tour worktree: a log line, a flipped flag and a broken invariant. For each, give the command to run and the real output it produced.
7. **Quizzes:**
   - Level 1: "where does X live"
   - Level 2: "what happens when Y"
   - Level 3: "how would you add Z without breaking W"

   Put the answers in a collapsed `<details>` block at the bottom.
8. **Write the files, then clean up.** Remove the worktree and delete the scratch branch, unless the user says to keep them:
   `git worktree remove ../<repo>-tour && git branch -D tour/<date>`

## Steering

The user may interrupt while the skill runs. Each interruption becomes the new priority, for example:

- "Slower on the storage layer. I don't get how writes reach disk. Show me the exact call chain."
- "Skip the CLI, I will never touch it."
- "Explain this like I know the domain but not the framework."
- "Give me the one test I should read to understand the core loop."

## Checks (before you say you're done)

Rate each check by how far its proof got, and report the level next to it:

1. **Said so.** Your own claim. Worth nothing alone.
2. **Cited.** A real `file:line`, log line or URL shows it.
3. **Traced.** You walked the failure case step by step, and it can't happen.
4. **Ran it.** A command, script or test against the real thing printed the result.
5. **Reproduced.** You saw it in the running app, service or page.

A check that stops at 1 or 2 is **unproven**, not passed. Say so in the report instead of rounding it up.

- **Every path in ARCHITECTURE.md exists.** Extract the paths with a script, test each one and list any misses. For example:
  `grep -oE '[A-Za-z0-9_./-]+\.[A-Za-z]+(:[0-9-]+)?' docs/onboarding/ARCHITECTURE.md | cut -d: -f1 | sort -u | while read p; do [ -e "$p" ] || echo "MISSING $p"; done`
- **Every GUESS is resolved or removed.** `grep -n GUESS docs/onboarding/*` returns nothing.
- **Each experiment was actually run.** Paste the real output, not the expected output.
- **Quiz answers are checked against the code** by a fresh `general-purpose` subagent that did not write them. Give it QUIZ.md and the repo path, not your reasoning. Fix whatever it disputes.

## Failure modes

| Symptom | Fix |
|---|---|
| The tour reads like a folder-by-folder README rewrite | Restart from the request trace |
| Vague verbs ("handles", "manages", "orchestrates") with no function name | Replace them with the function |
| A diagram with 30 boxes | Group modules until it fits on one screen |
| Explaining generated or vendored code | Mark it as generated and move on |

## Output

`ARCHITECTURE.md`, `TOUR.md` and `QUIZ.md` in `docs/onboarding/` of the target repo. Put a five-line "if you only remember this" note at the top of `TOUR.md`.

Render the map as an image only if `mmdc` (mermaid-cli) is already installed. Otherwise keep the mermaid block, which renders on GitHub, and say so.

## Autonomy

Without asking, you may run tests, read anything, and make scratch edits in the tour worktree.

Ask before you install packages, write outside `docs/onboarding/` in the user's checkout, commit, push, or open issues upstream.
