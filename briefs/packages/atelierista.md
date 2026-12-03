# Package: Atelierista

Ben asked for this full package to be run today, alongside the portfolio and Montausier packages. **Follow `00-shared-rules.md`** (included below this package). `CLAUDE.md`, `DEV_GUIDE.md`'s Design Language Reference and `docs/editorial/VERBAL_IDENTITY.md` always win over any skill's defaults.

**Plugins:** the design-skill plugins were reverted on 2 December (`dfa1c8d`, no reason given). **First, ask Ben** whether to restore them by merging `.claude/settings.json` from branch `claude/admiring-mccarthy-p6weh1`. If he says no, use the account-wide skills, and read any plugin's `SKILL.md` from GitHub when an item names it.

## P0: do first
**P0-1 · Review the new search, pill and Welcome back work** (PRs #171–#173). Fix safe bugs straight away.
```text
/interfaces:interface-review on the work merged in PRs #171–#173 (search box and panel, Discover · Collect · Learn pill, Welcome back, Recently viewed, seller titles), checked against DEV_GUIDE.md's Design Language Reference and the standards of the 1 December interface audit. Then /design:accessibility-review on the search panel: combobox or listbox semantics, keyboard use, returning focus, screen-reader announcement of results and of the Claude fallback.
```

## P1: high impact
**P1-2 · Copy for the new features** (report, then apply after approval).
```text
/interfaces:better-writing on every new string from the search, pill and Welcome back work, checked against VERBAL_IDENTITY (informed, respectful, direct, warm, measured, editorial) and its terminology table. Flag greeting headlines, anything that implies the collector lacks taste, buttons that don't do what they say, and how the Claude fallback is disclosed.
```

**P1-3 · Landing-page positioning** (report, then apply after approval).
```text
/copywriting-kit:copy-diagnose on the landing page (Landing.tsx, docs/editorial/LANDING_COPY.md). Audience: culturally curious people new to collecting. Measure it against VERBAL_IDENTITY's messaging hierarchy (belief → promise "From taste to collection" → proposition → proof → next action). Then /copywriting-kit:copy-proof-check every claim against CONTEXT.md: hypotheses are not validated, and nothing may imply verification Atelierista hasn't done.
```

**P1-4 · Onboarding as a story** (report only).
```text
/design:design-critique on the full onboarding (intro, 11 questions, "What animates your collection", reflections, draft review) at 390 and 1440. Does each step earn its place? Where would someone drop off? Do the reflections make the "editable understanding of you" visible? Then /design:ux-copy on question and reflection wording. Recommend cuts or merges.
```

**P1-5 · Polish Discover and Home** (show the audit and direction first; edit only after approval).
```text
/unslop Discover and Home. Use light-slop polish mode only, taking the direction from DEV_GUIDE.md (museum catalogue, bronze #8B6F47, Cormorant + Inter, art is the hero). Don't change the palette, type or layout. Show the audit and the 5-line direction and wait.
```

## P2: worthwhile polish
**P2-6 · Stress test with realistic art-market data** (safe fixes allowed).
```text
/emil:break-ui on the work card, the work detail buy box and the collection record: very long titles and artist names, non-Latin names, "Untitled" ×20, missing price/dimensions/image, price on request, editions, extreme prices, 0 and 500 results.
```

**P2-7 · Every state of search and the empty states** (for Ben to review).
```text
/interfaces:state-machine for the search panel and Discover results: empty query, recent searches, typing, no results, results across Works/Learn/Check, the Claude fallback loading, slow and failed, offline.
```

**P2-8 · Motion restraint** (proposal only).
```text
/emil:review-animations across src (card flip, onboarding transitions, landing strip, hover scale). Flag motion that competes with the art or slows routine steps, then propose removals with /emil:remove-animations.
```

**P2-9 · A plan to validate the thesis with collectors** (a document only).
```text
/design:user-research Plan 5 interviews and a usability test of onboarding → Discover → Draft an inquiry with culturally curious first-time collectors, tied to the hypotheses in CONTEXT.md §2. Include a screener, an interview guide and task scripts.
```

## P3: nice to have
**P3-10 · Design rules file.**
```text
/emil:learn-taste Save today's corrections as rules, and add a short root DESIGN.md that names DEV_GUIDE.md's Design Language Reference as the locked system, so Hallmark and taste-skill defer to it.
```
