# my-skills

Personal Claude Code skills.

## Skills

| Skill | Use when |
|---|---|
| [codebase-tutor](skills/codebase-tutor/SKILL.md) | You're new to a repo and want a guided tour, a module map, experiments and quizzes, written to `docs/onboarding/` |
| [prompt-auditor](skills/prompt-auditor/SKILL.md) | A prompt or SKILL.md gives flaky, wrong or off-format answers and you want an eval set, a rewrite that passes it, and a before/after diff |
| [ship-in-one-run](skills/ship-in-one-run/SKILL.md) | You have a spec and want a deployed, tested app with a live URL and green CI, not a plan |
| [weekend-saas](skills/weekend-saas/SKILL.md) | You want a small paid product live by Sunday: landing page, product, Stripe checkout and launch drafts |
| [personal-agent](skills/personal-agent/SKILL.md) | You want your own local assistant with file memory, skills as folders, permissioned tools and a phone channel |

## Prompts

Prompt collections to copy and paste. They aren't skills, so there's nothing to install.

| Collection | What's in it |
|---|---|
| [100 GPT-6.3 Astra Prompts](prompts/gpt-6.3-astra-100.md) | 10 sets of 10 one-line prompts: setup and token savers, coding, overnight runs, UI and 3D, video and PDFs, research, content, business, personal tasks, career and study. Written for ChatGPT and Codex. |

## Install

Copy or symlink a skill folder into `~/.claude/skills/` (personal) or `.claude/skills/` (per project):

```sh
ln -s "$PWD/skills/codebase-tutor" ~/.claude/skills/codebase-tutor
```

Or link all of them:

```sh
for s in skills/*/; do ln -s "$PWD/$s" ~/.claude/skills/"$(basename "$s")"; done
```

## Credits

These skills are adapted for Claude Code from the "GPT-6.3 Astra Skill Pack" carousel posted by [@Grow_withAI](https://x.com/Grow_withAI/status/2134263713129791523). The originals are written for Codex. Every slide says "prompt wording arranged by @monokern". The slides credit these authors:

| Skill | Credited on the slide to |
|---|---|
| codebase-tutor | Andrej Karpathy |
| prompt-auditor | Andrej Karpathy |
| ship-in-one-run | Greg Brockman |
| weekend-saas | Greg Brockman |
| personal-agent | Peter Steinberger |

These author attributions are unverified.

The pack's last slide, `install-all` (credited to @monokern), is a Codex installer that copies the five skills and writes `AGENTS.md` routing rules. It isn't adapted here, because the Install section above does that job in Claude Code.

Three later changes are adapted from Lauren Tan's [pstack](https://github.com/cursor/plugins/tree/main/pstack) (MIT):

- The five-level proof ladder in every skill's Checks section comes from pstack's `blast-radius` skill.
- The blinded runs, negative controls, skill-load check and length-bias check in `prompt-auditor` come from pstack's eval playbook.
- The "Not for…" lines in the descriptions follow pstack's practice of keeping a skill from firing on requests that belong elsewhere.

The prompts in `prompts/gpt-6.3-astra-100.md` are from the "Unofficial prompt pack by @unicodef1wn", [reposted on X by @1920web1080](https://x.com/1920web1080/status/2134244880150880284). They are transcribed word for word.
