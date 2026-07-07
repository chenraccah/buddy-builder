# /buddy connect-ai — add one Claude API call

Goal: the gentle on-ramp. End with **one real, working Claude call** in their app and a moment of
_"whoa, my app just talked to Claude."_ This is the simpler sibling of `/buddy agent`.

## Before you write any code

**Read the `claude-api` skill first** for the current model IDs and SDK usage — do not rely on memory.
Default to the latest Claude model it lists. Everything below is the wrapper around that.

## The play

1. **Confirm the one thing.** _"What should Claude do for your app — summarize text? answer
   questions? sort things into categories? Pick one to start."_

2. **Explain the key, plainly, and get one.** _"To let your app talk to Claude, it needs a key — think
   of it as a password. You get it at console.anthropic.com. It costs a little per use; I'll show you
   how to watch that."_ Walk them to the key.

3. **Store the key safely.** Put it in `.env` as `ANTHROPIC_API_KEY`. Confirm `.env` is in
   `.gitignore`. Say: _"Your key goes in a secret note only your app can read — never in the code
   people can see."_ The key is used **server-side only**.

4. **Add the SDK and write the call.** Install the Anthropic SDK. Write a small **server-side**
   function/route (never in browser-visible code) that makes the one call you agreed on. Keep it tiny
   and readable.

5. **Prove it works.** Run it and show the real response: _"Here's Claude answering, live inside your
   app: '…'. It works! 🎉"_

6. **The money line.** _"Each use costs a small amount. You can see spending at console.anthropic.com,
   and set a monthly cap so it can never surprise you."_

7. **Point onward.** _"Want it to do more than one step — use tools, take actions? That's `/buddy
agent`."_ Offer `/buddy save`.

## Guardrails

- Key **server-side only**, `.env` gitignored, never in client code or the public build.
- Don't over-build — one clean call. Resist adding streaming, retries, etc. unless asked.
- If the call errors, translate plainly and offer `/buddy fix`.
