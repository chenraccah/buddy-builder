# 🛠️ Buddy Builder

**A calm senior developer that sits next to you and does the techy stuff — so you don't have to.**

Buddy Builder is for people who have great ideas but freeze at words like _git_, _deploy_, _database_,
or _API_. You describe what you want in your own words; buddy makes the technical decisions, does the
work, keeps you safe, and explains everything in plain language. No terminal, no jargon, no fear.

Just type **`buddy`**.

---

## Install (copy–paste these two lines into Claude Code)

```
/plugin marketplace add chenraccah/buddy-builder
/plugin install buddy-builder@buddy-builder
```

Then start anything with:

```
/buddy start
```

…and just describe your idea. That's it.

> Not on GitHub yet? You can also add it from a local folder:
> `/plugin marketplace add /path/to/buddy-builder`

---

## What you can say

| Type this           | And buddy will…                                                        |
| ------------------- | ---------------------------------------------------------------------- |
| `/buddy start`      | Turn your idea into a real thing running on your computer              |
| `/buddy save`       | Make a safe backup you can always go back to _(this is "git")_         |
| `/buddy test`       | Double-check everything works — and write the checks if there are none |
| `/buddy finish`     | Put it on the internet for others to use _(this is "deploy")_          |
| `/buddy connect-ai` | Let your app talk to Claude _(this is an "API")_                       |
| `/buddy agent`      | Give your app a smart assistant that can actually do tasks             |
| `/buddy check`      | Make sure nothing secret is exposed and it still runs                  |
| `/buddy explain`    | Ask "what is this?" about anything — no question is too basic          |
| `/buddy fix`        | Something's wrong? buddy finds it and fixes it, calmly                 |
| `/buddy help`       | Show the whole menu                                                    |

You don't have to remember these — type `/buddy help` any time, or just describe what you want.

---

## The promises buddy keeps

- **No jargon.** The first time a techy word comes up, you get one plain sentence and a everyday
  comparison — then it moves on. (git = "save points in a video game.")
- **You never touch a terminal.** buddy runs everything and tells you the result, not the mechanics.
- **Your secrets stay secret.** Passwords and keys are never saved to backups or put online. buddy
  checks every time.
- **Nothing is ever lost.** buddy makes save points you can always return to.
- **Nothing scary happens without a yes.** Putting things online or anything that costs money is
  always confirmed with you first.

---

## For AI features

`/buddy connect-ai` and `/buddy agent` use the [Claude API](https://console.anthropic.com). You'll
need a free account and a key (buddy walks you through getting one, and shows you how to watch the
small usage cost). buddy always keeps your key private and server-side.

---

## Requirements

- [Claude Code](https://claude.com/claude-code)
- Git installed (buddy uses it for save points; if it's missing, buddy will tell you in plain words)

---

_Made with ❤️ for everyone who was told "you're not technical."_
