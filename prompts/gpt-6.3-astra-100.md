# 100 GPT-6.3 Astra Prompts

*To Dominate 2027.* 10 sets × 10 prompts.

Transcribed word for word from the "Unofficial prompt pack by @unicodef1wn", an 11-slide carousel [reposted on X by @1920web1080](https://x.com/1920web1080/status/2134244880150880284). The prompts are as written on the slides, for ChatGPT and Codex. They haven't been adapted for Claude Code.

Swap the [brackets] for your details. The tag after each title is the one on the slide:

- **ChatGPT** or **Codex**: where to use the prompt.
- **Medium** or **High**: the reasoning effort.
- **Persistent ∞**: Codex's Persistent mode.
- **Video / Vision**: needs a video or image input.

## Sets

1. [Setup & Token Savers](#1-setup--token-savers-110) (1–10)
2. [Coding & Debugging](#2-coding--debugging-1120) (11–20)
3. [Overnight Persistent (∞)](#3-overnight-persistent--2130) (21–30)
4. [UI, Design & 3D](#4-ui-design--3d-3140) (31–40)
5. [Video, Audio & PDFs](#5-video-audio--pdfs-4150) (41–50)
6. [Research & Fact-Check](#6-research--fact-check-5160) (51–60)
7. [Content & Viral Growth](#7-content--viral-growth-6170) (61–70)
8. [Business & Money](#8-business--money-7180) (71–80)
9. [Personal OS & Tasks](#9-personal-os--tasks-8190) (81–90)
10. [Career, Study & Logic](#10-career-study--logic-91100) (91–100)

---

## 1. Setup & Token Savers (1–10)

**001 · Cut Token Waste** · *ChatGPT*
```text
Answer in under [N] words. No intro, no recap, no restating my question. Code only where needed.
```

**002 · Write My AGENTS.md** · *Codex*
```text
Read this repo and write a short AGENTS.md: stack, run/test commands, code style, and 5 things to never touch.
```

**003 · Pick the Right Effort** · *Medium*
```text
For this task: [task], tell me if Medium or High effort is enough and why, in 2 lines. Then do it.
```

**004 · Plan Before Tokens** · *Codex*
```text
Before any code, list the files you will touch and the steps. Wait for my OK. Task: [task]
```

**005 · Stop Rule** · *Codex*
```text
Stop when [success condition] is met. Do not refactor, rename, or add features beyond that.
```

**006 · Trim the Context** · *ChatGPT*
```text
Summarize this thread into a 10-line brief I can paste into a fresh chat to keep going on [project].
```

**007 · Custom Instructions** · *ChatGPT*
```text
Write me Custom Instructions: I'm a [role], I want [style], never [pet peeve]. Max 1,200 characters.
```

**008 · Ask Me First** · *Medium*
```text
Ask me up to 3 questions you need answered to do [task] well. Then wait.
```

**009 · Reuse as a Skill** · *Codex*
```text
Turn what we just did into a reusable skill file: trigger, inputs, steps, and checks for [workflow].
```

**010 · Diff Only** · *Codex*
```text
Return only a unified diff for the change. No full file reprints, no explanations unless I ask.
```

## 2. Coding & Debugging (11–20)

**011 · Fix Bug Root Cause** · *High*
```text
Here's the error: [error]. Find the root cause, not the symptom. Show the cause, the fix, and a test that proves it.
```

**012 · Read Unknown Repo** · *Codex*
```text
Map this repo in 15 lines: entry points, data flow, key modules, and where I should edit to add [feature].
```

**013 · Pre-Deploy Review** · *High*
```text
Review this diff like a strict senior dev: bugs, edge cases, security holes. Rank by severity.
```

**014 · Tests for Broken Feature** · *Codex*
```text
Write failing tests for [feature] that reproduce the bug, then fix the code until they pass.
```

**015 · Safe Refactor** · *Codex*
```text
Refactor [file] for readability without changing behavior. Run tests before and after and report both.
```

**016 · Explain This Code** · *Medium*
```text
Explain [function] to a junior dev: what it does, why it's built this way, and one risk in it.
```

**017 · Security Audit** · *High*
```text
Scan [repo/folder] for secrets, injection, auth gaps, and unsafe deps. Give file:line and a fix for each.
```

**018 · Speed It Up** · *Codex*
```text
Profile [endpoint/script], find the 3 slowest parts, and fix the biggest one. Show before/after timing.
```

**019 · Split Into Subagents** · *Codex*
```text
Split [task] into parallel subagents: one for tests, one for code, one for docs. Merge and check at the end.
```

**020 · Clean Dead Code** · *Codex*
```text
Find unused files, functions, and deps in this repo. List them with proof, then remove after my OK.
```

## 3. Overnight Persistent (∞) (21–30)

**021 · MVP by Morning** · *Persistent ∞*
```text
Build a working MVP of [idea] overnight: plan, code, tests, deploy notes. Leave a README of what's done.
```

**022 · Full Test Coverage** · *Persistent ∞*
```text
Work until [repo] has tests for every public function. Fix what fails. Report coverage at the end.
```

**023 · Competitor Deep Dive** · *Persistent ∞*
```text
Research [N] competitors of [product] overnight: pricing, features, reviews. Output one comparison table.
```

**024 · Migrate the Stack** · *Persistent ∞*
```text
Migrate [project] from [old] to [new] step by step. Keep tests green after each step. Log every change.
```

**025 · Redesign the Site** · *Persistent ∞*
```text
Redesign every page of [site] in [style]. Keep content, improve layout and mobile. Screenshot each page.
```

**026 · Bug Backlog Sweep** · *Persistent ∞*
```text
Go through [issue list] one by one. Fix what you can, skip what needs me, and leave a status table.
```

**027 · Docs From Zero** · *Persistent ∞*
```text
Write full docs for [repo]: setup, API reference, examples, FAQ. Check every example actually runs.
```

**028 · Lead List Builder** · *Persistent ∞*
```text
Build a list of [N] [type of companies] with site, contact page, and one fit reason each. CSV output.
```

**029 · Course From Scratch** · *Persistent ∞*
```text
Create a [N]-lesson course on [topic]: lessons, exercises, quizzes, answer keys. One file per lesson.
```

**030 · Morning Report** · *Persistent ∞*
```text
When done, write a 10-line morning report: what's finished, what broke, what needs my decision.
```

## 4. UI, Design & 3D (31–40)

**031 · Screen → Working UI** · *Video / Vision*
```text
Rebuild this screenshot as a working [React/HTML] page. Match spacing and colors. Responsive.
```

**032 · Landing in One Shot** · *High*
```text
Build a landing page for [product] for [audience]: hero, 3 benefits, proof, pricing, FAQ. Single HTML file.
```

**033 · Kill the AI Look** · *High*
```text
Restyle this page so it doesn't look AI-made: real type scale, no gradients, no emoji, tighter copy.
```

**034 · Design System File** · *Codex*
```text
Write a DESIGN.md for [brand]: colors, fonts, spacing, buttons, cards. Then apply it to [page].
```

**035 · Interactive Dashboard** · *High*
```text
Turn this data [paste/CSV] into an interactive HTML dashboard with filters and 4 clear charts.
```

**036 · 3D Product Scene** · *High*
```text
Make a Three.js scene of [object] that rotates on drag, with soft lighting. One HTML file.
```

**037 · Fix UI From Photo** · *Video / Vision*
```text
Here's a screenshot of my broken UI. List what's off (spacing, alignment, contrast) and fix the CSS.
```

**038 · Mobile First Pass** · *Medium*
```text
Make [page] perfect on a 375px phone: tap targets, font sizes, no horizontal scroll.
```

**039 · Animated Explainer** · *High*
```text
Build an HTML animation explaining [concept] in 5 scenes, 30 seconds total, ready to screen-record.
```

**040 · UX Teardown** · *Video / Vision*
```text
Audit this app screen [screenshot] like a UX lead: top 5 friction points and a fix for each.
```

## 5. Video, Audio & PDFs (41–50)

**041 · Video → Steps** · *Video / Vision*
```text
Watch this video and write it as numbered steps with timestamps for each step.
```

**042 · Screen Recording Bug** · *Video / Vision*
```text
Watch this screen recording of the bug. Tell me exactly where it breaks and the likely cause in code.
```

**043 · Call → Action Items** · *Video / Vision*
```text
From this call recording: decisions, action items with owners, open questions. No small talk.
```

**044 · Viral Video Breakdown** · *Video / Vision*
```text
Break down this video second by second: hook, pacing, cuts, text on screen. Why does it hold attention?
```

**045 · Scans → Clean Table** · *Video / Vision*
```text
Turn these scanned pages into one clean table with columns [A, B, C]. Flag anything unreadable.
```

**046 · PDF in 10 Lines** · *ChatGPT*
```text
Summarize this PDF in 10 lines, then list 5 numbers from it with page numbers.
```

**047 · Contract Red Flags** · *High*
```text
Read this contract. List risky clauses, unclear terms, and what to ask before signing. Cite sections.
```

**048 · Lecture → Notes** · *Video / Vision*
```text
Turn this lecture recording into study notes: key ideas, definitions, examples, 5 quiz questions.
```

**049 · Compare Two PDFs** · *ChatGPT*
```text
Compare these two documents. Show what changed, what was removed, and what was added, as a table.
```

**050 · Podcast → Clips** · *Video / Vision*
```text
Find the 5 best 30–60s moments in this audio for short clips. Give timestamps and a hook for each.
```

## 6. Research & Fact-Check (51–60)

**051 · Market in Numbers** · *High*
```text
Size the market for [product] in [country]: users, spend, growth. Give sources and confidence for each number.
```

**052 · Fact-Check This** · *High*
```text
Fact-check every claim in this text. Mark true, false, or unclear, with a source link for each.
```

**053 · Test My Idea** · *High*
```text
Act as a skeptic investor. Give the 5 strongest reasons [idea] fails and what would prove you wrong.
```

**054 · No Made-Up Numbers** · *ChatGPT*
```text
If you are not sure of a fact or number, say "unknown" instead of guessing. Topic: [topic]
```

**055 · Compare Options** · *Medium*
```text
Compare [option A], [B], [C] for [use case] in a table: price, pros, cons, best for. Then pick one.
```

**056 · Source Hunt** · *High*
```text
Find the primary source for this claim: [claim]. Not news rewrites — the original study, filing, or post.
```

**057 · Read 1M Context** · *High*
```text
Here are [N] files. Find every place they contradict each other and quote both sides.
```

**058 · Explain Like a Pro** · *ChatGPT*
```text
Explain [topic] in 3 levels: for a 12-year-old, a student, and an expert. 5 lines each.
```

**059 · Trend Check** · *High*
```text
What changed in [field] in the last 12 months? 7 bullet points, each with a date and source.
```

**060 · Steelman Both Sides** · *Medium*
```text
Give the strongest argument for and against [position]. Then tell me where the real disagreement is.
```

## 7. Content & Viral Growth (61–70)

**061 · 10 Hooks** · *ChatGPT*
```text
Write 10 hooks for a post about [topic]. Under 12 words each. Mix numbers, contrast, and curiosity.
```

**062 · One Idea → 10 Formats** · *ChatGPT*
```text
Turn this idea into 10 formats: post, thread, carousel, short video script, poll, and 5 more. One line each.
```

**063 · Why It Went Viral** · *Medium*
```text
Break down why this post performed: hook, structure, timing, emotion. Give me a template to reuse.
```

**064 · De-AI My Text** · *ChatGPT*
```text
Rewrite this so it sounds human: shorter lines, no clichés, no em dashes, keep my meaning.
```

**065 · 30-Day Content Plan** · *Medium*
```text
Make a 30-day content plan for [niche] on [platform]: topic, format, and hook per day, in a table.
```

**066 · Carousel Script** · *ChatGPT*
```text
Write a [N]-slide carousel on [topic]: slide 1 hook, one idea per slide, last slide a save prompt.
```

**067 · Reply Bait Question** · *ChatGPT*
```text
Suggest 5 questions my audience in [niche] would argue about in the replies. Keep them fair.
```

**068 · Short Video Script** · *ChatGPT*
```text
Write a 30s video script on [topic]: hook in 2s, 3 beats, on-screen text for each beat.
```

**069 · Bio Rewrite** · *ChatGPT*
```text
Rewrite my bio for [platform] in under 160 chars: who I help, with what, and why follow.
```

**070 · Analyze My Posts** · *Medium*
```text
Here are my last [N] posts with stats. What do the top 20% have in common? Give 3 rules.
```

## 8. Business & Money (71–80)

**071 · Find a Real Pain** · *High*
```text
List 10 problems people in [niche] pay to solve. Rank by how much they spend and how often.
```

**072 · Offer in One Line** · *ChatGPT*
```text
Write my offer in one line: who it's for, the result, the timeframe. Give 5 versions.
```

**073 · Price It Right** · *Medium*
```text
Suggest 3 pricing tiers for [product] with what's in each and why. Compare to [competitor].
```

**074 · Cold Email** · *ChatGPT*
```text
Write a cold email to [role] at [company]: one personal line, one result, one easy ask. Under 90 words.
```

**075 · Why No Sales** · *High*
```text
Audit this landing page: why don't visitors buy? Top 5 fixes ranked by impact.
```

**076 · Weekend Launch Plan** · *Medium*
```text
Plan a weekend launch for [product]: Friday to Sunday, hour by hour, with what to post where.
```

**077 · 20 Ad Angles** · *ChatGPT*
```text
Give 20 ad angles for [product]: pain, dream, fear, proof, contrast. One headline each.
```

**078 · Unit Economics** · *High*
```text
Build a simple model for [business]: price, costs, CAC, margin, break-even. Show the formulas.
```

**079 · Email Sequence** · *ChatGPT*
```text
Write a 5-email welcome sequence for [product]: value first, sell in email 4, one CTA each.
```

**080 · Side Hustle Match** · *ChatGPT*
```text
I have [skills], [hours]/week, and [budget]. Suggest 5 side hustles with first-week steps for each.
```

## 9. Personal OS & Tasks (81–90)

**081 · Brain Dump → Plan** · *ChatGPT*
```text
Here's my brain dump: [text]. Sort it into today, this week, later, and drop. Max 3 for today.
```

**082 · Plan My Week** · *ChatGPT*
```text
Plan my week around [fixed events]. Put deep work in the mornings and leave 20% free time.
```

**083 · Inbox Triage** · *ChatGPT*
```text
Sort these emails into reply now, delegate, read later, and ignore. Draft short replies for the first group.
```

**084 · Subscription Audit** · *ChatGPT*
```text
Here are my bank lines: [paste]. Find every subscription, monthly total, and which ones to cancel.
```

**085 · Goal → Habits** · *ChatGPT*
```text
Turn my goal [goal] into 3 daily habits under 15 minutes each, plus a weekly check-in question.
```

**086 · Budget in 5 Minutes** · *ChatGPT*
```text
Make a monthly budget from [income] and [expenses]. Show where I overspend and what to cut first.
```

**087 · Hard Decision** · *Medium*
```text
Help me decide [A vs B]: list factors, weight them with me, and score both. Show the math.
```

**088 · Meal Plan** · *ChatGPT*
```text
Make a 7-day meal plan for [goal] under [budget], with a shopping list grouped by store section.
```

**089 · Evening Review** · *ChatGPT*
```text
Ask me 5 short questions to review my day, then give one thing to change tomorrow.
```

**090 · Trip Planner** · *ChatGPT*
```text
Plan [N] days in [city] for [interests] on [budget]: day-by-day, with travel time between spots.
```

## 10. Career, Study & Logic (91–100)

**091 · Resume for This Job** · *ChatGPT*
```text
Rewrite my resume for this job post: [paste]. Match keywords, show results with numbers, 1 page.
```

**092 · Mock Interview** · *ChatGPT*
```text
Interview me for [role]. One question at a time. After each answer, score it and show a better version.
```

**093 · Salary Talk** · *ChatGPT*
```text
I got an offer of [amount] for [role] in [city]. Write what to say to ask for more, with 2 fallback lines.
```

**094 · First 90 Days** · *Medium*
```text
Make a 90-day plan for my new role as [role]: learn, quick wins, bigger goals, by month.
```

**095 · Learn Anything in 30 Days** · *Medium*
```text
Make a 30-day roadmap to learn [skill] from zero: daily task, free resource, and a project per week.
```

**096 · Quiz Me** · *ChatGPT*
```text
Quiz me on [topic] with 10 questions, hardest last. After I answer, explain only what I got wrong.
```

**097 · Book → Key Ideas** · *ChatGPT*
```text
Give me the 7 key ideas of [book] with one real-life action for each. No summary fluff.
```

**098 · Flashcards** · *ChatGPT*
```text
Turn these notes into 20 flashcards: question on front, short answer on back. Anki-ready CSV.
```

**099 · Check My Logic** · *High*
```text
Find the logical gaps in this argument: [text]. Name each flaw and show a stronger version.
```

**100 · Solve Step by Step** · *High*
```text
Solve [problem] step by step. Check your answer a second way, then tell me how confident you are.
```
