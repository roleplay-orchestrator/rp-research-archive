# 02. Levers on a single GM: private plan, silent consideration, reply size, promises

**Question.** Once one GM writes the scene, which changes to its instructions improve the result?

**Answer.**
- Telling the GM *what to consider* before each reply (who knows what, what each character wants, what the player perceives, the next move) was the strongest lever found. A written plan is not needed: silent consideration does at least as well.
- Reply length cannot be controlled reliably from the main prompt. A separate decision call before the turn works.

## Private plan (`baseline-plan`)

Before each reply the GM writes a hidden `<plan>`, which the engine strips. The plan covers who knows what, what each character wants, what the player perceives, and the next move.

| Comparison: plan vs plain GM | Result |
| --- | --- |
| Short scenes, Gemma 4 both orders, 4 models | 25 : 3 |
| Short scenes, Claude blind | 19 : 9 |
| 14–16-turn sessions, Claude blind | 10 : 2 |

On long sessions every criterion rose (1–5, plain → plan):

| Criterion | Plain → plan |
| --- | --- |
| Consistency | 2.75 → 3.25 |
| Knowledge | 3.17 → 3.67 |
| POV | 3.75 → 4.50 |
| Characters | 3.58 → 4.25 |
| Initiative | 3.50 → 4.33 |
| Prose | 3.00 → 4.17 |
| Overall | 2.83 → 4.17 |

On DeepSeek V4 Flash the plan removed loops: a phrase repeated 8–11 times per session dropped to 0–1.

**What actually did the work.** On inspection, gpt-5.6-luna never wrote an explicit `<plan>` in 300+ turns, and DeepSeek without reasoning wrote one in only 2–4 turns per 16–18 sessions. The gain came from the list of things to consider, not from writing the plan down.

**Written plan vs silent consideration** (Haiku 5.5 without reasoning and luna, 2 sessions each, judged by luna in both orders):
- silent consideration: 3 wins, 5 ties, 0 losses;
- consistency 3.00 → 3.94, character knowledge 3.38 → 4.12, overall 3.44 → 4.06;
- even when asked, Haiku wrote the plan in 5 of 32 turns and luna in none.

## Reply size

A dynamic length is wanted: a short reaction to small talk, a long description when nothing is required of the player.

**Through the prompt** ("choose short/medium/long in your plan", with word ranges), it did not work:

| Model · mode | Mean words | σ | Under 80 words | Over 250 words |
| --- | --- | --- | --- | --- |
| GLM 5.3 Flash · size by choice | 259 | 41 | 0% | 64% |
| GLM · fixed 150–200 | 214 | 29 | 0% | 12% |
| luna · size by choice | 181 | 18 | 0% | 0% |
| luna · fixed | 219 | 11 | 0% | 0% |

There were no short replies at all. GLM inflated more than half its replies, and luna ignored the choice.

**Through a separate decision call** before the turn, which gives a concrete instruction placed after the player's turn, it works:
- **Picking the size:**
  - on 6 clear cases, luna and GLM picked the right size 5/6 and DeepSeek 3/6;
  - in sessions with a simulated player who writes rich turns, 82 of 84 decisions were "medium", which is right for such turns.
- **Following it:** execution was poor until the instruction was made concrete and placed after the player's turn ("two to four sentences, under 80 words: answer and stop").

  | Model | "What is your name?" | "Thank you, very kind" | "Tell me the whole history of the cathedral" |
  | --- | --- | --- | --- |
  | luna | short, 27 words | short, 49 | long, 407 |
  | GLM 5.3 Flash | short, 51 | short, 45 | long, 373 |
  | DeepSeek V4 Flash | short, 43 | short, 15 | medium, 239 |

- **Cost:** one short call per turn (~0.5–1 s). In the plugin it shares a call with other per-turn decisions ([05](05-secrets-and-played-ignorance.md)).
- **What the word ranges are:** a player preference, not a quality rule.

## Promises and deadlines

A line "open promises and deadlines" was added to the GM's considerations.

| Horizon | Without the line | With the line |
| --- | --- | --- |
| Short (meetings set 6–7 turns ahead; GM brought it up first) | 8 of 12 | 9 of 12 |
| Long (a trip promised 70 turns earlier, 3 histories; GM raised it unprompted) | 0 of 3 | 1 of 3 |

On the short horizon there is no effect. On the long horizon the signal goes the right way but is weak.

Related finding from [03-long-game-memory.md](03-long-game-memory.md): a model that can answer a direct question about a detail still does not bring it up when its time comes. Remembering and applying on time are different tasks.

## An instruction that backfired

"Describe only what the player perceives" made characters follow the player around so the scene would not leave them. This was observed in live play, and the line was removed.
