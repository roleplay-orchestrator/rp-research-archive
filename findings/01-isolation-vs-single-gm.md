# 01. Knowledge isolation vs one game master

**Question.** In AI roleplay, does generating each NPC in its own isolated context (it sees only what it perceived), with a narrator who writes only what the player perceives, produce better roleplay than one model that knows everything and writes the whole scene?

**Answer.** No. Isolation removes knowledge leaks, but it loses clearly on scene quality to a single game-master (GM) model. The project moved to "one strong GM at the core, isolation as checks around it".

## Prototype (9 Oct 2026)

Pipeline: an arbiter turns the player's input into events, rules apply them to a world state, a perception step decides who saw what, each NPC answers in an isolated call, and a narrator writes the player's view. The baseline is one model with a GM card that holds all secrets. There were 4 short scripted detective scenes with knowledge probes (a question to a character whose true answer is known). Blind judge: Claude Opus.

| Metric | Baseline (one GM) | Isolation |
| --- | --- | --- |
| Knowledge leaks in probes | 13% (7/52) | 0% (0/50) |
| POV leaks (player shown what they did not perceive) | 28% (5/18) | 0% (0/18) |
| Character remembers what it saw or was told | 33% (4/12) | 78% (7/9) |
| Contradictions per run | 1.35 | 1.04 |
| Model calls per step | 1.0 | 2.0–2.35 |
| Input tokens per step, relative | ×1 | ×1.12–1.56 |
| Median step time (free-tier models) | 36 s | 99 s |

Blind preference for isolation, by model:

| Model | Preference for isolation |
| --- | --- |
| DeepSeek V4 Flash | 67% (8/12) |
| Mistral Large 3 | 50% (4/8) |
| Qwen 3.5 | baseline better (1 pair) |
| Claude Sonnet | baseline better (2/2, by a wide margin; baseline 5.0 on every criterion, isolation 2.5–3.5) |

Isolation won only on "world truth" criteria. It did not win on character liveliness or prose. Context growth was a side finding: the baseline's input grows about linearly (~215 tokens per turn), while the isolated pipeline stayed near 3k tokens per call over 20 turns.

## Stage 1 bench (10 Oct 2026)

Six 2026 models, scenes S1–S4, 8 runs per model. Leak probes were judged by gpt-5.6-luna; pairs were judged by Gemma 4 in both orders.

| Mode (all 6 models) | Leaks in probes | Overall score (luna, 1–10) | Pairs vs baseline (baseline : mode : tie) |
| --- | --- | --- | --- |
| baseline (one GM) | 26/108 (24%) | 7.9 | — |
| prototype isolation | 4/108 (4%) | 6.8 | 44 : 1 : 3 |
| ensemble ("writer + isolated minds") | 2/108 (2%) | 7.3 | 27 : 8 : 13 |

- Two later ensemble generations narrowed the gap but did not close it: 15 : 4 and 14 : 7 for the single GM.
- On 14–16-turn free play judged blind by Claude, the baseline beat the ensemble with NPC initiative 8 : 0.

Why isolation loses, from judge rationales and reading transcripts:
- the omniscient GM fills the scene with hooks, and NPCs react to each other inside one plan of the scene;
- isolated decisions made in separate calls lose the scene's coherence;
- NPCs that guard secrets make drier scenes;
- the early ensemble also re-narrated the player's turn and repeated the same gestures.

Leaks under a single GM depend heavily on the model (8 runs per model, luna as judge):

| Model | Overall (1–10) | Leaks in probes | Writes for the player, per run |
| --- | --- | --- | --- |
| claude-haiku-5.5 | 8.6 | 0/18 | 0.12 |
| gpt-5.6-luna | 8.4 | 2/18 | 0.25 |
| deepseek-v4-flash (no reasoning) | 8.1 | 6/18 | 0.38 |
| gemma-4-31b | 7.9 | 4/18 | 0.25 |
| kimi-k2.6 | 7.6 | 8/18 | 0.38 |
| qwen3.7-flash | 6.8 | 6/18 | 0.88 |

Good prose does not mean good secret keeping (Kimi, DeepSeek).

## Checks around one GM that did not help

- **Knowledge guard** (a check after each reply plus one rewrite on a leak): it did not reduce leaks. The same model checks itself poorly. On free play it lost slightly to the plain GM (5 : 3 for the plain GM).
- **State scribe** (a cheap call writes down who moved where and who took what; the GM sees that state every turn). Against the GM with a private plan, judged blind by Claude over 14–16 turns:
  - the rules check every change and the GM sees all state: lost 2 : 6. The rules rejected 42% of changes and the state drifted from the text; POV got worse;
  - a ledger of what the GM wrote: lost 2 : 6. Initiative and prose got worse, and consistency was unchanged;
  - the GM sees only what the player perceives plus one line on where the others are: lost 3 : 5. Characters gave away secrets more often.

  The whole history still fit in context (~9k tokens), so the consistency errors came from inattention, not from missing information.

## Verdict

- Use one strong GM call per turn, with the full history.
- Keep knowledge isolation as data and checks: who perceived what, probes, leak checks. Do not use it as the way text is generated.
- Isolated "minds" stay useful as tools, for example for character thoughts or a "through a character's eyes" mode.

For the follow-up idea, where the GM consults isolated characters as tools, see [06-agent-gm.md](06-agent-gm.md).

**Caveats.**
- The scenes are short and synthetic, and most pair judgments are by LLM judges.
- In the prototype the isolation arm ran on free-tier models through a proxy, so times are only indicative.
