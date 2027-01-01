---
name: venture-builder
description: Founder toolkit for an early venture or side project, kept in one Claude Doc per venture. Use to validate an idea, grade test results, research competitors, write customer interview scripts, or set prices.
---

# Venture builder

One skill for the early stages of a venture: is it worth doing, who else is out there, what customers really do, and what to charge. Every stage writes into the same Claude Doc for that venture, so later stages build on earlier ones, across chats and devices.

Version 2.3, 1 January 2027. Adapted from Emotix's claude-skills-founder v2.6.0 (MIT licence, see `references/LICENSE-emotix.txt`). Rebuilt for the Claude app: a Claude Doc per venture replaces the `founder/` folder.

## Pick the stage

Read the request and load only the reference file for that stage:

| The founder wants to | Stage | Load |
| --- | --- | --- |
| Know whether an idea is worth pursuing, or compare ideas | Validate | `references/validate.md` |
| Grade results from a test, interviews or a launch, or know what is proved so far | Grade | `references/grade.md` |
| Know who else serves this market and where the gap is | Competitors | `references/competitors.md` |
| Talk to potential customers, or get an interview script | Interviews | `references/interviews.md` |
| Decide what to charge, a commission rate or plan structure | Pricing | `references/pricing.md` |

Every stage that writes to the evidence ledger also loads `references/ledger.md`.

If the request spans two stages ("validate this and tell me what to charge"), run them in order: validate first, then the second stage in the same doc. If the request is for a stage this skill doesn't cover (pitch deck, go-to-market, landing page copy, fundraising), say so in one line, then help directly using the venture doc as context.

## The venture doc

Each venture has one Claude Doc, titled "Venture file: [venture name]". Tabs, in this order:

1. **Overview**: one-line description, current verdict and score with dates, and a **Facts** table of what the founder has stated (fact, date recorded, stage that recorded it). Only facts the founder gave. Never your estimates.
2. **Validation**: the scorecard, five questions, experiments and verdict.
3. **Competitors**: the landscape, comparison table, gaps and threats.
4. **Interviews**: the script, screening and analysis framework.
5. **Pricing**: the model, prices, unit economics and launch plan.
6. **Evidence ledger**: every assumption with its pass and fail marks, and the results log.
7. **Sources**: every outside figure with its link and the date checked, split into pages opened and search results only.

Create a tab only when its stage first runs. If tabs aren't available, use top-level sections in the same order.

### Before any stage

1. Find the venture's doc. Look in this conversation first, then in the founder's artifacts. Read the Overview, the Evidence ledger and the tab of any earlier stage the current one uses. If the request doesn't name a venture and more than one could match, ask which one in a single line before doing anything else. Never guess and grade the wrong ledger.
2. Check memory for what you already know about the venture and the founder: where they live, languages, contacts, budget, other projects competing for their time.
3. Never ask for something the doc or memory already holds. If the founder's message contradicts a saved fact, the message wins: update the Facts table and say which fact it replaced.
4. An older doc may cover several ventures at once (for example, an "Idea validation" doc from v1 of this skill). Read it, and when a new stage runs, offer once to start a separate venture file for each venture, carrying over the scorecard, verdict and ledger rows word for word. When you split it, add a dated note at the top of the old doc and above its ledger naming the new venture files and saying results are recorded only there. A ledger lives in one place at a time.
5. If there is no doc and the stage needs no earlier stage, create one: the doc's outline first, then fill one tab or section per call.
6. Look for the venture's own working files (a project pad, a tracker, a Drive folder) in memory and in the founder's Drive. If they set rules for agents (tag every edit, log finished research, never delete others' text), read those rules now and follow them in "After any stage". Use them as background, but facts in them still need a source like any other.
7. If a connector's download link is blocked from your workspace, read the file through the Drive connector's own read instead. Don't retry the blocked link.

### After any stage

1. Add any new facts the founder stated to the Facts table.
2. Add every sourced figure to the Sources tab with its date checked.
3. In chat: a few lines with the result and the one thing to do this week. Don't repeat the doc. Suggest at most one next stage.
4. If the venture has its own working files with logging rules, follow them before replying: for example, a row in the research list and a line in the change log, each tagged the way the files ask, plus a task for the main recommendation if the files keep a task list. These are additions to the founder's own files, so make them only once the founder has asked for the stage to be logged, or has set such rules for agents in those files. Say what you added and where.
5. If the venture has no working files, offer once to copy the doc into the founder's Google Drive project folder for that venture, if they keep one.

## Rules every stage follows

### Constraints first

Before scoring, recommending a pivot or proposing a test, know the founder's operating constraints: where they can check things in person, which markets they can reach, test budget, and time. If memory or the doc doesn't answer this, ask in one short message, asking only for what is missing. If no one can answer (a scheduled run, or the founder has said to go ahead without questions), carry on and list each guess at the top of the output, one per line, starting "Assumption:". Do the same when some of a stage's inputs are missing but enough is there to start. A plan the founder can't run is not a plan. Recommend starting where the founder has control, then widening in stages.

### Facts about the outside world

- Competitor names, prices, commissions, funding, market sizes, populations and benchmarks are claims. Search the web for each in this session and link the source beside it.
- Open the page behind every number a verdict or price leans on. A search snippet is not a source. If the page no longer shows the figure, drop the figure.
- Reuse a figure from the Sources tab only if its page was opened, not just seen in search results, and it was checked in the last 30 days. Open the page again for anything older, or anything that came from search results only, before a price or verdict leans on it. An older doc may keep its sources in a section rather than a tab: treat it the same way.
- Research by other agents or tools (a report from another AI, a colleague's notes, a saved research file) counts as search results only. Use it to know where to look, then open the pages behind any figure you keep. Say in the Sources tab which of its figures you reopened and which you left out.
- No source: write "Estimate:" and show the arithmetic. Write "Not found" only after at least one real search for that item, and say what you searched.
- Before claiming a gap ("nobody covers X", "no one serves area Y"), search each main competitor for X or Y, and check the public bodies and free directories that serve the same customers. A gap claimed without that check is an assumption, so label it one.
- Name the date for anything that changes over time.

### When research fails, hand it to another agent

Trigger this when something a verdict, price or client document leans on can't be checked here: a sign-in wall, a blocked page, a platform that can't be searched, or two honest tries with no answer. Don't trigger it for small details, or before trying.

1. **Say it plainly in chat:** "I couldn't check [item] because [reason]. [Agent] may be able to. Here is a prompt to paste." Don't bury it in the doc, and don't guess the answer.
2. **Pick the agent by what it can reach.** Muse or Meta AI for public Instagram, Facebook and Threads posts. Instinct for TikTok, and sites or tasks that need a general agent. If neither fits, ask the user to look themselves and say exactly what to note. These tools change often, so if one can't do the job, try the next.
3. **Write a ready-to-paste prompt** in a code block that includes: the exact account or page, the facts needed, the date range, a link and date for each finding, "Write 'not found' instead of guessing", and an instruction to keep what was seen apart from opinion.
4. **Carry on** with the parts that don't depend on it. Mark the gap "Waiting on [agent]" in the Sources tab.
5. **When the answer comes back,** treat it as search results only. Open the links behind any fact that matters. If they can't be opened here, ask the user for a screenshot, or label the fact "Reported by [agent], not verified". Never put an unverified fact in a client document as if it were checked.

Limits for every handoff prompt:

- Public business accounts and pages only. Nothing about a person's private life, family, home or personal accounts.
- Don't name or profile followers, commenters or clients. Counts and themes are enough.
- Look only: no following, liking, messaging or signing in to anyone else's account.
- Don't paste private notes, prices, margins or contact details into another agent.

### Check before calling it ready

Before saying a client document is ready, reopen the source for every fact in it, including anything found before this skill was loaded. Open the venture's own domain in a browser. An availability search alone never proves that a domain is free or that a site doesn't exist. Redo every sum.

### Facts about the founder's venture

Never invent the founder's metrics, customers, quotes, testimonials or team. Use a bracketed placeholder instead, such as `[number of venues signed]`. People close to the founder (family, friends) are fine for practice runs but never count as evidence.

### Writing

- Plain words. A number beats an adjective. Sentence case headings.
- No em dashes or en dashes anywhere. Use a period, comma or colon. Search the finished text for both characters before delivering.
- Don't use: delve, leverage, utilize, robust, seamless, cutting-edge, game-changer, unlock, empower, elevate, supercharge, revolutionize.
- Use the founder's currency (GBP for a UK founder). Label conversions as "Estimate:".
- Be honest, not encouraging. Every critique is specific and actionable. If something is wrong, say so and say what would fix it.
- Don't end with a summary of what you already said.
- Stay under the stage's word limit.
- If the founder doesn't want partner platforms or competitors named in client-facing material, keep those names in the internal tabs only.
