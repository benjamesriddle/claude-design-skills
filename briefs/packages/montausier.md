# Package: Montausier partner site

Ben asked for this full package to be run today, alongside the portfolio and Atelierista packages. **Follow `00-shared-rules.md`** (included below this package).

This site is private, written for investors and partners, and confidential.
- **Copy changes go into `site/COPY_DECK.md` first, then the page.**
- **Follow the release process in `README.md`:** work on a branch, add release notes, open a PR. Don't tag or merge without Ben's approval.
- **Never commit a rebuilt `montausier_case.html` unless it was built with `CASE_PASSWORD` set.** If you can't build it encrypted, leave the built case file unchanged and change only its source.
- **Never send, share or deploy any built file.**

## P0: do first
**P0-1 · Check claims and figures** (report only, before anyone outside sees the site).
```text
/copywriting-kit:copy-proof-check on site/COPY_DECK.md and the Case in brief and investment case copy. Cover every [TBC] item: the Baignes abbey and butter facts, the direct TGV from Paris-CDG, Michon's nephews and the Bardon family, the 1048 and 1214 wording, and the source of "Veloculture". Check every return, shortfall and repayment figure in the copy against the FIGS, scenarios and PRESETS in site/source/business.html, which come from the October 2026 workbook. Ask Ben for the workbook if a figure can only be confirmed against it. Return a claims ledger with accurate rewrites. Then run the advise-french-heritage-hospitality skill on how the proposition and phases are described, and flag anything that overstates permissions, operations or returns.
```

## P1: high impact
**P1-2 · Clarity of the partner pitch** (report only).
```text
/copywriting-kit:copy-diagnose on montausier.html as an investor or founding partner reads it. Does the story move from the house → the idea → rental-only first use → the phases → "Partner" without confusing the near-term rental with the longer vision? Is the ask (founding capital, local care, collaborate) clear and believable? Quote what to fix first. Repeat briefly for the seller-safe build, montausier_vision.html.
```

**P1-3 · Ben's voice in the key sections** (do this last; deck only, after approval).
Get `docs/voice-profile.md` from the benjamesriddle/portfolio repo: the portfolio package creates it first today, on its working branch. Attach the repo read-only if you need to. If it isn't there yet, leave this item until it is.
```text
/copywriting-kit:copy-edit with that voice profile on the COPY_DECK sections Opening, The idea, Our next chapter and A founding conversation. Keep every fact, figure, name and the Manoir naming rules exactly. Change the deck only; show before/after and wait before touching index.html.
```

**P1-4 · Consistent, honest imagery** (report only).
```text
/design:design-critique on the imagery across montausier.html: the September 2026 photographs, the design studies and the Dec 02 mood photos (meadow couple, French table, hydrangea and field interludes). Do they feel like one place and one brand? Do any read as generic stock? Is every image labelled correctly (existing, design study, illustrative)? Recommend what to replace with Ben's own photography, what to relabel, and which licences to confirm.
```

**P1-5 · Performance and motion on phones.** It's a 9.9 MB single file with parallax. Safe fixes are allowed if they don't change the look.
```text
/emil:animation-performance on the parallax interludes and the map, then /interfaces:better-interface on montausier.html at 390px with mid-range phone throttling: time until the first screen is readable, layout shift, scroll jank, reduced motion. Follow with /emil:mobile-native. Include savings on image weight.
```

## P2: worthwhile polish
**P2-6 · Tighten the history timeline into a story** (deck only, after approval).
```text
/copywriting-kit:copy-edit on COPY_DECK §7 History (866 → Today). Keep every date and verified fact, but make it read as a story that builds to "the next stewards". Suggest entries to merge or cut. Then /interfaces:better-typography on the timeline layout.
```

**P2-7 · UX of the room explorer and map** (report, plus safe accessibility fixes).
```text
/design:design-critique and /design:accessibility-review on the room explorer (floor picker, design-study/existing toggle) and the estate map: is it clear what's existing and what's proposed, does it work with a keyboard and on touch, are the labels clear? Then /interfaces:state-machine for the explorer.
```

## P3: nice to have
**P3-8 · Design-system drift** (report only).
```text
/design:design-system Audit site/source/ds.css and design.html against how index.html and business.html actually use them: hard-coded values, unused or duplicate tokens, inconsistent patterns. Then /emil:learn-taste to save any rules Ben confirms.
```
