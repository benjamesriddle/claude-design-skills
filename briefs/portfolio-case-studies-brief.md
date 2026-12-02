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

## Step 2: Montausier, rewrite it in Ben's voice
**This is the main job.** Ben's verdict: the Montausier copy reads like ChatGPT and doesn't sound like his essays. Don't just edit sentences. Rewrite the case from its facts, using his sentence structure. Before writing a word, read all of `src/content/notes/how-ai-turned-me-into-an-accidental-medievalist/index.md` and `what-getting-a-car-towed-taught-me-about-experience-design/index.md`. Those essays are the benchmark (`docs/portfolio-voice-direction.md` says so).

### Where the current copy goes wrong
| What it does now | Example |
| --- | --- |
| Lists of three abstract nouns, everywhere | "a purpose that suits the place, that people would value and that could sustain the work the house needs"; "the perspective, sources, steps, deliverables and review criteria" |
| Every sentence the same medium length, with no short lines, questions or turns | Almost the whole case |
| Stock phrases | "waiting for its next chapter", "a remarkable house without a clear role", "into the same picture", "Each round of research and design tested the other", "The result is a rapid prototype…" |
| Deliverable lists in place of decisions | "positioning, copy, visual identity and icons, and built a concept website" (in the summary, the excerpt and the body) |
| Caveats tacked on in a detached tone | "It did not prove premium demand, construction feasibility or an investment-ready acquisition"; the final disclaimer paragraph |
| **The real story is missing** | The case says "Self-initiated" but never says *why*. The essay has the hook: a family-surname search led to Montausier, it was on Airbnb, and then it turned out to be for sale. |

### How Ben actually writes (from the essays)
- **He opens with a concrete scene or a confession,** not a summary: "In the summer of my sabbatical, I did not set out to become an amateur medievalist."
- **He uses one-line paragraphs as turns:** "Then things got strange." / "It was on Airbnb." / "*It was for sale.*" / "Not exactly the closing ritual I had imagined."
- **He lists in fragments, not clauses:** "The room. The lighting. The music." / "*Rudel. Rudellus. Ridel.*"
- **He asks questions in runs,** in the reader's head: "Where do I park? Which door do I enter? Am I early?"
- **He names specifics instead of categories:** the Gibbes Museum, a $250 fine, Geoffrey Ridel, Sauvignon blanc.
- **He turns a story into a principle, then stops:** "Coherence is not evidence." / "I had designed an event. I had not designed everything someone had to move through in order to participate in it."
- **His humor is dry and sometimes at his own expense:** "So I did what every great researcher apparently does in 2026. I opened ChatGPT."
- **He puts uncertainty inside the story,** as part of his method, instead of adding it as a disclaimer.
- **He uses italics for emphasis** and for questions he's asking himself.

### What to do
1. **Open with the origin story** in 3–5 lines, taken from the essay. Then pivot to the question the case is really about, something like *what is a house like this actually for?* Link to the essay for the full version.
2. **Use the essay's *know / infer / imagine* method as the case's spine.** What the site visit and documents *showed*, what the research suggested was *reasonable to infer* (audience, demand, regional pull) and what the design work *imagined* (brand, room studies, website). This turns all the caveats into the method itself: the "proposed" labels become the *imagine* layer, not repeated warnings.
3. **Write headings that make a point,** as the essays do ("The machine was very good at getting lost"), not process labels.
4. **Let the house supply the details.** The green man over the doorway, the gallery arches, walnut and oak in midsummer, slate from the turret. One specific detail beats three abstract nouns.
5. **Vary sentence length on purpose.** Each section should have at least one short line that turns or lands the point.
6. **Keep the humor occasional and earned by the project,** like one raised eyebrow per section at most. Don't force jokes.
7. **Test every sentence:** could another consultancy publish it unchanged? If so, rewrite it with a specific fact or decision. This test comes from `docs/portfolio-voice-direction.md`.

**Things that must not change:** the facts, the proposed/ongoing status, the credit for AI-assisted work and the image labels. The rewrite changes the voice, not the claims. Use only facts from the current case, the handoff doc and the essay.

**How to work:** rewrite the opening section first and show it to Ben before doing the rest, so he can calibrate the voice. Then run `/interfaces:better-writing` on the full draft. If installed, also run the B2B Personal Branding plugin's `handcrafted-voice-audit` (it flags AI-sounding words), or the Website Copywriting plugin's `copy-edit`. Finish with `/emil:learn-taste`, so Ben's corrections become saved voice rules.

### Structure and visuals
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

## Step 4: Images, brand demos and UX demos
Use the case template's existing parts: hero slides, image galleries, `<div class="portraits">` pairs, `<div class="screens">` and `<app-render>` screen recordings (see `src/plugins/rehype-app-render.mjs` and the existing recordings in `public/media/renders/`). Don't add new components unless Ben approves.

**Before choosing anything, research references:** run `refero-design`, which researches real designer case studies before designing. Find 3–5 strong ones that show both brand and digital work, and note how they order images, how they show a brand system, and how they show interaction. Show Ben the patterns you'd borrow before changing anything.

### How to choose each image
Every image must pass all of these, or it goes:
1. **It proves a claim in the text next to it.** Its caption states that claim, not just what's in the picture.
2. **It's legible at 390px wide.** If you can't read the text in it on a phone, crop it, split it or drop it.
3. **It's sharp.** The source should be at least twice its display width, with no blown-up crops.
4. **It's labelled honestly:** existing photo, proposed design study, mockup, or AI-assisted image. Check with Ben which images were AI-assisted. Don't guess.
5. **It isn't redundant.** It repeats neither a hero image nor another image's point.
6. **The sequence alternates kinds of evidence,** such as place → idea → system → use, instead of three boards in a row.

Prefer pairs that show a decision: existing vs. proposed, reference vs. result, before vs. after.

### Brand demos
Show the **logic** of the system before its **applications:**
- **Where it comes from:** photo → mark, or material → color.
- **The system:** the marks family and the palette with its sources.
- **Type in use,** not a type specimen.
- **Applications,** clearly labelled as mockups.

Keep backgrounds and frames consistent across the brand boards, and keep aspect ratios consistent within a gallery. Text baked into a board (headlines, labels) must be readable at 390px, or the board should be split up and the text moved into captions.

### UX demos
- **Use recordings to show interaction:** one task per clip, 10–20 seconds, no wandering cursor. The poster frame should show the interesting state, and the caption should say what to notice. Match the size, compression and controls of the existing recordings.
- **Static screens should show the flow,** not a contact sheet. Use one overview, then crop tightly to the 1–2 screens where a decision is readable. That decision might be the offer structure, the existing-vs-proposed toggle or the floor picker.
- **Show at least one mobile view** wherever mobile was designed.

### Montausier: specific fixes
- **`b04-origin` (house → mark):** this is the hero of the brand argument, so place it early. Its baked-in heading duplicates the case text, so crop it off or split the board into four pairs. **Replace the blurry rosette photo** with a sharper crop. If none exists, flag it to Ben.
- **`b05-palette`, `b03-system`:** keep them. Check that the labels are legible at 390px.
- **`b06-type`, `01b-process`:** cut them (see Step 2).
- **`w02-screens`:** the four tiny browser windows can't be read. Replace them with one or two tight crops, for example the room explorer's existing/proposed toggle and the estate map. Or add a second short recording, of the estate map or the mobile journey, alongside the existing room-explorer video.
- **`07a-table` and `07b-bike` lifestyle scenes:** confirm with Ben whether they're AI-assisted and label them accurately. Keep them only if they support the "a day at Montausier" idea in the text next to them.
- **Ordering:** follow the know/infer/imagine structure. Site photos go with *know*; the research goes with *infer* (one image at most); brand, room studies and the website go with *imagine*.

### Kate Shaw: specific fixes
- **`02-board-strategy` and `03-board-identity`:** their text can't be read. Replace each with 1–2 tight crops that show something specific, such as the art direction wall next to the final identity, or one worksheet with Kate's answers. That keeps the "a lab, not a questionnaire" claim visible. Check with Ben that showing Kate's worksheet content is OK.
- **`09-pages`:** keep it as the overview, then add a tight crop of the Services offer cards. That's where the three-offer decision shows.
- **Add a UX demo:** if kateshaw.me still matches the screenshots, record a short clip following the path from the promise on the homepage, to Services, to opening an offer, to contact. Add a mobile version if possible. If the site has changed, use only the screenshots and say so in the caption.
- **`05-logos`, `06-colour-type`, `07-symbols`:** good. Add the Ellsworth Kelly reference next to the logomark, or the flag/K sketch if one exists, so the origin of the mark is shown as well as described.
- **`01-claim`, `07-symbols`:** add captions that make a point.

### Also apply
- Fixes from Step 1's interface audit, where they affect these two pages.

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
- [ ] Montausier reads like Ben's essays: it opens with the origin story, is structured around know/infer/imagine, has varied sentence length, and has no stock phrases or lists of three abstract nouns. Ben has approved the voice of the opening section before the rest was rewritten.
- [ ] Kate Shaw shows at least one real outcome or a before/after, and every claim can be traced to something Ben provided.
- [ ] Every image passes the six selection tests, and nothing has text that can't be read at 390px.
- [ ] Both cases show their brand system's origin before its applications, and each has at least one interaction demo or a legible crop of a key screen.
- [ ] Both pages pass at 390, 768 and 1440px.
- [ ] The changes are on a branch, Ben has reviewed them, and nothing is published without his approval.
