# Buddy Builder — design notes

**Official name:** Buddy Builder. **Invoked as:** `buddy` (e.g. `/buddy start`).
**Audience:** non-technical builders who often don't know what git, deploy, database, or API mean,
and who tend to write long, inefficient prompts. Most want to integrate AI / agents.

## Goal

A single skill that acts like a calm senior developer sitting next to a beginner: it makes the
scary/boring technical decisions for them, explains every choice in one plain sentence, keeps them
safe (no leaked keys, no lost work), and does the technical work so they never touch a terminal.

## Shape

One skill, routed by an action keyword. Lean `SKILL.md` (always loaded: routing + prime directive +
5 core behaviors + safety) with per-action depth in `references/*.md` (progressive disclosure).

### Actions (10)

| action       | plain meaning                                                                  |
| ------------ | ------------------------------------------------------------------------------ |
| `start`      | idea → real project running locally, backed up, with a breadcrumb file         |
| `save`       | a safe "save point" (git) with a secret check first                            |
| `test`       | run tests — or **write** a starter suite if none exist — and translate results |
| `finish`     | deploy to a public URL, secrets kept server-side, verified live                |
| `connect-ai` | one working Claude API call (the gentle on-ramp)                               |
| `agent`      | a real agent: system prompt + tools + loop, via the Agent SDK                  |
| `check`      | safety sweep: secrets, exposed keys, does-it-still-run                         |
| `explain`    | glossary-on-demand — "what is this?" about anything                            |
| `fix`        | calm, systematic debugging in plain language                                   |
| `help`       | human-framed menu                                                              |

## Key decisions (from brainstorming)

1. **Format:** one skill + action keyword — one thing to remember.
2. **Technical decisions:** opinionated golden path, but **detect the project type first**, then apply
   the blessed default for that type, explained in one line, override offered once.
3. **Prompt inefficiency:** solved at the root — every action does brain-dump → tiny-spec-confirm,
   plus one light teaching tip. No lectures.
4. **"Agent" means an AI feature inside their app** (Agent SDK), distinct from `connect-ai` (a single
   API call). Not a Claude Code sub-agent.
5. **Prime directive — assume zero vocabulary:** never make the user run commands or read raw output;
   the first time a term is unavoidable, one plain sentence + an everyday analogy.

## Non-negotiable safety

`.env` always gitignored; secrets never committed or client-side; keys server-side only; confirm
before deploy/push/spend/irreversible; secret-scan before every save.

## AI correctness

`connect-ai` and `agent` MUST consult the `claude-api` skill for current model IDs and SDK usage
rather than relying on memory; default to the latest Claude models.

## Deliberately out of scope (YAGNI for v1)

Multi-cloud config, CI/CD, coverage gates, team/PR workflows — they overwhelm a solo beginner.
