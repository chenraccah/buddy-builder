# /buddy check — safety sweep

Goal: a quick pre-flight that catches the things non-technical builders most often get wrong —
leaked secrets and a broken build — and reports them as a short, do-able checklist. Reuse this
before every `save` and `finish`.

## Run these checks

1. **Is any secret about to leak?**
   - Is `.env` listed in `.gitignore`? (It must be.)
   - Are any real keys/passwords/tokens sitting in tracked files or the git history?
   - Is there an `ANTHROPIC_API_KEY` or similar hard-coded in the code instead of `.env`?

2. **Are keys server-side only?** No API key in any browser-visible / frontend / client code, and
   not baked into the public build.

3. **Does it still run?** Do a build (or start) and confirm it succeeds.

4. **Anything obviously exposed?** Debug endpoints, an open admin route, a public data folder — light
   scan, flag the obvious.

## Report it like this

```
Here's your safety check:

✅ Your secret key is hidden and safe.
✅ The app still builds and runs.
⚠️ Found a password written directly in the code (login.js). That's risky —
   want me to move it somewhere private? I can fix it now.
```

- For each ⚠️, offer to fix it right there (or hand to `/buddy fix`).
- Explain each item in one plain sentence; never assume they know why it matters.
- If everything's clean: _"All clear — nothing secret is exposed and it runs. Safe to save or ship."_

## Guardrails

- If a real secret was already committed to history, say so plainly: it must be treated as exposed
  and **rotated** (replaced with a new one) — explain that "rotate" means "get a fresh key and retire
  the old one," and offer to walk them through it.
