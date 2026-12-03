Install five design skill plugins in this repo so they're available in every Claude Code session on it, local or cloud.

1. Create or update `.claude/settings.json` at the repo root. If the file already exists, **merge** these keys into it and keep everything else:

```json
{
  "enabledPlugins": {
    "interfaces@interfaces": true,
    "emil@emilkowalski": true,
    "taste-skill@taste-skill": true,
    "unslop@heydamir": true,
    "hallmark@hallmark": true
  },
  "extraKnownMarketplaces": {
    "interfaces": {
      "source": { "source": "github", "repo": "jakubkrehel/skills" }
    },
    "emilkowalski": {
      "source": { "source": "github", "repo": "emilkowalski/skills" }
    },
    "taste-skill": {
      "source": { "source": "github", "repo": "Leonxlnx/taste-skill" }
    },
    "heydamir": {
      "source": { "source": "github", "repo": "heydamir/unslop" }
    },
    "hallmark": {
      "source": { "source": "github", "repo": "nutlope/hallmark" }
    }
  }
}
```

2. Install them for this session too, so they work now and not only in the next session:

```bash
claude plugin marketplace add --scope project jakubkrehel/skills
claude plugin marketplace add --scope project emilkowalski/skills
claude plugin marketplace add --scope project Leonxlnx/taste-skill
claude plugin marketplace add --scope project heydamir/unslop
claude plugin marketplace add --scope project nutlope/hallmark
claude plugin install --scope project interfaces@interfaces
claude plugin install --scope project emil@emilkowalski
claude plugin install --scope project taste-skill@taste-skill
claude plugin install --scope project unslop@heydamir
claude plugin install --scope project hallmark@hallmark
```

Then run `claude plugin list` and confirm all five show **enabled**. If the `claude` CLI isn't available, skip this step; the settings file from step 1 is the part that matters.

3. Commit `.claude/settings.json` with the message "Add design skill plugins: interfaces, emil, taste-skill, unslop, hallmark", then push it to this session's working branch. Don't push to main and don't open a pull request.

4. Report back in one short line: which plugins are enabled and which branch the change was pushed to.

About these plugins:
- **interfaces**: typography, color, layout, accessibility, motion, UX writing, interface review.
- **emil**: animation, gestures, interaction polish, design-engineering review.
- **taste-skill**: polished company/marketing websites, checked in a real browser.
- **unslop**: redesigns screens that look AI-generated. On a screen that is mostly designed it only polishes and keeps the existing brand. Run `/unslop <screen>`; it shows its audit and direction before editing.
- **hallmark**: builds **new** sites and pages from themes, with strict rules and a browser checker. Use it only when Ben names it (`/hallmark …`), and never together with taste-skill on the same page. It follows a `DESIGN.md` at the repo root when one exists. Don't run its optional hook installer unless Ben asks.

From now on, use whichever of these skills fits when doing UI or design work in this repo.
