# Say It, Build It

**Describe it in your own words. Get real work back.**

Skills for building what you want to build! Made for AI agents, and for people who know what they want but not the technical words for it. A skill is a folder with a set of instructions your agent reads when a job calls for it.

## The skills

| Skill | You bring | You get |
|---|---|---|
| [jargon-translator](skills/jargon-translator/SKILL.md) | "It keeps sliding after I let go" | The proper term, plus a prompt or report that uses it |
| [project-creator](skills/project-creator/SKILL.md) | One goal | A finished, tested result, with ideas you didn't think to ask for |
| [verify-anything](skills/verify-anything/SKILL.md) | Something you made | What works, what's broken, and what couldn't be checked |

They work well together: translate the idea, build it, then check it.

### jargon-translator

Turns plain descriptions into precise terms for games, software and medical wording.

> **You:** My character still slides after I let go of the stick, and in some games you can still jump just after leaving a ledge. I want that.
>
> **It finds:** low deceleration (the slide) and *coyote time* (the late jump), then writes a prompt a coding agent can act on.

It asks when two terms could fit, and marks missing details as `[not specified]` instead of guessing.

**Medical wording:** it rewords what was reported. It does not diagnose, and a qualified clinician must review the result. Don't put patient names or other identifying details into an AI tool unless your workplace has approved it.

### project-creator

Turns an idea into finished work, with a team you can watch. It protects the core of your idea and plays freely with everything around it.

1. **Sizes the job.** Small things stay small. Bigger ones get a team.
2. **Builds a strong first version** from your exact words, and shows it to you early.
3. **Dreams.** It lists features you might love but didn't ask for, and builds the best few.
4. **Sends in fresh eyes.** A critic tries to break it while a fact checker opens the sources.
5. **Fixes what they prove,** and ships the new version only if it beats the first.
6. **Shows you the team:** who is doing what, on which model, with before and after.

Each job goes to the model that suits it: Opus builds and critiques, Sonnet checks facts, Haiku finds and sorts.

It may invent ideas, never facts, sources or test results. It is told to ask before spending, publishing, sending or deleting.

**Does it beat a plain prompt?** Sometimes, and we kept the losses in. Two AI judges per row scored out of 60 without knowing which was which. Same request each time.

| Request | Version | With | Without | Judges chose |
|---|---|---|---|---|
| "What to cook tonight" phone page | Sized to the job | 52, 51 | 45, 44 | The skill, both |
| 4-week coding club kit | Team planned up front | 45, 48 | 50, 47 | Plain, both |
| Same kit, after fixes | One builder, more coverage | 43, 45 | 50, 48 | Plain, both |
| Pressure washing business kit | Build first, then critique | 47, 48 | 39, 40 | The skill, both, about 90% sure |

The losses are why it now builds first and critiques after. Read these as a good sign, not proof:

- Each row is one run, judged by AI.
- In the last row, the judges saw the kit just before one small final change.
- The newest parts (dreams, first look, team board) have not been tested yet.
- On bigger jobs it uses roughly 3 to 4 times as much as a plain prompt, and takes longer.

**Examples from the first version.** Both came from the same request: *"make me an app that helps me wind down at night. i always end up scrolling til 1am. i want it to feel like someone's turning the lights off for me, not another habit tracker that guilts me"*

- [With the skill](examples/lights-out-with-skill.html): you're in your own bed, watching the hall go dark.
- [Without it](examples/lights-out-without-skill.html): a charming dollhouse, seen from outside.

Judges preferred the skill for that app (3 of 3) and for a hot sauce business plan (2 of 2). The app result was flattered, because the skill's text then held a similar example, since removed. An earlier game is [here](examples/lighthouse-game.html).

### verify-anything

Checks that work does its job by using it the way a real person would. Reading it over doesn't count.

It covers apps, code, plans, research, numbers, documents, designs, skills and how-tos. For each one it sets a pass or fail finish line, tries to break the work, and says plainly what it couldn't check. If a project has its own `verify` skill, it uses that first.

> **You:** Is this plan right?
>
> **It finds:** the demo and the text-message registration are set for the same week, but approval can take weeks.

In one self-test it found mistakes planted in a plan, a table, a script, a guide and an email. The tester planted them itself, so that is weak evidence. For medical, legal, money or safety work, have a qualified person check it too.

## Install

**Claude app:** download this repo, zip the folder of the skill you want (for example `skills/project-creator`), and upload it where you manage your skills.

**Claude Code, Cursor, Codex and others:**

```bash
npx skills add Repeakme/say-it-build-it
```

Then ask in your own words, or name the skill: "project creator: build me a study app".

## Add a skill or a word

Know a plain phrase that should map to a proper term? Open an issue with the phrase, the term, and anything it is often confused with. Please leave out real patient or customer details.

New skills go in `skills/<name>/SKILL.md`, with a name and a one-line description of when to use them at the top.

## Credits

The first project-creator was informed by ideas in [pstack](https://github.com/backnotprop/pstack) by Lauren Tan, [Superpowers](https://github.com/obra/superpowers) by Jesse Vincent, [Addy Osmani's agent skills](https://github.com/addyosmani/agent-skills) and [Opus 5.6 guide](https://claude.dev/blog/getting-the-most-out-of-opus-5-6/), and Anthropic's posts on [multi-agent research](https://www.anthropic.com/engineering/multi-agent-research-system) and [long-running app building](https://www.anthropic.com/engineering/harness-design-long-running-apps). The current version also draws on Anthropic's guidance on [when to use multi-agent systems](https://claude.com/resources/articles/building-multi-agent-systems-when-and-how-to-use-them) and [writing skills](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices), and a [study of when subagents help](https://arxiv.org/pdf/2609.19759). This is an independent project, not affiliated with any of them.

## License

[MIT](LICENSE)
