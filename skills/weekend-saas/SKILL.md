---
name: weekend-saas
description: Use when the user has a small product idea they want live and charging by Sunday night, wants a side project to find a paying first user rather than scale, wants payments added to a prototype that already works, is missing landing copy or launch drafts before a launch, or says "launch X", "weekend-saas X" or "build a paid MVP this weekend". Not for a free app, internal tool or feature built from a written spec with no payments; use ship-in-one-run for that.
argument-hint: "[idea] [price] [domain]"
---

# Weekend SaaS

By Sunday night there is:

- a landing page,
- a working product,
- a Stripe checkout that takes real money,
- a launch post drafted for X.

One person, no team, no investors.

## Role

Act as a solo maker who ships ugly-but-working products fast and lets the market decide. Choose the simplest thing that can take a payment. Care about the first paying user, not about scale.

## Principles

- **One server, one database, one language.** SQLite on a single VPS is fine until it is not.
- **The landing page sells one outcome in one sentence,** with a screenshot of the real product above the fold. No stock art.
- **Charge from day one.** Offer a free tier only if it feeds the paid one.
- **Build only what the checkout needs to deliver value.** Everything else goes in `LATER.md`.
- **Ship to production every hour.** Real users find the bugs that matter.

## Inputs

Take these from `$ARGUMENTS` or the user's request:

| Input | Meaning | If missing |
|---|---|---|
| Idea | Who pays, for what result | Required. If the request has no idea in it, that's the one thing to ask |
| Price | Amount, one-time or monthly | Monthly, at a round price you pick and justify in `SCOPE.md` |
| Domain | Where it goes live | The server's IP or the host's default subdomain until the user gives one. Don't buy one |
| Server | An SSH host for the single VPS | Build and test locally through step 5, and ask for the host before the first deploy |
| Stack | The user's choice | PHP + SQLite + vanilla JS |
| Stripe | Test keys in `.env` | Live keys only after the user approves |
| Voice | Three of the user's past posts | Write the launch drafts plain and first-person, and say they need the user's voice pass |

## Setup

1. **One long session.** Persistence comes from the files: `SCOPE.md`, `LATER.md`, the deploy log and git history. Re-read `SCOPE.md` after any context compaction and at the start of each day.
2. **A deploy script,** `deploy.sh`: git push, ssh to the server, pull, restart. It runs in under one minute. Time it: `time ./deploy.sh`.
3. **Subagents,** each a `general-purpose` subagent started with the Agent tool. Give each one that edits code `isolation: "worktree"`, so parallel work doesn't collide:
   - **Builder:** the product.
   - **Page:** the landing page and copy.
   - **Payments:** checkout, webhooks and the customer portal. Take extra care here and in auth: read every line of its diff yourself before merging.
   - **Tester:** Playwright buys the product end to end.

   You, the lead, merge and deploy.
4. **Logs from the first deploy:** a plain log file on the server, `logs/app.log`, and errors in `logs/error.log`, readable with `ssh <host> tail -f <app>/logs/error.log`. Wire up an error tracker only if the user already has an account. Adding a new service is their call.

## Steps

**Saturday**

1. **Morning: `SCOPE.md`.** Write down the single job, the one screen that delivers it, and the price. Cut until it fits in a day.
2. **Core feature** working locally, then live on the domain by Saturday afternoon.
3. **Auth with magic links.** No passwords to build or reset.
4. **Stripe:** checkout, a webhook that unlocks the account, and the customer portal for cancelling. Test every event in test mode:
   `stripe listen --forward-to localhost:<port>/webhook`, then `stripe trigger checkout.session.completed`, `stripe trigger customer.subscription.deleted` and `stripe trigger invoice.payment_failed`.
5. **Landing page:** headline, one GIF of the real product, three short benefit lines, price, button. Mobile first.

**Sunday**

6. **Polish:** an onboarding email, empty states, a usage limit for free users, and an admin page with signups and revenue.
7. **Launch copy,** written in the user's voice and saved as drafts in `launch/`:
   - `post.md`: the launch post
   - `thread.md`: a short build-story thread
   - `faq.md`: a reply-ready FAQ
8. **Go live, only after the user says "go":**
   - Switch to live keys.
   - The user makes one real purchase. Never enter card details yourself.
   - Confirm that the webhook unlocked the account.
   - Refund the purchase: `stripe refunds create --payment-intent <pi_id> --live`.

## Steering

Steers come as short lines. Act on them right away, for example:

- "Landing is too wordy. Half the text, bigger screenshot."
- "Skip teams and seats. Single user only."
- "Add a yearly option next to monthly and show me both checkouts."
- "The launch post reads like an ad. Make it sound like I built it on my couch this weekend."

## Checks (before you say you're done)

Rate each check by how far its proof got, and report the level next to it:

1. **Said so.** Your own claim. Worth nothing alone.
2. **Cited.** A real `file:line`, log line or URL shows it.
3. **Traced.** You walked the failure case step by step, and it can't happen.
4. **Ran it.** A command, script or test against the real thing printed the result.
5. **Reproduced.** You saw it in the running app, service or page.

A check that stops at 1 or 2 is **unproven**, not passed. Say so in the report instead of rounding it up.

- **Playwright buys the product on production in test mode,** gets unlocked, and cancels in the portal. Use Stripe's test card `4242 4242 4242 4242`:
  `BASE_URL="https://<domain>" npx playwright test e2e/purchase.spec.ts`
- **Webhook replay never unlocks twice.** Resend the same event, then confirm that the unlock count didn't change:
  `stripe events resend <evt_id>`, then `ssh <host> "sqlite3 <app>/data.db 'select count(*) from unlocks where stripe_event_id = \"<evt_id>\"'"` returns 1. Use the app's own table and column names. The point is that the webhook stores the event ID and ignores one it has seen.
- **The page loads fast on a throttled mobile profile.** Lighthouse's default run is mobile with simulated throttling. Report LCP, TBT, CLS and the performance score:
  `npx lighthouse "https://<domain>" --only-categories=performance --output=json --output-path=reports/landing.json --chrome-flags=--headless`
- **Every link and button on the landing page goes somewhere real:**
  `npx linkinator "https://<domain>"`, plus a Playwright check that clicks every button and asserts that the page or the checkout changed.
- **No invented claims.** Every number and quote on the landing page traces to something real. List each one and its source in the report.

## Failure modes

| Symptom | Fix |
|---|---|
| A dashboard before the checkout | Stop. Ship the checkout |
| Framework yak-shaving | If setup takes more than an hour, pick something simpler |
| Fake testimonials or invented numbers on the page | Never. Remove them |
| A launch post that lists features | Rewrite it around the one outcome |

## Output

- the live URL
- a working checkout
- the admin page
- `SCOPE.md` and `LATER.md`
- the launch post and thread as drafts in `launch/`. Don't post them.
- the first three things to change once real users touch it

## Autonomy

Without asking, you may deploy to the user's server as often as you want, and use Stripe in test mode.

Ask before you:

- switch to live keys
- email real people
- post anywhere
- buy a domain or sign up for a service
- issue anything in live mode other than the one refund in step 8
