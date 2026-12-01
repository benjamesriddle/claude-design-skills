Install three design skill plugins in this repo so they're available in every Claude Code session on it, local or cloud.

1. Create or update `.claude/settings.json` at the repo root. If the file already exists, **merge** these keys into it and keep everything else:

```json
{
  "enabledPlugins": {
    "interfaces@interfaces": true,
    "emil@emilkowalski": true,
    "taste-skill@taste-skill": true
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
    }
  }
}
```

2. Install them for this session too, so they work now and not only in the next session:

```bash
claude plugin marketplace add --scope project jakubkrehel/skills
claude plugin marketplace add --scope project emilkowalski/skills
claude plugin marketplace add --scope project Leonxlnx/taste-skill
claude plugin install --scope project interfaces@interfaces
claude plugin install --scope project emil@emilkowalski
claude plugin install --scope project taste-skill@taste-skill
```

Then run `claude plugin list` and confirm all three show **enabled**. If the `claude` CLI isn't available, skip this step; the settings file from step 1 is the part that matters.

3. Commit `.claude/settings.json` with the message "Add design skill plugins: interfaces, emil, taste-skill", then push it to this session's working branch. Don't push to main and don't open a pull request.

4. Report back in one short line: which plugins are enabled and which branch the change was pushed to.

About these plugins:
- **interfaces**: typography, color, layout, accessibility, motion, UX writing, interface review.
- **emil**: animation, gestures, interaction polish, design-engineering review.
- **taste-skill**: polished company/marketing websites, checked in a real browser.

From now on, use whichever of these skills fits when doing UI or design work in this repo.
