---
name: "verify-anything"
description: "Check that work really does its job before calling it done. For \"verify\", \"test this\", \"check my plan\", or \"is this right\" about a piece of work. Not for plain factual questions."
---

# Verify anything

Prove the work does its job by using it the way its real user would. Reading it over and saying it looks good is not a check.

This covers apps, code, documents, plans, research, data, designs, skills and how-tos.

If the project has its own `verify` skill, use that first. It knows this project. Use this one for whatever it doesn't cover.

## 1. Name the finish line

If it's unclear which work they mean, take the latest piece and say so. Ask only if a wrong guess would waste real effort.

Write 3-5 statements a stranger could mark pass or fail. Take them from the person's own words first, then from the project's docs.

- Weak: "The guide is clear."
- Strong: "Someone who has never done this can finish step 4 using only what's on the page."

Put first whatever would hurt most if it were wrong: lost work, money, health, safety, privacy, law.

## 2. Pick the check that fits

| Work | Use it like this | Also try to break it |
|---|---|---|
| App or website | Do the main task start to finish in a real browser, at phone size | Close it halfway, go offline, tap twice, type something very long |
| Code or script | Run it on real-looking input and compare with a known answer | Empty, partly missing, huge and wrong input, and values exactly at each cut-off |
| Plan or guide | Walk it in date order as the person doing it | Is each step's requirement already done, allowed and paid for? |
| Research or advice | Open the source behind each claim the answer depends on | Search for the strongest case against it, and for what's newer |
| Numbers or data | Recompute the key figures from the raw data a second way | Totals, units, dates, duplicates, missing rows |
| Document or message | Read it as the recipient. What will they do next? | Names, dates, promises, and anything that contradicts itself |
| Design or slides | Look at the rendered result at the size it will be seen | Longest text, dark mode, small screen, gray scale |
| Skill or prompt | Run the same request with it and without it in fresh sessions, then compare. If you can't, say the comparison is unproven | A vague request, and one it should not handle |
| Physical or how-to | Check the order, tools and safety against a trusted source | What happens if a step goes wrong? |

Nothing fits? Ask: "What would the person do with this first, and what would make them stop trusting it?" Check that.

## 3. Trust the check

A check that can't fail proves nothing. Where you can, break a copy of the work on purpose and confirm the check notices.

If the work is yours to change and will change again, make the check repeatable. In a code repo, write it as an automatic test and save how to run it in `.claude/skills/verify/SKILL.md`, adding to that file if it exists.

## 4. Fix and rerun

- When asked only to check, report and change nothing.
- When the work is yours to finish, fix the cause, not the check, then rerun everything. A fix can break something that passed.
- Stop when everything passes, or when only the person can decide what's next.
- Test on copies with made-up details. Never send, publish, spend or delete to prove something works.

Match the effort to the stakes. A short email needs one careful read. Medical, legal, money or safety work needs sources, and a qualified person before anyone relies on it.

## 5. Report

Short, and most important first:

- **Verdict:** ready, ready except for something named, or not ready
- **Failed:** what happened, and what it means for the person using it
- **Passed:** what was actually run
- **Not checked:** what you couldn't test, and the one test only a real person can do

Never say something passed unless you ran it on the final version.
