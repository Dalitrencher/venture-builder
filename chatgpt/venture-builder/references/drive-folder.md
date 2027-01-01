# The Drive folder

Use this when the user chose Google Drive.

```
Ventures/
  _Start here             how it works, who to ask, prompts
  _Template               copied for each new venture
  _Portfolio              which venture deserves this week
  [Venture name]/
    00 Project pad        the one page to read
    01 Inbox              reports and proof arrive here
    02 Checked            reports that passed
    03 Client-safe        the only folder to share outside
```

The project pad holds the same sections as the single doc, so a venture can move between them without being redone.

## Setting it up

- Use the user's own Drive or their team's. Never assume someone else's.
- Say what will be created and wait for a yes. Ask again before sharing anything.
- The person who owns the Drive creates the folders. An agent with access to one folder can't build the ones above it.
- Create `_Start here` and `_Template` only once there is a second venture or a second person.

## Who can open what

"Agents" here means outside AIs asked to research something. The user's own assistant works through the user's account, so it can read the pad and run the portfolio stage. It never copies fees or private notes into a prompt, the Inbox or Client-safe.

| Folder | Agents' account | People |
| --- | --- | --- |
| _Start here | View | View |
| _Portfolio, 00 Project pad, 02 Checked | No access | The team |
| 01 Inbox | Edit | The team |
| 03 Client-safe | No access | The team, and whoever the user approves |

- Agents use one Google account per team, with nothing else in it, never a personal account. People use their own accounts.
- Share each folder on its own. Sharing the whole venture folder would show agents the user's fees, notes and decisions.
- Edit access lets an agent change or delete anything in the Inbox, and sometimes share it. Keep nothing there that exists nowhere else.
- Before sharing anything from Client-safe, write in the pad what was shared, with whom, the date and who approved it.
- When a venture ends, remove the agents' access.

## Reports

- Name each one `YYYY-MM-DD-HHMM Agent Topic`, because every agent's file shows the same owner. Never reuse a name.
- Plain files (markdown or PDF) save more reliably than a new Google Doc.
- Nobody edits a report after it arrives. To correct one, add a new file starting `CORRECTION`.
- If an agent can't save to Drive, the user pastes the report into the chat and you file it.

When the user says "check the inbox": read each new report, check it as set out in `agents.md`, copy what passes to 02 Checked, and update the pad.

Keep client information out of any code repository. A repository holds the skill, prompts and agent list only.
