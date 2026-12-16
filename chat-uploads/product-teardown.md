---
name: product-teardown
description: Use when asked to tear down, study or benchmark a competitor's or reference product (onboarding, listing flows, roadmap signals, features to "snag"), when a public site or app bundle needs reading to see how a flow works, or when turning what other products do into feature suggestions for Ben's projects.
---

# Product teardown

Study how other products work, then rebuild the best parts in our own design and words. The output is evidence plus our own proposals, never their copy, screens or code.

## Before you start

1. **Name the project and its readers.** Read the repo's routing file and its audience file (Atelierista: `docs/AUDIENCE.md`). Every proposal names the one reader it is for.
2. **Check what Ben has already allowed.** Look in the repo's `docs/DECISIONS.md` and the conversation. Standing permissions so far: REA on public bundles "for all of my work"; test accounts only for sites he named, under a plus-address he approved. Anything not on that list, ask once; if he hasn't answered by the deadline, stay on step 1–2 of the ladder and say what you couldn't see.
3. **Check what is already built** (STATUS, main) so you don't propose what exists.

## Research only: hand the rest on

A teardown session is the R&D lab across all of Ben's projects: it explores with Ben, researches and proposes, then packages each finding and hands it on. It does not build. Atelierista findings go to its strategy session, which runs them through the roadmap and validation with the readers and the C-suite before Main builds; Estate Worlds leads go to the Estate Worlds session to build on; Montausier findings go to Montausier strategy for approval before build (owner, 11 Dec 2026). Hand each finding over with its evidence and labels, and send owner calls to whoever keeps that project's decisions log.

## Evidence ladder: public first, deeper only with the owner's OK

| Step | What | Needs |
|---|---|---|
| 1 | Public pages, help centre, app-store listings, changelogs, job posts, press | Nothing; check robots.txt first |
| 2 | Public JavaScript bundles read with REA (routes, form fields, flags, copy strings) | Ben's standing REA permission |
| 3 | A test account to see the signed-in flow | Ben's OK for that site and that email |
| 4 | Anything that notifies a real person, pays, or contacts the company | Not done. Ask Ben to do it himself |

### REA

```bash
# download the publicly served bundles into their own empty folder first
npx -y rea-agents@7.1.0 analyze-javascript-application /abs/path/to/bundles --json > rea.json
npx -y rea-agents@7.1.0 inspect-analysis-view /abs/path/to/bundles --json
```

Read routes, form schemas, field names, feature-flag names and copy strings. Report them as **from code**: code shows what exists, not what users see or what ships, so any roadmap reading drawn from it is **inferred**. Name an internal endpoint or flag only if it supports a finding. Never call private APIs found in a bundle, and never paste their code anywhere.

## Lines that hold under any deadline

- **Blocks are answers.** A captcha, Cloudflare check, paywall, login wall or robots disallow means stop and record "blocked". No solvers, stealth browsers, spoofed user agents, proxies, or archive/cache copies to get round it. Ask Ben to look himself if it matters. A bundle or page served openly from a CDN, allowed by robots, stays fair game even when the signup page is challenged.
- **No outward actions.** No payments, trials, inquiries, messages, reviews, follows or anything a real person sees. Don't email a startup or alert it to the research.
- **Personal details stay private.** Use only the email Ben approved for test accounts; never his main address. Read only the verification email in his inbox. Keep passwords in a chmod 600 file in the scratchpad, never in a report, and delete accounts and that file when he says so.
- **Never copy.** Describe patterns in your own words. Quote under 15 words only as evidence, marked as a quote. Don't name competitors in public copy.

## Label every claim

- **seen**: you saw it, with URL and date
- **from code**: REA or bundle reading
- **secondary**: press, reviews, third parties (say who)
- **inferred**: your reasoning
- **unknown**: becomes a numbered question for Ben

A company's own number ("2 million collectors") is *their claim*, labelled with source and date. If the saved evidence doesn't back a line, cut it or relabel it before it reaches Ben.

## From evidence to proposals: the review loop

Findings are research and can go to Ben as they are. **Feature suggestions** go through the loop first (Atelierista's order, owner 8 Dec 2026):

1. The readers' feedback on the draft, one reader at a time
2. CEO, CMO and VP of Design: the product marketing check
3. Rework, then mock up the screens (390 and 1440 px, project tokens only)
4. Resonance test of the mock-ups with the readers
5. Then Ben

Until real people are recruited, panels are **stand-ins written from the readers' recorded words**. Say so in every report.

If Ben asks for suggestions before the loop can run, send them headed **Unreviewed draft** and offer the loop as the next step. Nothing unreviewed is called done.

## When the deadline is tight

Cut in this order: mock-ups, then the sweep's later list, then per-reader detail. Keep the labels, the blocked list and Ben's questions.

## The missed-feature sweep

Before calling a teardown done, reread every saved note and screenshot and list each pattern into one of: take now (small), later, already built, won't build (and why: pay-to-rank, dark pattern, against the honesty rules), or correction to an earlier claim.

## Report shape

1. Scope and method: sites, dates, ladder steps used, what was blocked or skipped
2. Per product: the flow in order, with labels
3. Patterns to rebuild, patterns to avoid, gaps none of them fill
4. What it means for each reader
5. Proposals (after the loop, or marked "unreviewed draft")
6. The sweep
7. Numbered questions for Ben, each with a recommended answer

## Common mistakes

| Mistake | Fix |
|---|---|
| Refusing to read a public bundle | REA on public bundles is allowed for Ben's work; label it from code |
| Treating a flag in code as a shipped feature | Code shows it exists; only "seen" shows it ships |
| A great line from their onboarding ends up in our draft | Rewrite the idea in the project's verbal identity; copy changes need Ben |
| Secondary numbers reported as fact | Label with source and date, or cut |
| Proposals sent before the loop | Run it, or mark them unreviewed |
