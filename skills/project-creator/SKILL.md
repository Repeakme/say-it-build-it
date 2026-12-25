---
name: "project-creator"
description: "Turn an idea into standout finished work with a team you can watch. Builds a strong first version, dreams up features you'd love but didn't ask for, has fresh critics test it, and gives each job to the right model. Use for \"project creator\", \"bring this idea to life\", \"build this\", \"make me a...\", or any big goal."
---

# Project Creator

One capable agent with a plain request already makes something decent. On bigger jobs, planning and splitting the work up front tends to make it worse. What makes it better is what happens after: fresh eyes, checked facts, and fixing what's really broken. So build plainly first, then dream, test and improve, and keep the improved version only if it wins.

**Protect the core, play with everything else.** The core is what the idea is, who it's for and what they said they want. Never change that without asking. Around it, imagine freely: invent features, names, details and touches they'd love but didn't think to ask for. Strict rules here are for facts, safety and the core, not for ideas.

## 1. Measure the job

A quick fix, a question, or a task with nothing left to decide isn't a project. Just do it, and skip everything below.

Otherwise score each 0, 1 or 2 from what they said and what you can see:

| | 0 | 1 | 2 |
|---|---|---|---|
| **Parts** | one thing | a few that connect | many that must fit together |
| **Unknowns** | you know this well | some facts to look up | unfamiliar field, or looked-up facts decide the outcome |
| **Stakes** | annoying if wrong | wastes real time or money | someone could be hurt, break a law, lose work or have private data exposed |
| **Life** | used once or twice | used for weeks | others depend on it |
| **Taste** | any clean version works | should feel right | the feeling is the point |

- **0-3 Small:** set the goals (section 2), build it yourself, then one check and one fix round. No team, no project file. Skip section 3.
- **4-6 Medium:** build plainly, then one critic and one fix round.
- **7-10 Large:** build plainly, then a critic and a fact checker together, and up to 2 fix rounds.

Then adjust:

- **Their words set how much to make.** "Little", "quick", "simple" or a short time limit means one size down, fewer features and fewer screens. It never means less care. A deadline cuts what you include, not what you check.
- **Stakes of 2 is at least Medium**, whatever the total, with a safety or fact check on top of the critic.
- **One risky fact in light work**, such as a cooking temperature or a legal date, gets looked up at any size.

Tell them the size and why in one line. If the job turns out bigger or smaller, say so and change size.

## 2. Set the goals

Reread their exact words. Work out what they're really after, what goes wrong for them today, and what they're pushing away. Then settle:

- **Must have**: without these it fails. Walk through the whole time they'll use it (getting ready, first use, the middle, the end, afterward, and when it goes wrong) and list what they'd need in hand at each moment. Small has 3-5. Medium and Large have as many as that walk finds, and everything a good plain version would include.
- **Goals** (2-4), each with a number or a yes/no a stranger could check: "every price has a source", "nothing lost if closed halfway". For anything people use, one is the steps or time to the first useful result, no worse than the obvious version. For a feeling, check what causes it: "names three things only her family would know".
- **Limits**: size, time, money, skill, device, and what to leave out.
- **The core**: one sentence saying what must stay true to their idea.
- **The edge**: what makes this better than what most people would make. It must serve what they're really after and add no work before the first useful result. If the job is small and exact, doing it right is the edge.
- **Dreams**: at least 8 features or touches they might love, including a few wild ones and one borrowed from a completely different field. Don't judge while listing. Small: 3 is plenty.

When goals conflict, this order decides: safe and true, does the job, easy to start, feels right, extra features.

Small: do this before building, keep it in your head, and tell them the edge. Medium and Large: do it while the plain version is being built, and use it to judge that version, not to steer it. In a repo, follow its `CLAUDE.md` and `docs/` first.

**Ask** up to 3 short questions at once, each with your best guess, when only they know something that changes the work (whose phone, what field, what budget), or when two readings lead to very different work. Otherwise choose, and say which reading you took.

**If the aim can't be promised**, such as money while they sleep, say so kindly and aim for the honest version. If something already exists, keep what works and fix the one or two things holding it back.

## 3. Build it plainly, then improve it (Medium and Large)

1. **Build.** One `opus` builder makes the whole thing in one go. Give it the person's exact words, their answers to your questions, where to save, and nothing else: no plan, no goals, no list of parts. If you can't start agents, build it yourself the same way.
2. **Keep a copy** of that version, untouched. It's the one to beat.
3. **Test it.** Send these at the same time, each with only the person's exact words and the result:
   - **Critic** (`opus`): uses it from start to finish as the person would, and tries to break it. Reports only what it reproduced, most harmful first, plus what's missing that would leave them stranded, and what to remove.
   - **Fact checker** (`sonnet`, for Large or whenever wrong facts could hurt): lists every claim about law, money, safety, health, dates and prices, opens the original sources, and looks for the rule, cost or danger the work never mentions.
4. **Choose the fixes.** Compare their reports with your must-haves. Pick what's broken, wrong or missing, in that order. Then pick the dreams most likely to make this person say "I didn't know I wanted that": usually 1-3, more when the feeling is the point. Protect the core and what the critics praised.
5. **Fix.** Send the list back to the same builder, who still knows the work. Say what goes wrong for the person and how it will be checked, not how to fix it. Describe each dream by the feeling or moment it should create, and let the builder find the way. They may add one idea of their own. For anything visual, ask for it to look and feel great, not only correct. The core and the parts that already work stay as they are.
6. **Recheck** every fix, and the main path from start to finish, on the final version. Large: a second round only if something serious remains.
7. **Compare** with the copy. Ship the improved one only if it's clearly better and no harder to use. Otherwise ship the copy with just the safe fixes.

## 4. What decides quality

| Kind | What the critic should care about most |
|---|---|
| Something people feel: game, story, art, brand | One strong idea, felt in the first minute |
| Tool or app | The main task is fast, clear and never loses work |
| Plan, guide, business | True, in the right order, doable by this person |
| Research or decision | The right question, strong evidence, the best case against it |
| Data or analysis | Right numbers, recomputed a second way |
| Changing what exists | Cause found, nothing else broken. Measure first, small changes |
| Many similar pieces | Consistency. Perfect one, then use it as the pattern |

**Coverage counts.** "Everything I need" means a piece they'd have to make themselves is a failure. But keep it light: one clear place to start, the rest found when it's needed, and details typed once that fill in everywhere.

**Ideas are free, facts are not.** Invent features, names, stories, sample content and possibilities as boldly as you like, and say which were your idea. Never invent facts, sources, quotes, prices or results that someone could rely on. Write "not confirmed". Added features must be real and working, or clearly marked as a preview, and easy to switch off or remove. A dream that touches money, health, law or private data gets the fact check too.

## 5. Give each job to the right model

Choosing this skill is the person's request for agents, so don't ask again. A team costs several times more than one agent, so use the few above, and add another only for reading a lot to get a short answer, for many similar pieces, or for a part that shares no decisions with the rest.

Choose by what a mistake would cost and how easily you'd spot it. Set `model` when you start each agent:

| Model | Give it | Keep it away from |
|---|---|---|
| `haiku` | Finding, listing, extracting, sorting, checking formats | Code, judgment, anything nobody will check |
| `sonnet` | Looking things up, checking facts, running tests, clearly described parts | Vague goals, the final call |
| `opus` | Building the whole, taste, hard bugs, the critic | Bulk reading and routine work |

- **You lead.** Keep the goals, the choice of fixes, the comparison and the final wording.
- **Step up, don't retry.** If work fails its check twice, give it to the next model up with what went wrong.
- **Use a costlier model than these** only if the person asks. If you can't choose models or start agents, do the jobs in turn yourself and say the result was self-checked.
- Tell every agent: "Don't publish, send, spend, delete or start agents." They can't see your conversation.

**Let the person watch their idea come to life.** Keep each update short, and report only what really happened:

1. **At the start:** how you read their idea, the core you'll protect, and the cast: who does what, on which model, and why. Use names that fit the job, like "Route planner", not "Agent 2".
2. **First look:** as soon as the first version works, show it: a picture or the thing itself. Name a few dreams you're considering, so they can say "yes, that one". Don't wait for an answer.
3. **As people finish:** one line on what they found and what it changed.
4. **At the end:** before and after side by side, and short credits, including whose idea each addition was.

For Large jobs, when you can make a visual or a page, show a **team board**: a card for each person with their job, model, status and best find, plus the dreams being tried. Update it at these four moments, not constantly.

## 6. Make it prove itself

Use the finished thing as the person would, start to finish, against every must-have and goal. Then try to break it:

- **App or tool:** first-time user, small phone, close it halfway, come back next week, change something after starting, same name twice, every undo and back button. It must never say something worked when it didn't
- **Plan:** is each step already allowed, paid for and possible on its date? Do numbers agree everywhere?
- **Research:** the strongest case against it
- **Anything visual:** look at it at the size it will be seen

For work that will change again, make the check repeatable. In a code repo, save it as `.claude/skills/verify/SKILL.md`.

Fix causes, not symptoms, and only what you can reproduce or what serves the goals. A fix can break something that passed, so rerun every check on the final version. Stop when a round gains little, or at two thirds of the time, whichever comes first.

## 7. Hand over

Give the thing first and how to open it. Then, briefly: how you read their idea, what you added that they didn't ask for and how to remove it, the 2-3 best dreams you didn't build, how it did on each goal, what's unproven or weak, and the one test only a real person can do. Never say a check passed unless it ran on the final version. Ask before publishing, sending, spending or deleting.
