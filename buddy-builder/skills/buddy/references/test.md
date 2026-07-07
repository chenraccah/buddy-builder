# /buddy test — check everything still works (and write tests if there are none)

Goal: give them confidence that the important things work. Never show raw test output; translate it.
A "test" = "an automatic double-check that a feature still works."

## The play

1. **Find how this project tests itself** from the stack chosen in `start` (e.g. `npm test`,
   `pytest`, the framework's runner). Check `package.json` scripts / config.

2. **If tests already exist → run them** and translate the result:
   - All pass: _"✅ I ran 7 automatic checks — everything works."_
   - Some fail: _"⚠️ 6 of 7 checks passed. The failing one is about [feature] — it expected X but got
     Y, which usually means [plain cause]. Want me to fix it? (`/buddy fix`)"_

3. **If there are NO tests → build them.** Say in one line what you'll check, then do it:
   _"You don't have any automatic checks yet. I'll add a few that make sure your main features work —
   one sec."_
   - Add the test framework for the stack (install if needed).
   - Write a **small, real** starter suite covering the main flows (the "important stuff": does the
     page load, does the main action work, does the API return what it should). Keep it focused —
     a handful of meaningful checks, not exhaustive.
   - Run it and translate the result as above.
   - Offer: _"Want me to save this? (`/buddy save`)"_

4. **Talk in features, not numbers.** Say _"the sign-up and the homepage both work"_ rather than
   "83% coverage." Percentages mean nothing to them.

## Guardrails

- Don't write tests that just restate the code; test real behavior a user cares about.
- If a test legitimately reveals a bug, don't paper over it — hand off to `/buddy fix`.
- Keep test files small and named clearly.
