# 04. AI prose tics ("slop") and the system prompt

**Question.** Can a system prompt remove typical AI prose tics (overused words, "not X but Y", dashes, replies that end with a question) without hurting the story?

**Answer.**
- A short style brief with structural rules removes the checkable tics and cuts slop words by about 20% on models that follow instructions. It does not hurt the story.
- A banned-word list is stronger on the metric but costs coherence.
- The choice of model matters as much as the prompt.

## Setup (`tics1`)

- **Models:** gpt-5.6-luna, DeepSeek V4 Flash and GLM 5.3 Flash.
- **Sessions:** 4 free-play sessions per condition and model, about 60 GM replies per cell.
- **Conditions:**
  - control;
  - **rules:** a plain style brief (`snippets/prompts/style/plain.md`);
  - rules plus a short banned-word list;
  - rules plus sample passages.
- **Slop metric:** the EQ-Bench slop-word list, per 1,000 words (human baseline 6.9).
- **Pairs:** luna in both orders, against the control.

| Model · condition | Slop words / 1000 | "Not X, but Y" / 1000 chars (humans 0.044) | Dashes / 1000 words | Ends with a question | Pairs vs control |
| --- | --- | --- | --- | --- | --- |
| luna · control | 13.4 | 0.113 | 2.6 | 23% | — |
| luna · rules | 10.5 | 0.039 | 0.5 | 6% | **3 : 1** |
| luna · rules + list | **3.7** | 0 | 0.3 | 14% | 0 : 2 (2 ties) |
| luna · rules + samples | 8.2 | 0 | 0.4 | 12% | 0 : 1 (3 ties) |
| DeepSeek · control | 17.1 | 0.204 | 9.1 | 24% | — |
| DeepSeek · rules | 18.7 | 0.243 | 1.4 | 10% | 0 : 1 (3 ties) |
| DeepSeek · rules + list | 12.1 | 0.118 | 3.3 | 13% | 0 : 3 (1 tie) |
| DeepSeek · rules + samples | 15.2 | 0.192 | 0.6 | 8% | 0 : 2 (2 ties) |
| GLM 5.3 Flash · control | **8.9** | 0.069 | 14.6 | 15% | — |
| GLM · rules | 7.1 | 0.049 | 4.2 | 9% | 1 : 0 (3 ties) |
| GLM · rules + list | 4.4 | 0.043 | 2.5 | 23% | 1 : 1 (2 ties) |
| GLM · rules + samples | 5.9 | 0.053 | 3.5 | 12% | 1 : 1 (2 ties) |

## Findings

- **The style brief:**
  - cut slop words by 22% on luna and 20% on GLM, with no effect on DeepSeek (+9%);
  - story quality did not drop, and on luna it rose (3 : 1).
- **The banned list:**
  - gave the strongest drop: −72% luna, −50% GLM, −29% DeepSeek;
  - neighbouring clichés did not replace the banned words: other gestures (looked, smiled, sighed…) stayed at 10–16 per 1,000;
  - but on luna and DeepSeek the judge saw losses in consistency and character knowledge (0 : 2, 0 : 3);
  - part of the drop is the metric rewarding itself, since the list comes from the same source the metric counts.
- **Samples** are safe (no copied 5-grams or names) but only moderately effective (−11…−39%).
- **Structural rules are reliable on every model:** 2–6× fewer dashes and 2–4× fewer question endings.
- **Models differ:**
  - GLM 5.3 Flash had the fewest slop words with no rules at all (8.9 vs 6.9 for human text) and follows style rules well;
  - DeepSeek V4 Flash barely responds to style rules;
  - a prompt can push an obedient model below a "clean" one: luna with the list reached 3.7, against 9–13 for others.

## Verdict

- Use a short style brief with structural rules as the default.
- A banned list only with a coherence check. It helps on the metric, but judges see losses in story coherence.

The web research behind the hypotheses (Antislop and EQ-Bench sources) is in `data/prose-tics-web-research-2026-10-10.json`.

**Caveats.**
- Free play used a simulated player, and pair judges were LLMs.
- Reply length was held fixed (150–200 words), so the effect of length on slop was not measured.
