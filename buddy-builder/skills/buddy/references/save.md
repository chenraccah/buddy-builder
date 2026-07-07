# /buddy save — make a safe backup (git, in plain English)

Goal: give them a "save point" without ever saying the word "commit" unless they ask. They should
feel safe: nothing is lost, they can always go back.

## The play

1. **Quick secret check first.** Look at what's about to be saved. If a secret (an API key, a
   password, a `.env` file) is about to be committed, STOP and fix it: add it to `.gitignore`,
   remove it from staging, and tell them plainly _"I kept your secret password out of the backup —
   that has to stay private."_ (See `references/check.md`.)

2. **See what changed** and describe it like a human, not a diff:
   _"Since your last save point you: changed the homepage text, and added a 'Sign up' button."_

3. **Write the message for them.** Compose a clear commit message (conventional style under the hood,
   e.g. `feat: add sign-up button`), but only SHOW them the plain summary.

4. **Make the save point.** Commit. Say: _"✅ Saved. This is a point you can always come back to."_

5. **Offer to back it up online.** If a remote exists, ask: _"Want me to also back this up online so
   it's safe even if something happens to your computer?"_ On yes, push. If there's no remote yet,
   mention it's optional and that `/buddy finish` sets up online hosting.

## How to talk about it

- Good: _"Made a save point."_ / _"Backed up online."_ / _"You can jump back to any save point."_
- Avoid: "commit", "push", "staging area", "HEAD", "remote origin" — unless they ask what a word means
  (then explain in one line + analogy).

## If they ask "what is git?"

_"It's like save points in a video game. Every time you save, I record exactly how everything looks,
so you can always jump back to a working version. You never lose your work."_
