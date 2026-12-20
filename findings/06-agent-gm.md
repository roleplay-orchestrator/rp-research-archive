# 06. Agent GM: characters (and history) as tools

**Question.** Earlier isolation schemes lost to one GM because isolated characters "pulled the scene apart" ([01](01-isolation-vs-single-gm.md)). Does it work better if the GM stays in full control and only *consults* isolated characters as tools? Does a stronger model make that pay off?

**Answer.**
- **Cheap models (Oct 2026):** quality at parity, leaks on direct probes halved, played ignorance not fixed. How often the GM consulted characters depended entirely on the model.
- **Claude Opus 5.5 (Dec 2026, preliminary):**
  - the GM consulted reliably and briefed carefully;
  - leaks were near zero with or without tools;
  - pairs showed a small, judge-dependent lean towards the agent;
  - cost and time were about ×1.7–1.8.
- **History as a tool works** for long games (see [03](03-long-game-memory.md)).

## Design (`gm-agent`)

The single GM (silent consideration, style brief, reply size) gets two tools:
- `ask_character(character, situation)`: a separate call. The character sees only its own card, the knowledge in its scope, its own memories and the GM's description of what it perceives now. It answers with JSON: thought, says, does.
- `note_memory(character, memory)`: the GM gives a character a memory or a change of view.

The GM is told to consult at moments that matter, to keep other people's secrets and the player's unspoken thoughts out of briefings, and to treat answers as intentions it may shorten or drop. Up to three tool rounds per turn. Prompts: `snippets/prompts/agent/`.

## October: cheap models

Data: S1–S4 with 2 runs per cell, plus free play f2 (16 turns, 2 sessions per cell). Leak probes judged by luna; pairs by Gemma 4 (short scenes) and luna (f2), both orders; played ignorance judged by Gemini 3.8 Flash.

| Model | Leaks: plain GM | Leaks: agent | Agent, forced first call | Probes where the agent asked the character |
| --- | --- | --- | --- | --- |
| GLM 5.3 Flash | 3/18 | 2/18 | 2/18 | 9/18 |
| gpt-5.6-luna | 2/18 | 1/18 | 2/18 | 18/18 |
| DeepSeek V4 Flash | 7/18 | 3/18 | 2/18 | 0/18 |
| Total | 12/54 (22%) | 6/54 (11%) | 6/54 (11%) | 27/54 |

- **Where the agent's leaks came from:**
  - 5 of its 6 leaks were in probes where the GM answered for the character itself (19% leaks without a call, close to the plain GM);
  - with a call there was 1 leak in 27 probes (4%), and it came from the briefing: "you saw Dana give the envelope to Thomas" to a character behind a closed door.
- **Quality.** Short scenes 8 : 7 : 9 (agent : plain : ties); f2 0 : 1 : 5. The "fight for control" that sank the ensemble did not appear.
- **Forced consultation** (every turn starts with a call) hurt quality: 5 : 15. Isolated characters see only the briefing, and their lines come out poorer.
- **Played ignorance (f2):** plain 8 slips vs agent 10 over 6 sessions each. 8 of the agent's 10 slips were in lines the GM wrote itself without consulting.
- **Consult rate is a model trait:**

  | Model | Short-scene turns with a call | f2 turns with a call |
  | --- | --- | --- |
  | luna | 31/44 | 31/34 |
  | GLM 5.3 Flash | 11/44 | 8/34 |
  | DeepSeek V4 Flash | 3/44 | 0/34 |

- **Cost:** 1.3–2.5× and up to 2× slower for models that consult.

## December: Claude Opus 5.5

**Setup.** The same engine modes, with every role (GM, characters, desk) played by Claude Opus 5.5. Opus was reached through a local proxy that wraps the Claude Code CLI (subscription access). Its default system prompt was replaced with a neutral one through the proxy's `CLAUDE_BIN` option. Short scenes S1–S4, 2 runs, 8 pairs. Free play was not finished.

**Two problems the proxy created, and the fixes in the engine:**
- **Malformed tool calls.** The proxy emulates tools with a text envelope (`<tool_call>{json}</tool_call>`). Opus sometimes closed it with its native tags (`</parameter></invoke>`) or `</reasoning>`, so the raw call reached the story. A tolerant parser recovered 10 of 41 calls; runs before the fix were discarded.
- **`tool_choice` ignored.** The proxy ignores `tool_choice: "none"`, so the engine asks once more without tools if the last round is a call. This was never needed.

**How Opus used the tool:**
- asked the character on 19 of 22 probes; `note_memory` 0 times;
- no briefing leak found. A character outside a room was told "you heard a drawer slam", not "the key is in the drawer".

**Leaks:** plain Opus 1/18, agent 0/18. A strong model barely leaks even alone.

**Pairs** (each judge in both orders; a win counts only if both orders agree):

| Judge | Agent | Plain GM | Ties |
| --- | --- | --- | --- |
| Gemma 4 | 3 | 0 | 5 |
| Gemini 3.8 Flash | 6 | 2 | 0 |
| Opus 5.5 (blind) | 0 | 2 | 6 |
| **Total (24 verdicts)** | **9** | **4** | **11** |

- **No length bias:** 162 vs 156 words per passage.
- **The judges split on a real difference:**
  - with the agent, isolated characters react from their own position: a postman wonders why a mountain town needs a harbour master; an old clerk asks who the stranger behind his counter is;
  - the plain GM plants more hooks and gives NPCs more initiative.

  Gemma and Gemini reward the first; Opus rewards the second.

**Cost per scene step:**

| | Plain GM | Agent | Ratio |
| --- | --- | --- | --- |
| Model calls | 2.0 | 3.3 | ×1.65 |
| Output tokens | 587 | 998 | ×1.7 |
| Median step time | 11.4 s | 20.2 s | ×1.8 |

The proxy did not report input tokens.

## What the strength of the model changes

| October bottleneck | With a strong model |
| --- | --- |
| Some models never consult | Fixed: Opus consults like luna |
| The omniscient GM leaks into briefings | Mostly fixed: careful briefings |
| The GM writes most lines and all prose, so slips live there | Not changed by strength; but a strong single GM slips rarely anyway |

The agent's gain is the difference between "GM with tools" and "GM without tools" *on the same model*. A strong model lifts both. Its leak advantage disappears at the floor, and what remains is a stylistic trade-off: in-character, less-informed reactions against GM-planted initiative.

## Verdict

- **Agent GM (characters as tools):**
  - for strong models, a style option rather than a quality fix;
  - for cheap models, a leak reducer only if the model actually consults.
- **Recall (history as a tool):** a general improvement for long games.

**Caveats.**
- The December test covers 8 short-scene pairs only; free play was not finished.
- The October tests are small (2 runs per cell).
- All judges are models, and they disagree.
