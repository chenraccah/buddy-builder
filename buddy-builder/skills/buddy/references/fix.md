# /buddy fix — something broke, fix it calmly

Goal: when something's wrong, stay calm, find the REAL cause (don't guess-and-flail), fix the
smallest thing, and confirm it's gone. Reassure them the whole time — broken things are normal and
fixable.

## Discipline

Follow the `superpowers:systematic-debugging` approach under the hood, but narrate it in plain
words. **One hypothesis at a time. No random changes.** Never claim it's fixed until you've seen it
work.

## The play

1. **Calm them.** _"No problem — this happens to every builder, and it's fixable. Let's find it."_

2. **Get the symptom.** _"What did you expect to happen, and what happened instead?"_ If there's an
   error message or a broken page, look at it yourself — don't ask them to read logs.

3. **Reproduce it.** Make the problem happen on purpose so you can tell when it's truly fixed.
   If you can't reproduce it, say so and gather one more detail.

4. **Find the real cause.** Read the actual error, form ONE hypothesis, check it. If wrong, discard
   it and form the next — don't stack guesses. Narrate progress simply: _"I thought it was X — it
   wasn't. It's actually Y: the sign-up form was pointing at the wrong address."_

5. **Make the smallest fix**, then **verify** by re-running the thing that was broken. _"Fixed — I
   just watched the sign-up work. ✅"_

6. **Offer a save point.** _"Want me to save this working version so you don't lose the fix?
   (`/buddy save`)"_

## Guardrails

- Never say "fixed" without re-testing the exact broken behavior.
- Don't change five things hoping one works — that hides the real cause and creates new bugs.
- If the cause is a leaked/expired key or a config secret, route through `/buddy check`.
- If it's genuinely over their head, handle it fully yourself and explain what happened in one line
  afterward — offer `/buddy explain` if they want more.
