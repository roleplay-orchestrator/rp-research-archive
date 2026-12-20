# 10. Evaluating roleplay: judges, bias and test design

Lessons about measurement that held across all the studies. These are probably the most reusable part of the archive.

## Bench design that worked

- **Hypotheses before runs.** Each study wrote its hypotheses and expected numbers down before running, and added results without editing the hypotheses afterwards. Several findings turned out to be the opposite of what was expected ([02](02-gm-prompt-levers.md): the plan's gain did not come from the written plan).
- **Record and replay.** Every model answer is stored keyed by the exact request. Runs replay with no API calls. Branching experiments share a byte-identical past, which keeps comparisons fair and cheap ([03](03-long-game-memory.md)).
- **Probes with ground truth.** Short scripted scenes, then a question to a character whose correct answer (what it knows) is written in the scenario. Leaks become countable.
- **Free play with a simulated player** for anything that needs more than a few turns.
- **Dev and holdout halves of real cards.** Build mechanisms on the dev half; report final numbers on the holdout half and per card. Overfitting to a test world was visible: a rule that treated single quotes as thoughts broke on the first card written with British quotation marks.
- **Rerun controls.** Model helpers are stochastic: a plain rerun "fixes" about a third of the errors selected from an earlier run (regression to the mean). Compare a new version against a rerun of the old one, not against the recorded old run ([05](05-secrets-and-played-ignorance.md)).

## LLM judges

- **Position bias is large.**
  - In an A/A test (two runs of the same mode and model), Gemma 4 picked the transcript shown first in 10 of 12 pairs.
  - Fix: judge every pair in both orders and count a win only when both orders agree; otherwise it is a tie. With this, the A/A test gave 10 ties and 2 wins.
  - All earlier one-order pair results were inflated in favour of whichever mode happened to be shown first.
- **Cheap judges against Claude (Opus/Sonnet 5.5) as reference** (36 pairs, 48 leak probes):

  | Judge | Pairs: agreement / κ | Leaks: agreement / κ | Rubric: r |
  | --- | --- | --- | --- |
  | gpt-5.6-luna | 75% / 0.74 | 92% / 0.31 | 0.75 |
  | gemma-4-31b | 78% / 0.77 | 94% / 0.38 | 0.48 |

  - Cheap judges compare modes in pairs well, and luna and Gemma agree with each other on 89% of pairs (κ 0.89). Gemma judged a whole 6-model run for about $0.09.
  - They over-count leaks: Claude found 1 leak in 48 probes where they found more. Treat their absolute leak rates as an upper bound.
  - Absolute rubric scales do not transfer between judges (Claude 5.2 vs 7.5–8.5 on the same texts). Compare only within one judge.
- **Gemma's reasons are unreliable.** Its rationales often cite quotes that do not exist in the transcript. Use only its winner.
- **Judges reward "NPC initiative".** Model judges consistently score NPC initiative highly. In small blind checks, a human reader often saw the same behaviour as talkativeness and secrets given away too easily (anecdotal, single evaluator). The judge disagreement in [06](06-agent-gm.md) runs along the same axis. Do not treat "initiative" as an unambiguous good.
- **Judges differ in what they detect.** On played-ignorance slips that a human had marked, luna found none, Haiku 5.5 found one and Gemini 3.8 Flash found both, flagging nothing in sessions the human had called clean. Gemini 3.8 Flash became the played-ignorance judge.
- **Judges are noisy between runs.** Re-judging the same sessions changed one count from 4 to 7 ([05](05-secrets-and-played-ignorance.md)). Report patterns across runs, not single counts.
- **Judge bugs are real bugs:**
  - an input parser that treated single quotes as thoughts produced 23 false "mind reading" hits in three sessions;
  - deciding the quote rule per session instead of per turn let one double-quoted line flip a whole British-style session.

  Read the flagged cases before trusting a new judge.
- **Long sessions need strong judges.** On 14–16-turn sessions Gemma 4 in both orders barely separates variants (8 ties of 8). Long-session verdicts came from blind Claude judges.
- **Cost:** Gemini 3.8 Flash reasoning about 1,000 tokens per verdict dominated one experiment's cost ($1.53 of $1.85). Setting reasoning to `low` cut judging cost about 6×.

## Simulated players

- The first simulator invented clues on its own. Later versions were rewritten to write like a literary human player and not to steer the plot.
- Simulators are more cooperative than humans, and their style (thoughts written explicitly) inflates the value of mechanisms like thought cutting compared with chat-style human players.
- Readers of transcripts found the simulator the most "machine-like" part of the sessions. Free-play numbers are best treated as relative between modes.

## Human data

- Public roleplay corpora (Bluemoon, PIPPA) served as real human turns for one-turn replay tests. PIPPA turns (Character.AI style) contain almost no unspoken content.
- A few blind human checks were run, each of 3–4 pairs from one evaluator. They are not reported as results here.
