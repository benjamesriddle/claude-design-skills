# claude-design-skills

Design skill plugins for Claude Code. Open this repo in Claude Code (local or on the web) and the plugins in `.claude/settings.json` are offered for install automatically.

| Plugin | Marketplace | What it covers |
| --- | --- | --- |
| `interfaces@interfaces` | [jakubkrehel/skills](https://github.com/jakubkrehel/skills) | Typography, color, layout, accessibility, motion, UX writing, interface review (16 skills) |
| `emil@emilkowalski` | [emilkowalski/skills](https://github.com/emilkowalski/skills) | Animation, gestures, polish, design-engineering review (20 skills) |
| `taste-skill@taste-skill` | [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | Company/marketing websites with a real-browser checker (1 skill + assets) |
| `unslop@heydamir` | [heydamir/unslop](https://github.com/heydamir/unslop) | Redesigns AI-looking screens; polish-only mode for mostly-designed ones (CC BY 4.0) |
| `hallmark@hallmark` | [nutlope/hallmark](https://github.com/nutlope/hallmark) | New sites and pages from 50 themes with a browser checker. Use by name, not alongside taste-skill |

## Install everywhere (user scope)

To use these in every project, not just this repo, run in Claude Code:

```
/plugin marketplace add jakubkrehel/skills
/plugin install interfaces@interfaces
/plugin marketplace add emilkowalski/skills
/plugin install emil@emilkowalski
/plugin marketplace add Leonxlnx/taste-skill
/plugin install taste-skill@taste-skill
/plugin marketplace add heydamir/unslop
/plugin install unslop@heydamir
/plugin marketplace add nutlope/hallmark
/plugin install hallmark@hallmark
```

## Skills to upload to claude.ai

`chat-uploads/` holds single-file skills to add under claude.ai Settings, Capabilities, Skills, so they sync to every session.

- `brand-from-scratch.md`: build a brand from nothing in three phases with a stop for Ben after each: (1) the Brand Story Lab (niche, audiences, archetype, story and its arc); (2) voice and two or three visual territories from the design and copy skills; (3) a name, a brand kit and a landing page built beat by beat on the story arc, with template tells removed. Drafted 13 Dec 2026, not yet tested.
- `product-teardown.md`: study competitors' and reference products (public pages, REA on public bundles, approved test accounts only), label the evidence, run the review loop and the missed-feature sweep, then suggest features in our own words. Tested with a no-skill baseline and a with-skill run, 10 Dec 2026.
