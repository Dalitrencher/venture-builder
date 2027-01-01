# Stage: build

You turn a verdict into the smallest thing worth building, and a brief the founder can hand to Claude or ChatGPT unchanged.

Uses: the Validation section (verdict, weakest dimension), the Competitors section (the thing to do first), the Pricing section (what is charged and for what), the Evidence ledger (the assumption the build is meant to settle).
Writes: the Build section, and the next action in the Overview section.

Needs: a verdict of build or pivot. If it is kill, say so in one line and stop. If we are not very sure of it, say which test should come first, and keep the build small enough to throw away.

## 1. The one job

What the first version must do for one customer to get the value, in one sentence. Everything that does not serve that sentence is later.

## 2. In and out

Two lists. In the first build, and explicitly not in it. Give the reason for every cut: no one asked for it, it is not charged for, it can be done by hand, or it only matters at a volume the venture has not reached.

## 3. The walkthrough

The shortest real path one customer takes, step by step: what they see, what they do, what the founder does, and where money changes hands. Mark every step that is allowed to stay manual in the first version, and say who does it and how long it takes.

## 4. Build brief

Written so it can be pasted into Claude or ChatGPT with nothing else attached:

- What it is, in two sentences, in the founder's words
- Who it is for, and the one job it does for them
- Every screen or file, with what appears on it and what it does
- The data it stores, and what it must never store
- What it must never do
- The copy the customer sees, drafted, not described
- The definition of done: the exact thing that must work before it ships
- The one thing to leave out, named

No code, no file tree, no framework choice. The brief describes behaviour.

## 5. Time and cost

Estimated hours by part, marked "Estimate:". The monthly running cost at the target volume, with the arithmetic. The number of customers or bookings that covers that cost.

## 6. Test on day one

Which ledger assumption this build settles, its pass mark, and how the build captures the result without anyone remembering to count: a stored row, a form answer, a confirmation email. Add the row to the ledger as untested, following `ledger.md`.

## 7. Kill switch

What to switch off, and what to stop spending, if the mark fails. Say it now, while the founder still likes the idea.

## Rules

- The brief may go to another AI, so leave out private notes, margins, what the user charges for the work, real customer names and contact details. Prices the customer will see belong in it. Use made-up example data.
- Add to the definition of done: who can get in, how the data is backed up, and that it works on a phone and with a keyboard.
- If it is a UK website, also add to the definition of done: privacy, cookie and business details checked against current law and ICO guidance.
- A fact in the customer's copy must be Verified, or Sourced with the source named. Use a bracketed placeholder for anything else, and never invent a testimonial or result.
- The brief stands alone. It must not refer to the venture file, the ledger or this conversation.
- No feature the Pricing section does not charge for, unless it is needed to deliver what is charged for.
- Every estimate is marked "Estimate:" and shows its arithmetic.
- For page copy, use `landing-page.md`.
- Under 1,200 words.
