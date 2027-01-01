# Venture builder

A founder toolkit skill for early ventures: validate an idea, research competitors, write customer interview scripts, set prices, and grade test results against pass and fail marks set in advance. Every stage writes into one venture file per venture, so later stages build on earlier ones.

Claude edition: version 3.0, 1 January 2027. ChatGPT edition: version 2.2, 27 December 2026. See `CHANGELOG.md`. Adapted from Emotix's [claude-skills-founder](https://github.com/emotixco/claude-skills-founder) v2.6.0 (MIT licence, see `LICENSE-emotix.txt`). Emotix 2.6.1 (22 December 2026) changed formatting only, so nothing from it needed bringing over.

## Two editions

| Folder | For | Venture file lives in |
| --- | --- | --- |
| `venture-builder/` | Claude (app and Claude Code) | A Google Drive folder, a Claude Doc or just the chat: the user chooses |
| `chatgpt/venture-builder/` | ChatGPT (Business, Enterprise, Edu) and Codex | A Google Doc if Drive is connected, else a canvas document, else a Markdown file you keep and upload again |

The stages and evidence ledger format are the same in both. The Claude edition also has the 3.0 rules on certainty, other agents and storage, which the ChatGPT edition doesn't have yet.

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
| Grade results | `references/grade.md` |
| Competitors | `references/competitors.md` |
| Customer interviews | `references/interviews.md` |
| Pricing | `references/pricing.md` |
| Evidence ledger rules | `references/ledger.md` |
| Asking other agents and checking reports (Claude edition) | `references/agents.md` |
| Google Drive folder setup (Claude edition) | `references/drive-folder.md` |
