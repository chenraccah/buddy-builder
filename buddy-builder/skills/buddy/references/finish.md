# /buddy finish — put it on the internet (deploy)

Goal: take something that runs on their computer and make it live at a public link — safely, with
secrets kept secret, and only after they say yes.

## The play

1. **Explain what's about to happen** (first time): _"'Putting it live' means copying your app to a
   computer on the internet so anyone with the link can use it. Ready?"_ Wait for yes.

2. **Pick the host that matches the stack** and say why in one line:
   - Next.js / web app → **Vercel** — "free to start, made for this kind of app."
   - Static / landing page → **Vercel or Netlify** — "free, instant."
   - Node service / needs a database always-on → **Railway** — "one dashboard for the app + its data."
     Pick per project; don't force one host on everything.

3. **Confirm anything that costs money or goes public** before doing it. Free tiers first. If a paid
   step is unavoidable, say so plainly and get a yes.

4. **Handle secrets the safe way.** Any API keys / passwords go into the **host's settings**
   (its secret store), NEVER into the code or the public link. If the host needs the user to log in
   interactively, tell them to paste this into the chat: `! <login command>` (e.g. `! vercel login`)
   — explain it just opens a browser to sign in.

5. **Deploy, then verify it's REALLY live.** After deploying, actually open the public URL and confirm
   it loads and the main feature works. Don't claim it's live until you've checked.

6. **Hand back the link.** _"🎉 It's live! Anyone with this link can use it now: <URL>.
   Want me to make a save point of this version? (`/buddy save`)"_

7. **Update the breadcrumb.** Record the live URL and host in `PROJECT.md`.

## Guardrails

- Never expose a secret in client-side code or the public build. If you find one, stop and move it
  server-side first (see `references/check.md`).
- If the deploy fails, translate the reason plainly and offer `/buddy fix` — don't paste the raw log.
- Re-deploying later is just running `/buddy finish` again; tell them that so it feels repeatable.
