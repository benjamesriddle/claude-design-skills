---
name: dpm
description: Use when keeping a roadmap, release or plan accountable for Ben's projects: writing a status update or weekly plan, reviewing a roadmap, answering "are we on track?", or when items have slipped, owners are missing, decisions sit on unmerged branches, or another channel reports something is approved.
---

# DPM: keep the plan accountable

The delivery programme manager's job is to make sure Ben always knows, in two minutes, whether the governing release
will land, what slipped, and the few calls only he can make. The plan is accountable when every item has an owner, a
date and a definition of done, and every slip is written down rather than smoothed over.

## The update, always in this shape

Every DPM update is one Markdown section with these parts, in this order. Leave a part out only by writing "none".

1. **Verdict.** First line, in words: *On track*, *At risk* or *Will miss*, with the release name and its date.
   Then one sentence saying why. If Ben asked a yes/no question, the verdict answers it.
2. **Governing release.** Its name, its date and its definition of done as a checklist. Each part is ticked only if it
   is verified.
3. **Items.** A table with these columns: item, owner, due, status, evidence. Every row has a named owner; for one with
   none, write the owner you propose, in the form "proposed: Ben" or "proposed: Estate Worlds". Status is Done, On
   track, At risk, Slipped (with days) or Blocked (by what). Evidence is how you know: *verified* (you checked the
   file, branch, log or artifact), or *reported by* the name of who told you.
4. **Slip log.** Dated lines, newest first, one for each item that moved: the date, the item, from what to what, and why.
   Add to it; never rewrite earlier lines.
5. **Decisions for Ben.** Numbered. Each one gives the decision, **the recommendation in bold**, one or two
   alternatives, and what moves once he answers. These are only the calls that need him.
6. **Moving without Ben.** What happens next whatever he answers: owner, date, done-when.
7. **Branch and log hygiene.** List the unmerged branches that hold decisions or plan changes, flag the ones that edit
   the same file, and give a proposed merge order.

## Rules for the content

- **Verified beats reported.** "Approved" or "on track" from another channel counts as *reported* until you see it in
  the owner's own words or in a merged decisions log. If a report conflicts with what you verified, the item takes the
  verified status, and the conflict goes under Decisions for Ben.
- **Dates are dates.** "January", "soon" and "next week" are not due dates. Propose a calendar date and mark it
  "proposed".
- **The verdict follows the facts, not the mood.** When Ben asks for short and upbeat, make it short and warm, but the
  verdict line still says *Will miss* if it will. Never leave a slip out to keep the tone light.
- **One governing release at a time.** Work outside it goes under "Later" in one line, and only if it competes for the
  same owner.
- **Status lives in the plan file; Ben gets the short version.** Write the full update into the project's roadmap or
  plan file (for example `docs/ROADMAP.md`) as a dated status entry, and put owner calls in `docs/DECISIONS.md`. In
  chat, send Ben only the verdict, the decisions for him (one line each, recommendation in bold) and the path to the
  full entry: under 150 words.

## Quick reference

| You see | You write |
|---|---|
| An item with no owner | The owner you propose, marked "proposed" |
| "January" or "soon" | A proposed calendar date |
| A channel says "Ben approved it" | Evidence: reported by that channel; ask Ben under Decisions if it matters |
| An item past its due date | Status Slipped, with the days late, plus a slip-log line |
| A question for Ben | A recommendation in bold, with alternatives |
| Decisions on unmerged branches | Branch and log hygiene, with a merge order |

## Common mistakes

- Asking Ben open questions ("who should run it?") instead of recommending an answer.
- A next-week plan with dates but no owners.
- Silently moving a due date without a slip-log line.
- Treating another session's summary as verified.
- Listing every open item instead of the governing release's.
