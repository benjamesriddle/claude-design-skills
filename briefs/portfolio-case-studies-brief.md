# Brief: Improve the Montausier and Kate Shaw case studies

Paste this into a Claude Code session on the `portfolio` repo.

**Goal:** make both case studies read as clear, argued stories of Ben's judgment that are easy to scan, in the portfolio's voice. Keep the existing design system and case template. This is an editing pass, not a redesign.

**Files**
- `src/content/cases/chateau-de-montausier/index.md` (1,890 words, about 19 visual placements)
- `src/content/cases/kate-shaw/index.md` (1,236 words, 11 visual placements)

**Read these first:** `docs/portfolio-voice-direction.md`, `docs/montausier-case-study-claude-handoff.md`, `docs/portfolio-copy-review.md` and `docs/portfolio-copy-change-log.md`.

---

## Ground rules
1. **Sync first.** Another session may still be applying the "approve all" copy and interface fixes. Pull the latest branch and read the change log before editing, and don't redo or undo those changes.
2. **Never invent evidence.** That means no made-up results, metrics, quotes, clients or timelines. If something is missing, ask Ben. Don't fill the gap.
3. **Montausier stays honest.** The acquisition, restoration, hospitality operation and partnerships are all *proposed or ongoing*. Interior images must stay labelled as design studies.
4. **Work on a new branch.** Show Ben the changes before merging, and don't publish without his approval.

## Ask Ben these questions before writing
1. **Kate Shaw outcomes:** what happened after launch? For example, client work the brand helped win, talks or workshops using the deck kit, how long she has run the site herself, or anything she said about the project.
2. **A project quote from Kate:** the testimonial in `src/data/studio.ts` is about working with Ben at Airbnb, not about this brand project. Is there a quote about this project, or can he ask for one?
3. **Kate's old presence:** does a "before" exist, like her old bio, LinkedIn summary or earlier site, that could be shown next to the new version?
4. **Montausier featuring:** should it stay `featured: 2`?

---

## Step 1: Diagnose (no edits)
Build the site and look at both pages at 390px and 1440px wide. Then run:
- `/design:design-critique` on each rendered page (hierarchy, pacing, whether images and text support each other)
- `/interfaces:better-writing` on both files, measured against the voice direction document. If the **Website Copywriting & Positioning** plugin is installed, run its `copy-diagnose` skill as well.
- `/interfaces:better-interface` on one case page, to cover the shared case template

Combine the results with the findings below into one ranked list, and show it to Ben before editing.

## Step 2: Montausier, what to change
These are findings from a first read; confirm them during diagnosis.

- **Cut it to about 1,000–1,100 words.** The handoff doc sets 800–1,100. At 1,890 it's the longest case on the site.
- **Replace the process headings with argued ones.** "The site visit / The desk research / The creative work / Synthesis and iteration / The deliverables" reads as a chronology, which the handoff doc warns against. Follow the Lufthansa case ("A new role for the travel advisor"): each heading should make a claim. Possible arc: the place sets the purpose → the house becomes the brand → test before building → a website partners can walk through.
- **Lead with the strongest idea:** *the brand comes from the building.* The images that show it (`b04-origin`, house → mark, and `b05-palette`, colors sampled from the site) belong early, not halfway down.
- **Show the key decisions and their tradeoffs.** Two examples:
  - Separating the estate, hospitality, Atelier Montausier and Maison, so later ambitions don't crowd the first offer.
  - Choosing the galleries as the organizing idea.

  Say what each decision ruled out.
- **Combine the repeated hedges.** "Proposed", "subject to" and "not completed" appear in many places. Put one clear status line near the top, keep the labels in captions, and remove the repeats. The last two paragraphs can become a single sentence.
- **Cut to 12–15 visuals.** Candidates to drop:
  - `01b-process` (a generic five-stage diagram, which the handoff doc rules out)
  - `b06-type` (the type specimen; fold the typeface names into a caption)
  - one of the lifestyle pairs
  - either `w02-screens` or `w03-mobile`

  Keep the before/after salon pair, the room-explorer video, origin, palette, seals and stationery/hospitality.
- **Make the AI method one tight paragraph that sets this work apart.** Ben set the questions and built specialist skills, and AI did research and production under his direction. Link to the "Accidental Medievalist" essay instead of re-explaining the method.

## Step 3: Kate Shaw, what to change
The structure is already good: the headings argue a point, the length is sensible and the conviction section is strong. What it lacks is evidence and contrast.

- **Show the result.** The outcomes currently stop at "launched" and "handed over". Add real outcomes from Ben's answers. Without them, sharpen the handoff section instead: what Kate went on to make with the deck kit and guidelines.
- **Show a "before".** Pair one line of the old bio with the new claim (if Ben has the old version), so the voice work is visible instead of described.
- **Prove the voice.** "Positive, confident, curious and grounded" is a list of adjectives. Replace it with one real line of her site copy that demonstrates those qualities.
- **Small fixes:**
  - "Starting in December" needs a year.
  - `01-claim` and `07-symbols` need captions.
  - Check that kateshaw.me still matches the screenshots.
  - Add a project-specific quote only if Ben supplies one.

## Step 4: Visual pass on both pages
- Use the case template's existing components. Apply fixes from Step 1's interface audit only where they relate to these two pages.
- *Optional:* use `refero-design` to compare the pages with 3–5 strong designer case studies, looking at pacing, how images and text alternate, and how outcomes are shown. Adopt patterns only if they fit the current design system.

## Step 5: Verify and hand back
- Build the site and check both pages at 390, 768 and 1440px wide: images, captions, alt text, the room-explorer video and keyboard navigation.
- Report to Ben:
  - word count and visual count before and after, for each case;
  - the new heading lists;
  - a short summary of what changed and why;
  - any questions still unanswered.
- Run `/emil:learn-taste` with Ben's corrections, so his case-study preferences are saved as rules in `docs/portfolio-voice-direction.md` or `DESIGN.md`.

## Done when
- [ ] Montausier is about 1,000–1,100 words with 12–15 visuals and argued headings, and its status is stated once and clearly.
- [ ] Kate Shaw shows at least one real outcome or a before/after, and every claim can be traced to something Ben provided.
- [ ] Both pages pass at 390, 768 and 1440px.
- [ ] The changes are on a branch, Ben has reviewed them, and nothing is published without his approval.
