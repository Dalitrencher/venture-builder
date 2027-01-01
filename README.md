# Venture builder

A founder toolkit skill for early ventures, yours or a client's. It finds the holes in an idea, always gives a build, pivot or kill verdict, and says what would make it stronger. Every stage writes into one venture file, so later stages build on earlier ones.

Version 4.0, 1 January 2027, both editions. See `CHANGELOG.md`. Adapted from Emotix's [claude-skills-founder](https://github.com/emotixco/claude-skills-founder) v2.6.0 (MIT licence, see `LICENSE-emotix.txt`). Emotix 2.6.1 (22 December 2026) changed formatting only, so nothing from it needed bringing over.

## Two editions

| Folder | For | Venture file lives in |
| --- | --- | --- |
| `venture-builder/` | Claude (app and Claude Code) | A Google Drive folder, a Claude Doc or just the chat: the user chooses |
| `chatgpt/venture-builder/` | ChatGPT (Business, Enterprise, Edu) and Codex | A Google Drive folder, a canvas document or Markdown file, or just the chat: the user chooses |

The stages, rules and evidence ledger are the same in both. Only how the venture file is kept is different.

## Install in ChatGPT

1. Download `dist/venture-builder-chatgpt.zip`.
2. In ChatGPT, open Plugins in the sidebar, then the Skills tab.
3. Select Add, then Upload from your computer, and choose the zip.
4. To share it with your team, use the skill's sharing options or ask a workspace admin to publish it.

Skills must be turned on for your workspace. If you don't see the Skills tab, ask your admin.

## Install in Claude

Upload `dist/venture-builder-claude.skill` from the skill card or your skills settings, or copy `venture-builder/` into `~/.claude/skills/` for Claude Code.

## Stages

| Stage | Reference file |
| --- | --- |
| Validate | `references/validate.md` |
| Customer | `references/customer.md` |
| Competitors | `references/competitors.md` |
| Customer interviews | `references/interviews.md` |
| Pricing | `references/pricing.md` |
| Build | `references/build.md` |
| Go to market | `references/go-to-market.md` |
| Landing page | `references/landing-page.md` |
| Grade results | `references/grade.md` |
| Status | `references/status.md` |
| Portfolio | `references/portfolio.md` |

Loaded only when needed:

| Extra | Reference file |
| --- | --- |
| Someone else's venture, and reports to share | `references/client.md` |
| Evidence ledger rules | `references/ledger.md` |
| Two-sided ventures | `references/two-sided.md` |
| Asking other agents and checking reports | `references/agents.md` |
| Google Drive folder setup | `references/drive-folder.md` |

The reference files are identical in both editions. Only `SKILL.md` differs.

## Licence

The parts adapted from Emotix are under the MIT licence in `LICENSE-emotix.txt`. No licence has been chosen yet for the rest, so please ask before reusing it.
