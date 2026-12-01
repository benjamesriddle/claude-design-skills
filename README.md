# claude-design-skills

Design skill plugins for Claude Code. Open this repo in Claude Code (local or on the web) and the plugins in `.claude/settings.json` are offered for install automatically.

| Plugin | Marketplace | What it covers |
| --- | --- | --- |
| `interfaces@interfaces` | [jakubkrehel/skills](https://github.com/jakubkrehel/skills) | Typography, color, layout, accessibility, motion, UX writing, interface review (16 skills) |
| `emil@emilkowalski` | [emilkowalski/skills](https://github.com/emilkowalski/skills) | Animation, gestures, polish, design-engineering review (20 skills) |
| `taste-skill@taste-skill` | [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | Company/marketing websites with a real-browser checker (1 skill + assets) |

## Install everywhere (user scope)

To use these in every project, not just this repo, run in Claude Code:

```
/plugin marketplace add jakubkrehel/skills
/plugin install interfaces@interfaces
/plugin marketplace add emilkowalski/skills
/plugin install emil@emilkowalski
/plugin marketplace add Leonxlnx/taste-skill
/plugin install taste-skill@taste-skill
```
