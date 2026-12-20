# 11. Models by role (October and December 2026)

Observations from the bench, not rankings. Prices are OpenRouter's, USD per 1M tokens (input / output), on the date given.

## Single GM (October 2026, S1–S4, 8 runs per model, judge gpt-5.6-luna)

| Model | Overall (1–10) | Leaks in probes | Notes |
| --- | --- | --- | --- |
| claude-haiku-5.5 | 8.6 | 0/18 | best GM in this set; reasons by default (pricier output); once refused to continue a dark scene |
| gpt-5.6-luna | 8.4 | 2/18 | reliable helper and judge; reported in-family self-preference by OpenAI judges elsewhere |
| deepseek-v4-flash (no reasoning) | 8.1 | 6/18 | good prose, gives secrets away; ignores style rules; loops without a plan; sometimes returns empty replies on particular turns, repeatably |
| gemma-4-31b | 7.9 | 4/18 | weak prose; the cheapest usable pairwise judge |
| kimi-k2.6 | 7.6 | 8/18 | most leaks; with reasoning off, once printed its reasoning as the reply; opens a `<plan>` in reasoning and closes it in the answer |
| qwen3.7-flash | 6.8 | 6/18 | weakest consistency; writes for the player most often |

Other notes:
- **GLM 5.3 Flash:**
  - fewest slop words without any rules (8.9 per 1,000 vs 6.9 for human text) and follows style rules well ([04](04-prose-tics.md));
  - reasoning cannot be disabled (HTTP 400): median 9 s per turn, 10% of turns over 45 s;
  - inflates replies when allowed to choose a length.
- **Helpers (desk, canon, size):** luna answered quickly (typically 1–5 s) and was the model the desk was measured on. In live use, GLM 5.3 Flash on the cheapest provider answered in 1–5 s.

## Landscape in December 2026

From OpenRouter's model list (20 Dec; `data/openrouter-models-2026-12-20.json`) and secondary trackers:
- **A new frontier generation:**

  | Model | Price |
  | --- | --- |
  | Claude Fable 5.2 | 8 / 40 |
  | GPT-6.2 Astra | 8 / 40 |
  | GPT-6.3 Astra | 8 / 40 |
  | Gemini 4 Carbon | 4 / 20 |
  | Gemini 4 Neon | 3 / 15 |
  | Gemini Helium | 1.5 / 7.5 |
  | GLM-5.4 | 1.4 / 4.4 |
  | Kimi K3.1 Pro | 0.207 / 8.1 |
  | Qwen4-Max | 1.425 / 4.275 |
  | MiniMax M4 | 0.8 / 3.1 |

  All have ~1M context and tool calling.
- **The cheap tier got cheaper:**

  | Model | Price | Before |
  | --- | --- | --- |
  | GLM 5.3 Flash | 0.042 / 0.184 | 0.15 / 0.50 |
  | gpt-6-luna | 0.10 / 0.50 | — |
  | DeepSeek V4.1 Flash | 0.05 / 0.48 | — |
  | DeepSeek V4.1 Flash 1214 | 0.034 / 0.60 | — |

- **Roleplay traffic on OpenRouter** is dominated by DeepSeek V4.1 Flash builds, about 10× the next model. Opus 5.5 is the only premium model in the roleplay top ten.
- **Writing leaderboards disagree sharply.** Lech Mazur's story benchmark puts GPT-6.3 and 6.2 Astra far ahead (4.26, 4.23), with Fable 5.2 at 3.49 and Opus 5.5 at 3.27. The human creative-writing arena puts Fable 5.2, Gemini 4 and Opus 5.5 at the top. No maintained multi-turn roleplay benchmark exists (RP-Bench was last updated in September 2026).
- **Instability:** reportedly DeepSeek has silently swapped the model behind its API names several times. Pin dated model ids and check which provider served a request.

## What carries over

- Secret keeping and prose quality are different axes. Pick the GM on blind pairs over your own turns, not on leaderboards.
- Open-weight models leak inaccessible knowledge far more than most proprietary ones ([05](05-secrets-and-played-ignorance.md)). Program-level knowledge mechanisms matter most on the cheap open models players actually use.
- How often a model calls tools is a model trait (from never to always), not a function of the prompt alone ([06](06-agent-gm.md)).
