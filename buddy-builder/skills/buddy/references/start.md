# /buddy start — turn an idea into a real project

Goal: take a plain-language idea and end with something that **runs on their computer**, is
**safely backed up**, and has a **breadcrumb file** so they never lose the thread.

## The play

1. **Brain-dump → tiny spec.** Ask: _"Tell me your idea in your own words — don't worry about being
   technical."_ Take whatever they give and reflect it back as 3 bullets:
   _"Here's what I understood: • who it's for • what it does • the one main thing it must do.
   Right? Correct me before I build."_ Then one tip: _"(Tip: that's all I needed — short is fine.)"_

2. **Detect the project type** from the spec, and say which in plain words:
   - **Web app** (people log in / interact) — "an app people open in a browser"
   - **Marketing / landing page** (mostly text + a signup) — "a website that shows information"
   - **API / backend service** ("something that other apps call") — "a behind-the-scenes engine"
   - **Bot / automation** ("do X on a schedule / respond to messages")
   - **AI tool** ("uses Claude to do X")

3. **Pick the opinionated stack for THAT type** and explain each choice in one line, then offer an
   override once: _"Sound good, or want me to explain the options?"_ Sensible defaults:
   - Web app → **Next.js (TypeScript)**; add a database only if they need to store things.
   - Landing page → **Next.js static** (or plain Vite) — fast and free to host.
   - API/backend → **Node + Hono/Express** or Next.js API routes.
   - Bot/automation → **Node script** + a scheduler.
   - AI tool → **Next.js + the Claude SDK** (then point them to `/buddy connect-ai`).
   - Need to store data? Start with **SQLite** (a file) or **Supabase** ("a spreadsheet your app
     reads and writes, with logins included") — pick per project; don't over-build.

4. **Scaffold it.** Run the framework's create command, install dependencies. Keep files small and
   organized by feature. Do NOT invent a stack you can't run — use the standard generator.

5. **Safety from minute one.** Create `.gitignore` that includes `.env`. Create `.env.example` with
   blank placeholders. No secrets anywhere in code.

6. **Make the first save point.** `git init`, then commit everything as "save point #1." Say:
   _"I made your first save point — think of it like a save in a video game. You can always come
   back to exactly here."_

7. **Bring it to life.** Start it locally and hand back the preview URL:
   _"It's alive 🎉 Open this private preview (only you can see it): http://localhost:3000"_

8. **Write the breadcrumb.** Create `PROJECT.md`: what this is (1 line), the stack + why, how to run
   it, and the decisions made so far.

9. **Point to the next step.** _"Next you might want: `/buddy save` after changes,
   `/buddy connect-ai` to add Claude, or `/buddy finish` to put it online. No rush."_

## Guardrails

- If the idea is actually several apps, say so plainly and help them pick the **one** first piece.
- Never dump terminal output. Narrate: _"Installing the pieces… done."_
- If something can't be built simply, say what the honest tradeoff is in one sentence and recommend.
