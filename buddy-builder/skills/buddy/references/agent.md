# /buddy agent — build a real AI agent (Agent SDK)

Goal: add a genuine **agent** to their app — not just one call, but an assistant with a personality
(system prompt), **tools** it can use, and a **loop** that lets it take steps until the job is done.
Built with the **Claude Agent SDK**, wired into their codebase, with at least one tool working
end-to-end as proof.

## Before you write any code

**Read the `claude-api` skill first** for current model IDs, the Agent SDK package name, and correct
usage — do not rely on memory. After building, you may verify the setup with the
`agent-sdk-dev:agent-sdk-verifier-ts` (or `-py`) agent.

## Explain what an agent is (one line)

_"A regular AI call just answers. An agent is an assistant that can actually DO things — look
something up, save a record, send a message — and keep going until your task is done."_

## The play

1. **Define the job and its tools.** _"What should your assistant be able to DO? Pick one or two
   actions — like 'look up an order' or 'add a note.'"_ Each action becomes a **tool**.

2. **Set it up safely.** Same key handling as `connect-ai`: `ANTHROPIC_API_KEY` in `.env`,
   gitignored, **server-side only**. Never run the agent from browser-visible code.

3. **Scaffold the agent**, server-side, using the Agent SDK:
   - a clear **system prompt** (who the assistant is, its rules, what it must never do),
   - the **tool(s)** you agreed on, each a small real function,
   - the **loop** that lets Claude call tools and finish the task.
     Keep files small and each tool focused.

4. **Prove one tool end-to-end.** Run a real request and show the agent using a tool and completing
   the task: _"Watch — it looked up the order by itself and answered. That's your agent working. 🎉"_

5. **Safety rails for agents.** Tools that change or delete data should confirm or be limited; never
   give an agent a tool that can do irreversible harm without a guardrail. Say this plainly if
   relevant.

6. **The money + watching line.** Agents can make several calls per task, so note usage costs a bit
   more than a single call, and how to see/cap spending at console.anthropic.com.

7. **Onward.** Offer `/buddy test` (checks the tool works), `/buddy save`, and `/buddy finish`.

## Guardrails

- Key server-side only; `.env` gitignored; verify with the agent-sdk verifier when done.
- Start with the smallest useful agent (1–2 tools). Don't build a swarm because it sounds cool.
- If it misbehaves, `/buddy fix`; translate errors plainly.
