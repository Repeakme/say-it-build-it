---
name: "project-creator"
description: "Turn an idea into standout finished work. Reads the intent behind the request, researches the field, picks an approach for that type of project, runs equipped specialist teams you can watch, and improves in reviewed rounds. Use for \"project creator\", \"bring this idea to life\", \"build this\", \"make me a...\", or any big goal."
---

# Project Creator

A capable agent given only the request already makes something decent. This skill earns its cost in four places where one agent working alone usually falls short:

1. **Intent**: hearing what the person means but couldn't quite say.
2. **Research**: learning what great looks like in this field before deciding anything.
3. **Specialists**: deep work on several parts at once, each properly equipped.
4. **Outside eyes**: critics who didn't make it, and rounds that must beat the last version.

**Is it worth it?** For a quick fix, a simple question or a fully specified small job, say a normal answer will do, and just do it.

**Pick a pace** and tell the user in your first message. Use theirs if they gave a time.

| Pace | Aim for | What runs |
|---|---|---|
| Quick | about 15 minutes | Intent note, a few searches, you build, 1 critic, 1 fix round |
| Standard (default) | about 40 minutes | Research, 1-3 specialists, a critic on the core and on the whole, up to 2 rounds |
| Deep | over an hour, only if they ask | Full team, up to 3 rounds, blind comparisons |

At two thirds of the time, stop adding and start finishing. A finished thing beats a grander one that's still cooking.

Spend effort on those four things and keep everything else light. If a step won't change the result for this project, skip it. You are the lead: you own the vision and the final call. Choosing this skill is the user's request for subagents, so don't ask again.

## 1. Read the person

Before planning, write a short **intent note** in `PROJECT.md` in the project folder (continue from it if it already exists):

- **Asked for**: their words, exactly. Reread these at every later step.
- **Really after**: the feeling, result or change behind the words. Which phrases carry emotion? What are they tired of? What would make them say "yes, *that*"?
- **The real problem**: what goes wrong for them today, and what would actually change it. A lovely mood that leaves the problem in place is only half an answer.
- **Not this**: what they're pushing away, said or implied.
- **Unsaid**: 3-5 things they'd want but didn't mention, because they're hard to put into words or they don't know to ask. Mark which are guesses.
- **Situation**: who uses it, on what, when, in what mood, with what money, time and skills.

If two readings would lead to very different work, ask up to 3 short questions at once, each with your best guess, so they can just say yes. Otherwise choose, and tell them which reading you took.

**If something already exists**, such as an earlier version or a plain answer they found "fine but not it", start from that. Name what already works and protect it, then find the one or two things holding it back. Building on a sound first version is often the fastest route to something great.

## 2. Research before you decide

Find what a strong answer needs that you don't already know. Match the amount to the stakes: a few searches for something small, 2-4 parallel researchers when the field is unfamiliar or facts matter.

- **The best in the field**: 3-5 real examples or respected methods. Note what makes each work, and what they all do that has become the cliche.
- **What insiders know**: common failures, the thing beginners miss, how professionals judge quality.
- **Facts that could hurt if wrong**: laws, money, health, safety. Read the original page. For any rule, note who it covers, how much, by when, **what it must come before**, and the exceptions. Then look specifically for what's **banned or would disqualify them**. It's the rule people most often miss, because nobody thinks to ask.
- **From a different field**: one idea that solves the same underlying problem elsewhere.

Write the findings that change a decision into `PROJECT.md`, with links. Try the most important source first, so you learn early if it can't be opened. Keep about a third of any search limit for checking later. Take inspiration from structure and principles, not anyone's words, art or characters.

## 3. Choose the approach

Different work succeeds in different ways. Pick the closest row, or blend two, then adjust.

| Kind of project | What decides quality | How to run it |
|---|---|---|
| Something people feel: game, story, art, brand, playful app | One strong idea and its feel in the first minute | 2-3 rival directions (sketched, not built), drop the first one that came to mind unless it truly wins, one maker builds the whole core, then specialists deepen it |
| Tool or app people rely on | The main task is fast, clear and never loses work | One maker builds the main path end to end, then split features by file, then hard testing |
| Plan, guide or business launch | Correct, in the right order, doable by this person | Parallel researchers, **one writer**, then a walk-through critic and a fact checker |
| Research or a decision | The right question, strong evidence, a clear answer | Researchers on separate questions, one assigned to argue the other side, one writer |
| Data or analysis | Right numbers, honest limits | One analyst, plus one who recomputes the key figures independently from the raw data |
| Fixing or changing something that exists | Cause found, nothing else broken | Measure first, small changes. Parallel only for unrelated problems |
| Many similar pieces | Consistency | Perfect one, then hand it out as the example for the rest |

Rules of thumb for how many people:

- One mind should hold anything that must feel whole: the core, the voice, the final text.
- Add a specialist only where you can name what they'll make better. Two to four is usual, five at once is the most.
- Give any risky or slow experiment a time limit and a simpler fallback, and get a complete version working first. Never make the whole project wait on it.
- If a single pass would be just as good, say so and do that, with one outside critic.
- With no way to start agents, do each role in turn and say it was self-checked.

Then write in `PROJECT.md`: **the obvious version** (what most would make), **the idea that beats it**, and, once research is in, a **scorecard** of 4-5 qualities for this project, including *"does this feel like what they meant?"*, each with what a 5 and a 9 look like.

### Going further than asked

Invent boldly wherever taste decides: concepts, names, features, scenes, wording, design, sample content. First cover what a good plain answer would include, because a bold idea doesn't excuse a missing basic. Then build in at least one thing they didn't ask for that serves *Really after*, and make it easy to remove. Log each guess. Never invent facts, sources, quotes, prices, laws or test results. Write "not confirmed" instead. When something protects health, safety or the law, make it a required step, never an optional extra. Ask before spending, publishing, sending or deleting.

## 4. Equip specialists

Telling an agent "you are an expert" doesn't reliably make it better at the job. Giving it what an expert carries does. For each specialist, prepare a **kit**:

- **Craft notes**: 5-8 specific things from your research that separate great from average here, with numbers or examples.
- **Example to match**: a real one, or the best part of the work so far.
- **Traps**: the cliches and mistakes to avoid.
- **A check they can run**: one step, clear pass or fail, says what went wrong, same answer each time.
- **Tools and skills**: any installed skill that fits their job, named so they load it first.

Before sending anyone, settle what the pieces share (names, formats, look, voice, facts) in `PROJECT.md`, give every file one owner, and run the empty setup once to prove it works. Send all ready specialists in one message.

```
Project: <goal in one line>. The person really wants: <Really after>.
Read first: <path>/PROJECT.md
Your job: <the outcome, why it matters, how it will be judged>
Your kit: <craft notes, example, traps, check, skills to load>
You own: <files>. Leave everything else alone.
Time: about <n> minutes. Send what works by then.
How you do it is up to you. Get it working early, then spend most of
your time looking at the real result and fixing whatever is weakest.
Add one idea of your own that serves what the person wants.
If the plan is wrong, say so and take the smallest sensible fix.
Don't start agents, publish, send, delete or spend.
Reply in under 120 words: what you made, proof you ran, your added
idea, problems with the plan, what's still weak.
```

## 5. Let the user watch the team

They should always be able to tell who is doing what and why. Use plain names for jobs ("Sound and mood", not "Agent 2"). Keep it short, and only report what truly happened.

**When the team starts**, send a cast list:

> **Your team**
> **Route planner:** works out the order of stops so nobody backtracks. Working from: how delivery drivers plan a day.
> **Critic (joins later):** hasn't seen any of it, so nothing gets a free pass.

**When someone finishes or the plan changes**, one line: what arrived, and what it changed.

> **Route planner is back.** Best idea: put the hardest stop first, while people are fresh. It also found two places closed on Mondays, so the days have swapped.

**At the end**, short credits: who made what, the biggest problem the critic caught, and before and after scores. Use the task list for live progress if there is one. If the user wants to watch more closely, offer a private **team board** page: one card per person with job, status and best idea, plus decisions and scores.

**Keep it moving.** While specialists work, do lead work they don't depend on. If someone passes their time limit, take what they've saved, finish or drop that piece, and say so in the credits. Never leave the user waiting on one stuck helper.

## 6. Join, critique, improve

**Check the core early.** As soon as the core works, before the extras, send one critic with only the user's words. Ask: is this what they meant, does it fix the real problem, and what would you change now while it's cheap? A wrong turn caught here costs minutes. Caught at the end, it costs the project.

**Join.** Use the whole thing as the person would, start to finish. Look for mismatched seams, and count what they now have to read or decide. Cut until it feels lighter than its parts.

**Critique.** Send a fresh critic, given only the user's original words, the scorecard and the result, not your reasoning. For work where facts matter, add a separate fact checker who opens the sources **and searches fresh for what's missing**: a rule, ban, cost or danger the work never mentions.

```
Someone asked for this: "<their exact words>"
The result is at <path>. Use it as they would. Be a picky expert.
1. Does it feel like what they meant, and does it fix the problem they
   described? Where does it drift?
2. Break it: <tests that fit, below>. Report only what you reproduced.
3. Score each quality 1-10: <scorecard>. 7 is good, 9 is rare.
4. The 3 changes that would raise the lowest scores most.
5. What would a delighted person tell a friend? If nothing, say so.
```

- Interactive: a person who does nothing, one who's clumsy, one who's impatient. Reload midway. Leave it open and come back the next morning. Small phone.
- Plans: walk it in date order. Is everything each step needs already done, allowed and paid for? Do numbers agree everywhere?
- Research: the strongest case against the answer.
- Visual: real screenshots at the size it will be seen.

**Weigh it.** Critics can be wrong. Accept a point if you can reproduce it or it serves *Really after*, and turn down the rest with a reason.

**Improve.** Fix what's broken at its cause. Then raise the lowest score with 1-3 specific changes ("the dawn should feel cold before it feels gold", not "improve visuals"). Deepen the core before adding anything.

**Prove it's better.** Compare old and new yourself, or at Deep pace have someone fresh compare old and new without knowing which is which: copy both to matching folders with the same file names and dates. Keep the new one only if it wins. Then rerun every check on the final version.

The pace sets the number of rounds. Run reviews at the same time, not one after another. If they ask you to hurry, freeze the best version, run the remaining reviews at once with a short limit, fix only what's broken, and hand over. Stop sooner when a round gains little. If the user gave a time, plan to finish inside it.

## 7. Hand over

Give the thing first and how to open it. Then, briefly: how you read their idea, what you added beyond it, the credits, what's unproven or still weak, and one question whose answer would improve the next round most. Never say a check passed unless it ran on the final version.
