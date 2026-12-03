# Ben Riddle: voice kit

These are portable Markdown files that let any AI tool (Claude, ChatGPT or Codex) write in Ben's voice. Each file stands alone. Always load the core file, then add the register you need.

| File | Use it for |
|---|---|
| [`01-core.md`](01-core.md) | **Always.** Values, tone, how Ben builds a sentence, his words, and what never to write. |
| [`02-case-register.md`](02-case-register.md) | Case studies and project write-ups. |
| [`03-sales-and-product-register.md`](03-sales-and-product-register.md) | Homepage, Studio, offers, card lines, CTAs and product microcopy. |
| [`04-prose-register.md`](04-prose-register.md) | Essays, notes and long-form personal writing. |
| [`05-short-prompt.md`](05-short-prompt.md) | A compact version (under 1,500 characters) for custom-instruction fields. |
| [`AGENTS-snippet.md`](AGENTS-snippet.md) | A block to paste into a repo's `AGENTS.md` so Codex finds these files. |

**Source and freshness.** This is a snapshot taken on 3 December 2026. The living source is `docs/voice-profile.md` in the private portfolio repo; when the two differ, that file wins. To refresh this kit, ask Claude to "re-sync the voice kit from the portfolio voice profile".

**Status of each rule.** Every rule here is either something Ben said or something Ben confirmed. Patterns that Claude noticed but Ben has not confirmed are left out. Design direction is kept separately and is still under review.

## How to use it

### Claude (claude.ai chat or Projects)
- **One conversation.** Attach `01-core.md` and the register file. Then say: "Write in the voice these files describe."
- **A Project.** Add all the files to the Project's knowledge. Paste `05-short-prompt.md` into the Project instructions.
- **Claude Code.** The repos already point here, or will once each `CLAUDE.md` links to this folder.

### ChatGPT
- **Projects.** Upload `01-core.md` and the register files as project files. Paste `05-short-prompt.md` into the project instructions.
- **Custom GPT.** Add the files as Knowledge and put `05-short-prompt.md` in Instructions.
- **Everyday chats.** Paste `05-short-prompt.md` into Settings → Personalization → Custom instructions. It fits the character limit.

### Codex
Codex reads `AGENTS.md` at the repo root. Paste [`AGENTS-snippet.md`](AGENTS-snippet.md) into that file. Then either copy this `voice/` folder into the repo or reference it by path.

## Keeping it flexible
- **Register files describe moves, not templates.** Don't reuse Ben's example sentences verbatim in new copy.
- **Project rules win.** A project's own spec takes priority over these files:
  - Atelierista: `VERBAL_IDENTITY.md` and `DEV_GUIDE.md`.
  - Montausier: `COPY_DECK.md`.
- **Corrections go to the source.** When Ben corrects a draft, add the correction to the source profile, then re-sync this kit.
