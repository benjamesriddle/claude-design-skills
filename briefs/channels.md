# The channel map (draft for Ben's approval, 11 Dec 2026)

*Proposed as a new section of the `ben-studio-rules` skill, after §3 "Branches, releases and lanes". It says which
session owns what, where work goes and where each decision is logged. Session IDs are as listed on 11 Dec 2026; when a
session is replaced, update its row here first.*

## Channels

| Project | Channel | Session | Repo | Owns | Receives from |
|---|---|---|---|---|---|
| All | **REA Lab** | session_012xnJygv4zftFsFptHb2mxS | none of its own (works in the repo it studies) | R&D: exploring with Ben, teardowns with REA, research, concepts. Builds nothing | Ben |
| Atelierista | **Strategy Lab** | session_012xnJyhvkCyk5RJseXyv96c | atelierista | Roadmap, decisions log, the Strategy dashboard, validation with the readers and the C-suite | REA Lab, Brand Lab, Main |
| Atelierista | **Brand Lab** | session_012xnJygKXru5B17sfF8t3EY | atelierista | Brand, copy, identity | Strategy Lab |
| Atelierista | **Main** | session_012xnJygb1X69DWSEDD8foYs | atelierista | Builds what Strategy and Ben approved | Strategy Lab |
| Montausier | **Strategy Lab** | session_012xnJyie2tZ494j2aJpzYRq | montausier | Plan, decisions log, `docs/CHANNELS.md`, approval before build | REA Lab, Brand Lab, Main |
| Montausier | **Brand Lab** | session_012xnJyerh3g485okowFEdS6 | montausier | Montausier's brand | Strategy Lab |
| Montausier | **Main** | session_012xnJyiQiwzBaitseDBxs7z | montausier | Builds the site and the case | Strategy Lab |
| Estate Worlds | **Estate Worlds** | session_012xnJyhhdvDhZ6Jb5RWmZZg | estate-worlds | Everything for the studio: roadmap, decisions, kit, fast tracks, Readings, build | REA Lab |
| Skills | **Skills Workshop** | session_012xnJyheCJ8VmRL2anz96ha | claude-design-skills | Shared skills and Ben's direction briefs | any channel, as a proposal |
| Invisible House | **Invisible House** | session_012xnJyipddBXhFhKkVXb4mF | invisible-house- | That project | Ben |
| Portfolio | **Portfolio Site** | session_012xnJyiip8Vanv6Kg99XfRg | portfolio | Ben's site and his published skills (`public/downloads/skills/`) | Ben |

## Routing

- **REA Lab hands off; it never builds.** Atelierista work goes to Atelierista Strategy, which runs it through the
  roadmap and the readers and C-suite, then Ben decides, then Main builds. Montausier work goes to Montausier Strategy
  for approval before build. Estate Worlds leads go to Estate Worlds.
- **Projects stay in their lane.** Atelierista channels don't deal with Montausier or Estate Worlds. Estate Worlds may
  use Montausier as its reference system; the public case study uses the vision edition only, with the seller's
  agreement.
- **A handoff is a request.** The receiving channel can check it with Ben before acting, and does so when it changes a
  rule or a confidentiality line.

## Where decisions live

- **Log it where it was said.** A call Ben makes in a channel is logged by that channel, in its project's
  `docs/DECISIONS.md`, dated and in his words, before anyone relays it.
- **Read, don't relay.** Other channels read that log, not each other's summaries. A relayed "Ben approved it" counts as
  *reported* until it is in his words or in a merged log.
- **One log per repo**, newest first. When two branches edit the same log, the project's strategy channel proposes the
  merge order.

## Keeping plans accountable

Every roadmap, status update and handoff follows Ben's **Design Program Manager** skill (`design-program-manager`; source:
`portfolio/public/downloads/skills/design-program-manager/SKILL.md`). Add it under claude.ai Settings, Capabilities,
Skills so every channel has it.
