# Shared rules for every package

These rules apply to the portfolio, Atelierista and Montausier packages.

## How to run the package today
1. **Sync first.** Pull the latest `main` and read today's merged work and any open PRs, so nothing already approved gets redone or undone.
2. **Phase A: diagnose. Report only, no edits.** Run the report-only items in parallel using subagents, one per item, and merge their findings into a single ranked report.
3. **Phase B: ask Ben once.** Send him one message with the ranked report and every question that blocks a decision, numbered so he can answer in one reply.
4. **Phase C: apply.**
   - **Without waiting:** apply only the *safe fixes*, meaning bugs in accessibility, layout, broken states or performance that don't change the look, the voice or any claim.
   - **Only after Ben approves:** any change to copy, positioning, imagery, design direction or motion feel.
5. **Verify.** Build, check at 390, 768 and 1440px wide, run `/interfaces:interface-review` on the branch, and finish with `/emil:learn-taste` to save Ben's corrections as rules.
6. **Report.** End with what changed, what's waiting on Ben and what was skipped, plus the branch name or PR link.

## Guardrails
- **Branches only.** No merging to `main`, publishing, deploying or sending files without Ben's explicit approval.
- **Approved copy is protected.** If a recommendation conflicts with copy Ben has already approved, propose it and ask. Never overwrite it silently.
- **Never invent facts:** no metrics, quotes, clients, dates or sources. Missing evidence becomes a question for Ben.
- **Keep image labels honest:** existing photograph, proposed design study, mockup, or AI-assisted image. Check with Ben which images are AI-assisted rather than guessing.
- **If a named skill isn't loaded:**
  1. Merge `.claude/settings.json` from branch `claude/admiring-mccarthy-p6weh1`, which declares the interfaces, emil, taste-skill, unslop and hallmark plugins.
  2. Then install them at project scope with `claude plugin marketplace add --scope project <repo>` and `claude plugin install --scope project <plugin>`.
  3. If that isn't possible, read the skill's `SKILL.md` from its GitHub repo and follow it, and say so in the report.

  The account-wide skills (`copywriting-kit:*`, `copy-that-sells`, `design:*`, `refero-design`) should already be available.
- **Hallmark and taste-skill:** only use them if Ben names them. The project's own design language always wins.
