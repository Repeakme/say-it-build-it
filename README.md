# Say It, Build It

**Describe it in your own words. Get real work back.**

Skills for building what you want to build! Made for AI agents, and for people who know what they want but not the technical words for it. A skill is a folder with a set of instructions your agent reads when a job calls for it.

## The skills

| Skill | You bring | You get |
|---|---|---|
| [jargon-translator](skills/jargon-translator/SKILL.md) | "It keeps sliding after I let go" | The proper term, plus a prompt or report that uses it |
| [project-creator](skills/project-creator/SKILL.md) | One goal | A plan, parallel agent teams, and a finished result that has been tested |

They work well together: translate the idea first, then build it.

### jargon-translator

Turns plain descriptions into precise terms for games, software and medical wording.

> **You:** My character still slides after I let go of the stick, and in some games you can still jump just after leaving a ledge. I want that.
>
> **It finds:** low deceleration (the slide) and *coyote time* (the late jump), then writes a prompt a coding agent can act on.

It asks when two terms could fit, and marks missing details as `[not specified]` instead of guessing.

**Medical wording:** it rewords what was reported. It does not diagnose, and a qualified clinician must review the result. Don't put patient names or other identifying details into an AI tool unless your workplace has approved it.

### project-creator

Takes an idea and works out what you really meant, not just what you typed.

1. **Reads you.** It writes down what you asked for, what you're really after, and what you didn't say.
2. **Researches first.** Great examples, insider knowledge, and the rules or bans people miss.
3. **Picks an approach for the job.** A game, an app, a business plan and a research question are each run differently.
4. **Equips specialists.** Each gets craft notes, an example to match, traps to avoid and a check to run. Only telling an agent "you are an expert" [doesn't reliably help accuracy](https://arxiv.org/abs/2512.05858).
5. **Shows you the team.** A cast list, short updates, and credits for who did what.
6. **Brings in outside critics.** A new version is kept only if it beats the old one.

It invents ideas and design freely and logs its guesses. It is told never to make up facts, sources or test results, and to ask before spending, publishing, sending or deleting.

**See the difference.** Both of these came from the same request: *"make me an app that helps me wind down at night. i always end up scrolling til 1am. i want it to feel like someone's turning the lights off for me, not another habit tracker that guilts me"*

- [With the skill](examples/lights-out-with-skill.html): you're in your own bed, watching the hall go dark.
- [Without it](examples/lights-out-without-skill.html): a charming dollhouse, seen from outside.

**Blind comparisons, same request with and without the skill** (AI judges):

| Request | With | Without | Judges |
|---|---|---|---|
| Wind-down app | 42 to 42.5 of 50 | 35.5 to 36.5 | 3 of 3 chose the skill, 77% sure |
| Hot sauce business plan | 47 and 48.5 of 60 | 43 | 2 of 2 chose the skill, about 60% sure |

These are two requests with one run each, so treat them as a good sign, not proof. The app result is also flattered: the skill's text then held an example about dimming lights like a theatre, which matched that request and shows up in the app's plan. That example is gone. The skill has been revised since and not retested. It is also much slower: the app took about 90 minutes instead of 10, partly from slow image rendering. An earlier game made with the first versions is [here](examples/lighthouse-game.html).

## Install

**Claude app:** download this repo, zip the folder of the skill you want (for example `skills/project-creator`), and upload it where you manage your skills.

**Claude Code, Cursor, Codex and others:**

```bash
npx skills add Repeakme/say-it-buildit
```

Then ask in your own words, or name the skill: "project creator: build me a study app".

## Add a skill or a word

Know a plain phrase that should map to a proper term? Open an issue with the phrase, the term, and anything it is often confused with. Please leave out real patient or customer details.

New skills go in `skills/<name>/SKILL.md`, with a name and a one-line description of when to use them at the top.

## Credits

project-creator was informed by ideas in [pstack](https://github.com/backnotprop/pstack) by Lauren Tan, [Superpowers](https://github.com/obra/superpowers) by Jesse Vincent, [Addy Osmani's agent skills](https://github.com/addyosmani/agent-skills) and [Opus 5.6 guide](https://claude.dev/blog/getting-the-most-out-of-opus-5-6/), and Anthropic's posts on [multi-agent research](https://www.anthropic.com/engineering/multi-agent-research-system) and [long-running app building](https://www.anthropic.com/engineering/harness-design-long-running-apps). This is an independent project, not affiliated with any of them.

## License

[MIT](LICENSE)
