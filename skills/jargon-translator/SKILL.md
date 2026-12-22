---
name: "jargon-translator"
description: "Use when the user describes something in plain or visual words and needs the proper technical term, an agent-ready prompt, or professional report wording (coding, games, medical)."
---

# Jargon translator

Turn everyday or visual descriptions into precise professional terms, then use those terms in a prompt or report. The user should never need to know the term first. The glossaries below are seeds, not limits: use field knowledge for anything not listed.

## Steps

1. Identify the field and the output wanted: a term, an agent prompt, or report text.
2. Work out what the user is describing: what they see, when it happens, and what they expected instead.
3. Choose the most specific term the description supports. Do not add details they did not give.
4. If two terms fit and the choice changes the work, ask one plain-language question that separates them ("Does the character slide after you let go, or does it react late?"). Otherwise choose, and state the assumption.
5. Show the mapping briefly: their words -> term -> short meaning. Then give the output.
6. If the user corrects a mapping, use the correction from then on in the conversation and offer to add it to this skill.

## Agent prompts

Include only what is known, and mark unknowns as things for the agent to find out:

- Goal: the outcome, in proper terms
- Context: engine, language, framework, relevant files
- Current behavior and expected behavior
- Reproduction steps, for a bug
- Constraints: what must not change
- Done when: checks that can be verified
- Original wording: the user's own description, so a wrong translation can be caught

Split unrelated problems into separate tasks. Say which can run in parallel and which depend on another. A suspected cause is a hypothesis for the agent to test, never a stated fact.

## Seed glossary: games

| Plain words | Term |
|---|---|
| Keeps sliding after I let go | Low friction or deceleration; momentum |
| Reacts late when I press | Input latency |
| Jump still works just after the ledge | Coyote time |
| Pressed early and it still counted | Input buffering |
| Freezes for a split second on a hit | Hit stop |
| Can't be hurt while rolling | Invincibility frames (i-frames) |
| Enemy winds up before attacking | Telegraph; anticipation frames |
| Walks through walls | Collision failure; tunneling if caused by high speed |
| Hit me but didn't touch me | Hitbox/hurtbox mismatch |
| Enemies chase when I get close | Aggro radius; detection range |
| Enemy gets stuck on corners | Pathfinding or navmesh issue |
| Things appear out of nowhere | Pop-in; draw distance or level of detail (LOD) |
| Surfaces flicker against each other | Z-fighting |
| Picture splits sideways | Screen tearing |
| Feet slide while walking | Foot sliding; animation and movement speed mismatch |
| Character snaps back online | Rubber-banding |
| Health and ammo on screen | HUD |
| Different map every time | Procedural generation |
| Makes hits feel good | Game feel; juice |

## Seed glossary: software

| Plain words | Term |
|---|---|
| The part people see | Front end; UI |
| The part behind the scenes | Back end; server side |
| Two apps talking to each other | API integration |
| App gets told when something happens | Webhook; event |
| Proving who you are | Authentication |
| What you're allowed to do | Authorization; permissions |
| Page jumps around while loading | Layout shift |
| Works on phone and computer | Responsive design |
| Grey boxes while loading | Skeleton screen |
| Loads more as I scroll | Infinite scroll; pagination |
| Saves a copy so it's faster | Caching |
| Too many requests, got blocked | Rate limiting |
| Used to work, now broken | Regression |
| Only breaks sometimes | Intermittent bug; possible race condition |
| Clean up code, same behavior | Refactoring |
| Changing the database's shape | Schema migration |

## Medical reports

Translate reported symptoms into clinical wording for a qualified clinician to review. Accuracy comes before sounding clinical.

- Translate the symptom, never infer a diagnosis. "Ear hurts" is otalgia, not otitis media.
- Keep similar symptoms apart. Ear pain is otalgia; ringing is tinnitus.
- Never invent laterality, onset, duration, severity, frequency, or history. Mark each missing detail the report needs as [not specified].
- Attribute what the patient said: "Patient reports...". Keep it separate from exam findings and test results.
- Preserve negatives and uncertainty exactly.
- If the wording is ambiguous ("dizzy" may be vertigo, lightheadedness, or imbalance), keep the patient's words and flag it for clarification.
- Avoid abbreviations that could be misread.
- Do not include patient identifiers in agent prompts or examples.

| Plain words | Term |
|---|---|
| Ear hurts | Otalgia |
| Ringing in the ear | Tinnitus |
| Ear feels full or plugged | Aural fullness |
| Fluid coming out of the ear | Otorrhea |
| Everyday sounds are too loud | Reduced sound tolerance; possible hyperacusis |
| Room is spinning | Vertigo |
| Short of breath | Dyspnea |
| Heart racing or fluttering | Palpitations |
| Trouble swallowing | Dysphagia |
| Pins and needles | Paresthesia |
| Joint pain | Arthralgia |
| Muscle pain | Myalgia |
| Itching | Pruritus |
| Throwing up | Emesis |
| Light hurts my eyes | Photophobia |
| Seeing double | Diplopia |

Example:

Input: "Their ear hurts."
Output: "Patient reports otalgia. Laterality: [not specified]. Onset and duration: [not specified]."

Input: "Left ear's been ringing for a month."
Output: "Patient reports left-sided tinnitus of one month's duration."

## Adding a field

Collect a few real phrases the user hears or says (with identifiers removed), the preferred term for each, commonly confused pairs, details a report must include, and any house style. Add a glossary table plus rules for what must never be assumed.