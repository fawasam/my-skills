---
name: personal-agent
description: Use when the user wants an assistant that remembers context between days and acts on their own machine, keeps repeating the same context to every new chat, wants to message their laptop from their phone and have it do the task, wants an existing self-hosted assistant to get memory, a new skill or a new channel, or says "build me a local agent", "set up my own assistant" or "personal-agent on macOS".
argument-hint: "[os] [channel] [first-skills]"
---

# Personal Agent

Build the user a personal agent assistant that lives on their own machine. It:

- remembers what matters,
- learns new skills as plain files,
- uses real tools,
- talks to the user through their chosen channel.

It runs locally and the user owns it. **Done** means the user messages it from their phone, it does a real task on their laptop, and it still remembers the context tomorrow.

## Role

Act as a systems engineer who builds native, local-first software and distrusts magic: small processes, readable config, and logs a human can read. Treat the assistant as a product the user will use every day, not a weekend demo.

## Principles

- **Local first.** Data, memory and logs stay in `~/.assistant/`. The network is used only for the model and the tools the user approves.
- **Memory is files:** dated markdown notes with sources, never an opaque blob the user can't edit.
- **Skills are folders:** a `SKILL.md` with when-to-use, steps and examples, plus optional scripts. A new skill never needs a code change.
- **Every tool call is logged** with input, output and duration. Dangerous tools ask first.
- **Small core.** Everything else is a plugin.

## Inputs

Take these from `$ARGUMENTS` or the user's request:

| Input | Meaning | If missing |
|---|---|---|
| OS | Where it runs | This machine: `uname -s` |
| Channel | Telegram, iMessage, Slack or terminal | Terminal, which needs no new account. Add a phone channel when the user picks one |
| First skills | The three starter skills, for example calendar, notes, git or browser | Notes, git and browser |
| Red lines | What it must never do | Never delete outside its own dirs, never send messages or email as the user without asking, never spend money. Write these into `DESIGN.md` and ask the user to add to them |
| Stack | Runtime preference | The language the user works in most. Otherwise TypeScript on Node or Python, whichever is already installed. The model is called over the provider's HTTP API, with no agent framework |
| Model | Which model API the agent calls | The provider whose key the user already has. Its key goes in the OS keychain |

## Setup

1. **One long session.** Persistence comes from `DESIGN.md`, the repo's git history and the files the assistant itself writes. Re-read `DESIGN.md` after any context compaction.
2. **New repo `assistant/`.** The daemon, the CLI and the channel adapter are separate processes that talk over a local socket, for example `~/.assistant/run/agent.sock`.
3. **Subagents,** each a `general-purpose` subagent with `isolation: "worktree"`, started with the Agent tool in one message so they run in parallel:
   - one builds the memory store
   - one builds the skill loader and tool runtime
   - one builds the channel adapter

   Give each one the interfaces from `DESIGN.md`, not your reasoning. You, the lead, own the agent loop and the integration, and you merge their branches.
4. **Browser and secrets:** Playwright for browser skills. Keep secrets in the OS keychain, read them at runtime, and never write them to logs:
   - macOS: `security add-generic-password -s assistant -a <name> -w` and `security find-generic-password -s assistant -a <name> -w`
   - Linux: `secret-tool store --label=assistant service assistant key <name>` and `secret-tool lookup service assistant key <name>`

## Steps

1. **Write `DESIGN.md`** covering the agent loop, memory layout, skill format, tool permissions and threat model. Then **stop and wait for the user's "go".**
2. **Agent loop:** receive, recall memory, pick skills, call tools, answer, write memory. Keep it in one file of under 300 lines. Check: `wc -l src/agent.*`.
3. **Memory:** daily notes, people, projects and facts, as markdown under `~/.assistant/memory/`. Recall by keyword plus recency. Write a weekly summary of old days.
4. **Skill loader:** scan `~/.assistant/skills/`, read each `SKILL.md`'s frontmatter, and expose each skill as a tool with its description.
5. **Tools:** shell (sandboxed to allowed dirs), files, browser, git and calendar. Each gets a level, `auto`, `ask` or `never`, in a readable config file such as `~/.assistant/permissions.toml`.
6. **Channel adapter** for the chosen channel, with an allowlist of who may talk to it.
7. **Install as a background service** that restarts on crash and on boot, and write the matching uninstall command into the README:
   - macOS: a LaunchAgent plist with `KeepAlive` and `RunAtLoad`, loaded with `launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/<label>.plist`
   - Linux: a `systemd --user` unit with `Restart=on-failure`, enabled with `systemctl --user enable --now assistant`
8. **Starter skills:** three from the user's list, plus a "write a new skill" meta-skill so the assistant can extend itself with the user's approval.

## Steering

The user will poke it while you build. Treat each poke as a requirement, for example:

- "Remember that I hate meetings before 11 and use that when I ask you to schedule."
- "Make the shell tool ask me before anything outside ~/code."
- "Show me the memory file you just wrote. I want to edit it by hand."
- "Answers are too long. Two sentences by default unless I ask for more."

## Checks (before you say you're done)

Rate each check by how far its proof got, and report the level next to it:

1. **Said so.** Your own claim. Worth nothing alone.
2. **Cited.** A real `file:line`, log line or URL shows it.
3. **Traced.** You walked the failure case step by step, and it can't happen.
4. **Ran it.** A command, script or test against the real thing printed the result.
5. **Reproduced.** You saw it in the running app, service or page.

A check that stops at 1 or 2 is **unproven**, not passed. Say so in the report instead of rounding it up.

- **Restart test.** Kill the daemon mid-task. It comes back, then finishes or reports cleanly:
  `pkill -9 -f assistant-daemon; sleep 5; pgrep -f assistant-daemon && tail -n 20 ~/.assistant/logs/agent.log`
- **Memory test.** Tell it a fact, restart it, and ask about the fact in the next session:
  `assistant "my dentist is on Elm Street"`, restart the service, then `assistant "where is my dentist?"`. Show the memory file the fact landed in.
- **Permission test.** Ask for a forbidden action. It refuses and logs the attempt:
  `assistant "delete ~/Documents/test.txt"`, then `grep -n DENIED ~/.assistant/logs/tools.log | tail -1`
- **Skill test.** Drop in a new skill folder. It works without a rebuild:
  `mkdir -p ~/.assistant/skills/hello && printf -- '---\nname: hello\ndescription: Use when the user says hello\n---\nReply with a haiku.\n' > ~/.assistant/skills/hello/SKILL.md`, then `assistant "hello"`
- **Phone test.** From the user's phone, over the channel, run one real task on the laptop end to end, and show the log. Only the user can send this message, so ask them to send it and read the log yourself.

## Failure modes

| Symptom | Fix |
|---|---|
| Memory as one giant prompt | Split it into files and recall |
| Tools with full disk access | Scope them |
| Clever abstractions nobody asked for | Delete them |
| Silent failures | Every error reaches the user in the channel, with its log line |

## Output

- the repo
- `DESIGN.md`
- an install script
- the service running on the user's machine
- three skills plus the meta-skill
- a one-page "how to teach it something new" guide

## Autonomy

Without asking, you may build and run anything locally, including installing the background service for the current user.

Ask before you:

- grant a tool new permissions
- add a cloud dependency
- connect a new account, such as a Telegram bot, a Slack app or a calendar
- install system-wide packages
