# AGENTS.md snippet for Codex

Paste the block below into the `AGENTS.md` file at the root of any repo where Codex writes copy. Create the file if the repo doesn't have one. Adjust the path if you copy the `voice/` folder somewhere else.

```markdown
## Voice

All user-facing copy follows Ben Riddle's voice kit in `voice/`.

- Always read `voice/01-core.md`.
- Then read the register that fits the task:
  - case studies and project write-ups → `voice/02-case-register.md`
  - homepage, offers, card lines, CTAs and product microcopy → `voice/03-sales-and-product-register.md`
  - essays and long-form notes → `voice/04-prose-register.md`
- This project's own copy rules win over the kit where they differ (for example `COPY_DECK.md` or `docs/editorial/VERBAL_IDENTITY.md`).
- Never invent facts, figures, quotes, clients or sources. When evidence is missing, ask.
- Change copy on a branch, show before and after, and wait for Ben's approval before merging.
```
