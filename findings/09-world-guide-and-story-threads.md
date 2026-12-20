# 09. Spoiler-free world guide and story threads

Two helper features for long play. Both are small checks, not full evaluations.

## World guide: what a local knows

**Question.** Can a helper model turn a card and its lorebook into a description of the world "as an ordinary local knows it" — useful for playing a local, and free of spoilers (secrets, twists, hidden identities, GM-only notes)?

**Variants:**
- **V1 (quick):** one call over the first 200k characters.
- **V2 (careful):**
  - the card and lorebook are split into 12k-character chunks;
  - from each chunk only common-knowledge facts are taken;
  - each chunk comes with the card's setup as context marked "what is hidden — take no facts from here";
  - the guide is written from the facts by a writer who never sees secret entries.

  This takes 3–41 calls; 41 on a 466k-character lorebook.

**Data:** 13 cards (11 public RisuRealm cards in English and Korean, 2 from a private library), gpt-6-luna, about $0.10 in total. Two independent blind judges (LLM agents) agreed on 10 of 13 choices.

| | V1 quick | V2 careful |
| --- | --- | --- |
| Usefulness 1–5, mean of 26 ratings | 3.62 | 3.88 |
| "Useful" (4–5) | 15/26 | 19/26 |
| Cards with a leak flagged by at least one judge | 4/13, all minor | 4/13, one major |
| Errors (not in the card, or contradicting it) | 26 | 12 |
| Which to give the player (judge 1 / judge 2) | 4 / 2 | 7 / 8 |

- **V2 is more useful and invents half as much**, but it did not reduce leaks.
- **Its one major leak:** a lorebook chunk read alone did not show that the card's description calls three fighting schools secret. Attaching the card's setup to every chunk fixed this case on a re-check (one card, one reading — not a new measurement).
- **Cards that are GM rulebooks rather than worlds:** V2 honestly reports that the card says almost nothing about the world.

**Verdict.** Useful for playing a local. Spoilers are rare and mostly minor but cannot be ruled out. The guide should go only to the player, never to the GM.

## Story threads for play without a plot

**Question.** Can a helper find material for storylines in an ongoing sandbox game and steer the GM towards it without railroading?

**What sources say** (game-master advice, tabletop practice, the preset archive):
- passing the GM a light plan every turn is supported everywhere;
- "tension" as a trigger to create a storyline is not supported: tension decides whether to press an existing thread. Triggers to *create* one are stagnation, the end of a scene, or a player's request, with a pause between creations;
- threads should grow from what already exists: NPC goals, open promises, unanswered questions, the card's scenario.

**Design:**
- a thread is a situation, not a plan of events: who pushes and what they want, 3–5 signs of how it may show, an open question;
- at most three live threads;
- a cheap per-turn call rates the scene's pace (slack / rising / peak / after) and which threads moved;
- the GM gets a soft note ("maybe not on schedule; the player's choice matters more; do not resolve early") with a pacing hint.

**Check.** Threads were written for 4 long private chats by two models.

| | gpt-6-luna | gemini-3.5-flash |
| --- | --- | --- |
| Threads grown from the existing story | 12/12 | 10/12 (4 partly) |
| New villain or twist from nothing | 0 | 2 |
| Signs | soft, about relations and daily life | vivid, specific, sometimes schedule-like |

**Verdict.**
- Both models ground most threads in the story. The difference between them is style, not quality: the stronger model moves the plot but invents more.
- Whether threads improve long play was not tested. It needs human play.
