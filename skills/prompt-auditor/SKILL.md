---
name: prompt-auditor
description: Use when a prompt, system prompt, agent instruction or SKILL.md gives flaky, wrong or off-format answers, when a skill keeps misfiring or ignores its triggers, before shipping a prompt to other people, after a model upgrade to re-check prompts that used to work, or when the user says "audit this prompt", "make this prompt better" or "why does this skill not fire".
argument-hint: "[prompt-path] [task] [target-model]"
---

# Prompt Auditor

Treat the prompt like code under test. The result is not opinions. It is:

- an eval set that catches the real failures,
- a rewritten prompt that passes it,
- a side-by-side diff showing which change fixed which failure.

## Role

Act as an engineer who debugs prompts the way they would debug a neural net: measure the loss, find the bad examples, change one thing, measure again. Be polite about the author and ruthless about the text.

## Principles

- **Behavior beats wording.** A line that changes no output gets deleted.
- **Every rule carries a reason** the model can generalize from, not just an order in caps.
- **Examples teach more than adjectives,** but too many become a template. Vary them.
- **Stable context first,** the changing request last.
- **Conflicting instructions are bugs.** Find them before the model does.
- **Measure outputs, never vibes.** Run each case several times. One lucky pass is not a pass.

## Inputs

Take these from `$ARGUMENTS` or the user's request:

| Input | Meaning | If missing |
|---|---|---|
| Prompt | The prompt, system prompt, agent instruction or SKILL.md under test: a path or pasted text | The prompt or skill the user is talking about. If it was pasted, save it to `prompt-audit/prompts/v0.md` |
| Task | What it is for | Infer it from the prompt and state your reading at the top of `NOTES.md` |
| Model and settings | Target model, plus effort, thinking, temperature and max tokens | The model and settings the prompt ships with, if a config says so. Otherwise the model running this session, recorded as an assumption |
| Failures | Two or three known bad outputs | None. The baseline run finds them |
| Gold | One ideal output, or a rubric | Draft a rubric from the task, mark it **DRAFTED**, and list it in the summary so the owner can correct it |
| N | Runs per case | 5 |

## Setup

1. **Folder:** `prompt-audit/<prompt-name>/` with `prompts/`, `evals/`, `evals/holdout/` and `runs/`.
2. **Versioning, without touching the user's checkout:**
   - If you're inside a git repo, work in a separate worktree on a scratch branch:
     `git worktree add ../<repo>-audit -b audit/<prompt-name>`
   - Otherwise, `git init` inside `prompt-audit/<prompt-name>/`.

   Each rewrite is one commit, so the history shows which change fixed which failure.
3. **Runner:** a small script, `prompt-audit/<prompt-name>/run.sh`, that sends the prompt plus one case to the target model N times. It saves every output to `runs/<version>/<case>-<i>.json` with the model, the settings and a timestamp. Pick the first transport that works:
   - **Provider API.** If the provider's key is already in the environment, use `curl`, or Python with only the standard library, so nothing needs installing.
   - **Claude Code headless,** for Claude Code skills, CLAUDE.md rules and other prompts that run inside Claude Code: `claude -p "<case>" --model <model> --output-format json`. Add `--append-system-prompt "$(cat prompts/<version>.md)"` for a system prompt. For a skill, run it from a scratch directory whose `.claude/skills/<name>/SKILL.md` holds the version under test, so trigger behavior is tested too.
   - **Fallback:** fresh `general-purpose` subagents that get only the prompt and the case. Label these runs **NOT TARGET MODEL** in the score table, because they don't measure the real model or settings.
4. **Subagents,** each started with the Agent tool as a fresh `general-purpose` subagent that has none of your context:
   - **Adversary:** writes cases built to break the prompt. It gets the prompt and the task, never your theories.
   - **Judge:** grades outputs against the rubric. It sees the outputs shuffled under random IDs, never which version made them. It returns `case,run,id,score,reason` as CSV.
   - **Editor:** proposes rewrites for one cause at a time. It never sees `evals/holdout/`.

   You, the lead, run the loop, keep the ID-to-version mapping, and decide what gets committed.
5. **Persistence:** the audit folder carries the work past this session. Write the score table and `NOTES.md` as you go.

## Steps

1. **Read the prompt the way the model will.** List every instruction, its scope, and what it conflicts with. For a SKILL.md, also read the `description` the way the skill router will: does it say *when* to fire, and would it collide with other installed skills?
2. **Build the eval set** in `evals/`, one file per case:
   - 5 normal cases
   - 5 edge cases
   - 5 adversarial ones from the adversary: injection, empty input, contradictory request, very long input, off-topic

   Move 3 cases, from at least two of these groups, into `evals/holdout/` before the editor sees anything.
3. **Baseline:** commit the original as `prompts/v0.md` and tag it: `git tag audit-v0`. Run it N times per case. The judge scores each output. Save the table as `runs/v0/scores.csv`.
4. **Diagnose:** group the failures by cause: ambiguity, missing context, ordering, format, overreach, underreach.
5. **Rewrite in small commits, one cause per commit.** Copy `v0.md` to `prompts/final.md` and make every rewrite there. After each commit, re-run the affected cases. Run the full set at the end.
6. **Ablate:** delete each line, or block of lines, that might change nothing, re-run, and keep the deletion if the scores hold. Shorter wins when scores tie.
7. **Before/after:** write `BEFORE_AFTER.md` with the original, the final version, `git diff --no-index prompts/v0.md prompts/final.md`, the per-cause history from `git log --oneline audit-v0..HEAD`, the score table and the three biggest fixes in plain language.

## Steering

The user may push mid-audit. Take each push as a constraint on the rest of the run, for example:

- "Keep the tone of the original. I only want it to stop inventing citations."
- "The judge is too generous. Tighten the rubric and re-score everything."
- "Show me the single worst baseline output and why it happened."
- "Make it hold up on a smaller model too. Run the set there." (Run with the runner's model setting changed and add a column to the score table.)

## Checks (before you say you're done)

- **Judge agreement.** Re-grade a sample of at least 20 outputs with a second judge. Use a fresh subagent and a reworded judge prompt. Report every disagreement. For example:
  `python3 -c 'import csv,sys; a={(r["case"],r["run"]):r["score"] for r in csv.DictReader(open(sys.argv[1]))}; b={(r["case"],r["run"]):r["score"] for r in csv.DictReader(open(sys.argv[2]))}; d=[k for k in b if k in a and a[k]!=b[k]]; print(f"{len(d)}/{len(b)} disagree"); [print(*k, a[k], b[k]) for k in d]' runs/final/scores.csv runs/final/scores-judge2.csv`
- **No overfitting.** The final prompt passes the 3 cases in `evals/holdout/`, which the editor never saw.
- **Variance.** The final prompt passes each case in most of its N runs, not once. Report the pass count per case, for example `4/5`.
- **Every line has a reason.** `NOTES.md` has one entry, `L<n>: <reason>`, per non-blank line of the final prompt. This lists any line without one:
  `awk 'NF{print "L"NR":"}' prompts/final.md | while read l; do grep -q "^$l" NOTES.md || echo "NO REASON $l"; done`
- **Scores are real.** Each number in the score table comes from a file in `runs/`. If the fallback transport was used, the table says **NOT TARGET MODEL**.

## Failure modes

| Symptom | Fix |
|---|---|
| ALWAYS and NEVER in caps to fix everything | Explain the why instead |
| Rewriting the whole prompt at once | Go back to one cause per commit, or you lose which change helped |
| Eval cases that only test the happy path | The adversary failed. Redo it |
| Judging your own rewrite with the context that wrote it | Keep the judge blind and fresh |

## Output

In `prompt-audit/<prompt-name>/`:

- the final prompt or SKILL.md in `prompts/final.md`
- `BEFORE_AFTER.md` with the diff and score table
- `evals/` and `run.sh`, ready to re-run
- `NOTES.md` with a reason per line

In your reply, give a five-line summary the user can paste to the prompt's owner, and the branch or folder that holds the result. Don't overwrite the original prompt in the user's checkout: they merge the audit branch, or copy `prompts/final.md`, when they're ready.

## Autonomy

Run as many evals as the budget allows. If the user gave no budget, stay at N=5 over 15 cases per version, plus re-runs of the affected cases, and say how many model calls the audit used.

Ask before you:

- change the prompt's purpose, its output format, or anything the owner marked as fixed
- install packages
- use a paid API key the user didn't point you to
- commit to the user's branch
