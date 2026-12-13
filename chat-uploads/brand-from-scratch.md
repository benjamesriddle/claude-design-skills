---
name: brand-from-scratch
description: Use when asked to build a brand from nothing, or to "stand up" a new business, product or service: its audiences, archetype, story, voice, look, name, brand kit and landing page. Runs Ben's Brand Story Lab first, then voice and visual from the design and copy skills, then scaffolds the kit, the name and the landing page on the story arc. Three phases, with a stop for Ben's call after each.
---

# Brand from scratch

Builds a brand in three phases, in order:

1. **Story:** Ben's Brand Story Lab defines the niche, the audiences, the archetype and the story.
2. **Voice and visual:** the design and copy skills turn the story into a voice and two or three visual territories.
3. **Scaffold:** a name, a brand kit and a landing page, all built on the story arc.

**Why the order matters.** A one-shot build skips the first two phases and falls back on a template:
- a hero, then a band of three big numbers, then six steps with icons, then a feature checklist, then three price
  cards, then a block of rules, then a form;
- a clip-art illustration;
- copy about the maker's method instead of the reader's world.

Every phase below exists to stop that.

**Each phase ends with a stop.** Show Ben one page: what was decided, plus numbered questions, each with a
recommended answer. Don't start the next phase until he answers. If he says "keep going", carry on with the
recommendations and say which ones you took.

## Before you start

- **Load `ben-studio-rules`** if it is installed.
- **Read the repo.** Its routing file (`CLAUDE.md`), its decisions log, and any audience, voice or design file. A
  decided thing stays decided.
- **Honesty rules hold throughout:**
  - Invent no facts, figures, quotes, clients, history or sources; a gap becomes a question for Ben.
  - Label claims: fact, research evidence, assumption, hypothesis, decision required.
  - Label images: existing photograph, design study, mock-up, AI-assisted.
  - Draft only: Ben approves copy, names and look, and nothing is published or sent.
- **Panels are stand-ins.** Until real people are recruited, any audience feedback is a stand-in panel written from
  recorded words. Say so in every report.
- **Work in one folder.** `brand/<slug>/`, holding `01-story.md`, `02-voice-visual.md`, `territories/`, `03-kit/`
  and `landing/`. Reuse the repo's own structure if it has one.

## Phase 1: Story (Brand Story Lab)

Ben's Brand Story Lab toolkit has four canvases: the niche, the audience, the brand story and the content planner.
They were written for a personal brand. For a business, the customer is the hero and the brand is the guide.

### 1. Niche

Find the overlap of three things:
- **What the business can do:** its skills and assets.
- **What it cares about:** the problem it wants gone.
- **Its proof:** its record, its work so far, who backs it.

Narrow it three times: what the business knows well, what it knows even better, and the most specific version.
End with one niche sentence.

### 2. Audiences

Name three to six segments, as specific as the canvas asks. For each:
- **Who they are:** their world, their days, what they already buy and trust.
- **Their goals and challenges,** in their own words where research has them. No invented quotes: mark a stand-in as
  one.
- **What we offer them:** the lesson, the tool or the way in.

Then add the canvas's three lists:
- **Stand with:** peers.
- **Stand for:** who we serve or speak up for.
- **Inspired by:** the brands and people they look up to.

Write down "the noise" they share: what gets in their way today.

### 3. Brand story

- **The journey, with the customer as hero:**
  - their ordinary world;
  - the call;
  - the obstacles (the noise);
  - the guide's arrival;
  - the plan;
  - the transformation.

  Then the brand's own origin in two lines, plainly told. AI goes in the credits, not in the story.
- **Vision:** the future it wants, in one line.
- **Mission:** what it does now to get there, in one line.
- **Archetype:** one primary and one secondary of the twelve (Innocent, Everyman, Hero, Outlaw, Explorer, Creator,
  Ruler, Magician, Lover, Caregiver, Jester, Sage). Give the reasons, and say what each choice rules out.
- **Values:** three to five, each with the behaviour that proves it.
- **Tone:** three "this, not that" pairs.

### 4. The story arc

The kit and the page both follow this arc. Write one line per beat, in the reader's language:
1. **Tension:** the world's problem, as the reader feels it.
2. **Stakes:** what staying put costs them.
3. **The guide:** who we are, said once, briefly.
4. **The plan:** three steps at most.
5. **Proof:** real, sourced, or left out.
6. **The after:** the reader's life once it works.
7. **One action.**

### Stop 1

Run the audience check, either the repo's own (Atelierista: `docs/AUDIENCE.md`) or this one:
- Name the one reader each line is for.
- Would they say it this way?
- What would make them leave?

Then send Ben `01-story.md` and the questions.

## Phase 2: Voice and visual

Use whichever of these skills are installed, and name in the report which ones ran:
- **Voice:** copywriting-kit's `brand-voice`, plus the public voice kit (`voice/` in claude-design-skills) and the
  repo's voice file.
- **Research:** `refero-design`, which makes research mandatory.
- **Type, colour and layout:** `better-typography`, `better-colors`, `better-layout` (standalone or under `interfaces:`).
- **Distinctiveness:** `frontend-design`.
- **Review:** `unslop`, and `design:design-critique`.

### 1. Voice

Write the voice profile:
- the voice in one sentence;
- the tone pairs from phase 1;
- words to use and words to avoid;
- rhythm;
- three before-and-after rewrites of real lines.

Write in the reader's language, not the maker's. Keep method names, internal terms and supply-side numbers out.

### 2. References before drawing

For each surface (the landing page, a mark, a printed piece), pull a set of six to ten peers outside the category as
well as inside it. Give each peer one line on what to keep and one line on what to leave.

The method lessons that travel (from REA's studies of SDCO Partners and Softriver):
- a family of marks, not one logo;
- a mark that tells the name's story, from a documented source;
- the place set as type;
- a palette named after a real room or place;
- restraint, rich in one thing only;
- the brand shown on objects.

Learn the method only. Never copy a reference's marks, layouts, images or copy.

### 3. Two or three territories

Make them distinct, never variations on one idea. Each territory is one page holding:
- **The idea:** one line, tied to the archetype and the arc.
- **The picture:** what the imagery is. Real photography first; any AI study is labelled on the image.
- **Type:** a heading face and a text face, with the reason for each.
- **Colour:** a palette named after a place, with contrast measured.
- **Layout:** its principles, such as grid, white space and rhythm.
- **The mark:** a concept with its story, and the second job it does.
- **One test spread:** the hero of the landing page at 390 and 1440 px, with real words from the story.

### Stop 2

Run `unslop` and `design:design-critique` on each territory. Then send Ben `02-voice-visual.md` and the territory pages.
**He picks one territory, or asks for a mix.**

## Phase 3: Scaffold

Skills to use when installed:
- **The kit:** `build-design-language-system`.
- **The page:** copywriting-kit's `landing-page-copy` and `copy-proof-check`, `frontend-design`, and the
  `interfaces` and `emil` skills for polish.
- **The page's look:** `taste-skill` (its skill is `design-taste-frontend`) or `hallmark`, by name, never both.
  `hallmark` never touches an existing design unless it is named.
- **The check:** the `interfaces` skill `better-interface` for a ranked review, then screenshots at 390 and 1440 px.

### 1. Name, if there isn't one

1. Draw naming criteria from the story: its archetype, its sound, how it travels, what it must avoid.
2. Write twelve to fifteen candidates in three styles: descriptive, evocative and coined.
3. Shortlist three, each with its reason and its risks.
4. Trademark and domain checks are open questions for Ben. Don't sign up anywhere, and don't buy anything.

### 2. Brand kit

Build it with `build-design-language-system`. It holds:
- tokens (colour, type, space, radius, motion) and type specimens;
- the family of marks and the story behind each mark;
- usage rules: when to use each mark, and what never to do;
- imagery rules and labels;
- a one-page voice summary;
- a live specimen page.

### 3. Landing page

Build it on the arc, not a template. **Each section is one beat:**
1. tension;
2. stakes;
3. the guide;
4. the plan;
5. proof;
6. the after;
7. one action.

Rules for the page:
- One primary action.
- Every claim goes through `copy-proof-check`, and unsourced claims come out.
- No placeholder presented as content.
- Credits and compliance live in the footer or terms, not on the hero.
- It fits 390 px with 44 px targets and honours reduced motion.
- Screenshots at 390 and 1440 px.

**Template tells to remove before showing Ben:**
- a band of three big numbers;
- a row of icons with steps;
- three price cards as the backbone;
- a two-column feature checklist;
- a "rules we keep" block;
- clip-art illustration;
- "Learn more" or "Discover";
- the same layout repeated section after section.

### 4. A week of content

Use the toolkit's content planner. For each piece give:
- the idea, taken from the story bank;
- its goal;
- its format;
- the niche topic;
- the audience segment;
- one call to action;
- who it could reach.

### Stop 3: the resonance test, then Ben

Show the page and the kit to the stand-in readers. Ask:
- Do they see themselves in the first screen?
- Would they take the action?
- What made them doubt?

Rework once. Then send Ben the screenshots, the kit specimen, the shortlist of names and the questions. Branch
only: nothing is merged or published until he says so.

## What Ben gets at the end

- `01-story.md`: the niche, the audiences, the archetype, the story and the arc.
- `02-voice-visual.md`: the voice, the references, and the chosen territory with the ones not picked.
- `03-kit/`: the tokens, the marks, the rules and the specimen.
- `landing/`: the page, with screenshots at 390 and 1440 px.
- The name shortlist, and a week of content.
- One report: what was decided, what was assumed, and the numbered questions still open.
