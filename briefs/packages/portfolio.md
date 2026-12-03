# Package: benjaminriddle.com (portfolio repo)

Ben asked for this full package to be run today, alongside the Atelierista and Montausier packages. **Follow `00-shared-rules.md`** (included below this package).

**Context.** The Montausier and Kate Shaw cases were rewritten and approved today (PRs #7 and #8, now on `main`). Diagnose them as they stand now. Earlier findings in `claude-design-skills/briefs/portfolio-case-studies-brief.md` are reference only; some are already addressed.

## P0: do first
**P0-1 · Voice profile.** Every copy item depends on this. Push it early, because the Montausier package also uses it.
```text
/copywriting-kit:brand-voice Build Ben's voice profile from his own writing: src/content/notes/how-ai-turned-me-into-an-accidental-medievalist, what-getting-a-car-towed-taught-me-about-experience-design and turning-taste-into-an-operating-system, plus docs/portfolio-voice-direction.md. Include measured targets (sentence-length range, how often short lines appear, fragment lists, runs of questions), sounds-like / not-like pairs and words to avoid. Save as docs/voice-profile.md and push it on the working branch straight away.
```

**P0-2 · Montausier facts and confidentiality** (report only). These are the current facts on the private partner site; don't copy anything else from it:
- The house is the **Manoir de l'Abbé Michon at Montausier**: built from 1871 on part of the old castle site.
- The **1487 medieval tower is in separate ownership** and is not part of the sale.
- The first use is **whole-house holiday letting only**.
- The photographs record existing conditions in **September 2026**.
- The project **does not own the property**.
```text
/copywriting-kit:copy-proof-check src/content/cases/chateau-de-montausier/index.md against the facts above. Return a claims ledger with accurate rewrites. Also flag anything that hints at investment figures, returns, financing or seller details; those must never appear in the public case. Ask Ben whether the case title and heading should keep "Château de Montausier" or follow the Manoir naming.
```

**P0-3 · The voice of the Montausier and Kate Shaw cases** (report, then apply after approval). Montausier is now 2,226 words, against the handoff target of 800–1,100.
```text
/copywriting-kit:copy-diagnose then /copywriting-kit:copy-edit with docs/voice-profile.md, on both cases as they stand on main. Keep Ben's approved structure and facts. Find what still reads as generic AI prose (lists of three abstract nouns, every sentence the same length, stock phrases) and propose cuts toward the handoff length. Show before/after for the Montausier opening section and one Kate Shaw section first, then stop for Ben's edits.
```

**P0-4 · Images and demos in both cases** (report only).
Apply the image tests and demo standards from Step 4 of `claude-design-skills/briefs/portfolio-case-studies-brief.md` to the current images:
- every image proves a claim in the text next to it;
- it's legible at 390px;
- it's sharp;
- it's labelled honestly;
- it isn't redundant;
- the images alternate kinds of evidence.

Show where each brand system comes from before its applications, and include at least one interaction demo or a legible crop of a key screen. Flag the stock-looking lifestyle image (`l01-run`). Ask Ben which images are AI-assisted and which licences are confirmed.

## P1: high impact
**P1-5 · Homepage and Studio positioning** (report, then apply after approval).
```text
/copywriting-kit:copy-diagnose on the homepage hero, /studio "What I believe" and the services copy. Audience: senior creative, brand and experience leaders, plus hospitality founders. Quote what to fix first and apply the voice doc's test: could another consultancy publish this line unchanged? Then 3 hero headline options with /copy-that-sells:copy-that-sells, written in docs/voice-profile.md.
```

**P1-6 · Check the earlier "approve all" fixes** (fix safe regressions straight away).
```text
/interfaces:interface-review on everything merged since the 1 December interface audit, then /design:accessibility-review on the phone menu, focus rings and the case "On this page" toggle, at 320, 390, 768 and 1440px.
```

**P1-7 · The other 10 case studies.** Do one case at a time: diagnose all 10, then apply them in batches after approval.
```text
/interfaces:better-writing then /copywriting-kit:copy-proof-check on each remaining case. Look for: headings that make an argument, one clear contribution, a decision with its tradeoff, an outcome backed by evidence, and docs/voice-profile.md. Unsupported numbers or claims become questions for Ben.
```

## P2: worthwhile polish
**P2-8 · First-visit motion.** The intro and word cycle take about 9.5 seconds and can't be skipped.
```text
/emil:review-animations on IntroScreen.astro and HeroTrail.astro, then /emil:improve-animations. Target: readable content in under about 2.5s, a way to skip, and full reduced-motion support. Exact durations and easing. Proposal first.
```

**P2-9 · The case template as storytelling** (report only).
```text
Use the refero-design skill on 5 strong designer case studies that mix brand and digital work, then /design:design-critique on /cases/lufthansa at 390 and 1440: pacing, how text and images alternate, how CaseFacts and outcomes are shown. Recommend changes using the existing components.
```

**P2-10 · Methods pages** (rewrite 3 pages as a sample, then wait for approval).
```text
/design:ux-copy and /interfaces:better-writing on the 3 most important method pages, in a thoughtful-facilitator tone (see docs/portfolio-voice-direction.md). Propose a pattern for the 37 pages: problem title, steps and time estimates.
```

## P3: nice to have
**P3-11 · Stress test** (safe fixes allowed).
```text
/emil:break-ui on ProjectCard and the /work grid: long titles, missing covers, long client names, 1 vs 20 cards, filters with no results.
```

**P3-12 · Design rules file.**
```text
/emil:learn-taste Create a root DESIGN.md from today's corrections and docs/portfolio-voice-direction.md: type, color tokens, spacing, motion limits, image-labelling rules and voice pointers.
```
