# Roleplay Orchestrator — research archive

Findings from about ten weeks of experiments (October–December 2026) on making long AI roleplay better: knowledge isolation, single-GM levers, memory, prose tics, "played ignorance", community presets, an agent GM, and how to measure all of it.

> **Read this first.** An AI agent (Claude, Anthropic) planned, ran, judged and wrote up these experiments. A human directed the project: chose the questions, approved directions, and played some of the results. Most numbers come from LLM judges on synthetic or public material, with small samples. They were not peer-reviewed, and nobody outside the project replicated them. Take everything here with a grain of salt: use the numbers as leads to test yourself, not as established facts.

## Key findings

1. **One strong game master beats isolated characters.**
   - Generating each NPC in its own context removed knowledge leaks (13% → 0% of probes), but lost on scene quality to a single GM: 44 : 1 for the prototype, 27 : 8 for a later "writer + minds" design.
   - Isolation is more useful as checks and data than as the way text is generated. → [01](findings/01-isolation-vs-single-gm.md)
2. **Tell the GM what to consider; don't make it write a plan.**
   - A private plan before each reply was the strongest lever (25 : 3, 19 : 9, 10 : 2 in three settings).
   - The gain came from the list of things to consider: silent consideration did as well (3 wins, 5 ties, 0 losses).
   - Reply length needs a separate decision call; prompt rules alone produced no short replies at all. → [02](findings/02-gm-prompt-levers.md)
3. **Keep the full history as long as it fits; then search, don't summarize.**
   - Over 100 turns (~40k tokens): full history recalled 20/21 planted details, a rolling summary 4/21.
   - An ~8k window plus BM25 search over hidden turns recalled 20/21 with a third of the request. → [03](findings/03-long-game-memory.md)
4. **A short style brief helps obedient models.**
   - Slop words −20%, dashes 2–6× fewer, question endings 2–4× fewer, no quality loss.
   - Banned-word lists score better on the metric but hurt coherence. → [04](findings/04-prose-tics.md)
5. **For characters who know too much, use program mechanisms, not prompt rules.**
   - A prompt rule left leaks unchanged (17/72 → 17/72).
   - Cutting what nobody could perceive from the player's turn removed mind reading without hurting quality. Marking the same text "nobody heard this" made it about 3× worse.
   - A one-time "first-contact" decision per unfamiliar thing cut "the medieval NPC knows trains" from 20–35% to 0–15%. → [05](findings/05-secrets-and-played-ignorance.md)
6. **An agent GM that consults isolated characters as tools:**
   - on cheap models: at parity on quality, fewer leaks only when the model actually consults;
   - on Claude Opus 5.5: reliable and careful tool use, a small judge-dependent lean in the agent's favour, about 1.7–1.8× the cost and time. → [06](findings/06-agent-gm.md)
7. **Judge in both orders.** An LLM judge picked the first-shown transcript in 10 of 12 identical pairs. Cheap judges over-count leaks and reward NPC "initiative". → [10](findings/10-evaluation-methodology.md)

The full list of what did not work is in [13-what-failed.md](findings/13-what-failed.md).

## Contents

| Path | What |
| --- | --- |
| [`findings/`](findings/) | 13 short reports: question, setup, numbers, verdict, caveats |
| [`snippets/prompts/`](snippets/prompts/) | The prompts the findings refer to: GM, desk, canon, agent, memory, style, story, world guide, format keeper, all LLM judges |
| [`snippets/scenarios/`](snippets/scenarios/) | Bench scenarios with knowledge probes and ground truth (S1–S4 short scenes, free-play worlds) |
| [`data/`](data/) | Small factual datasets: the OpenRouter model list and prices on 2026-12-20, the public RisuRealm cards used as test set (ids only), web research notes on prose tics |

| # | Finding |
| --- | --- |
| 01 | [Knowledge isolation vs one game master](findings/01-isolation-vs-single-gm.md) |
| 02 | [Private plan, silent consideration, reply size, promises](findings/02-gm-prompt-levers.md) |
| 03 | [Memory in long games](findings/03-long-game-memory.md) |
| 04 | [AI prose tics and the system prompt](findings/04-prose-tics.md) |
| 05 | [Secrets and played ignorance: M1 thought cutting, M2 first-contact canon](findings/05-secrets-and-played-ignorance.md) |
| 06 | [Agent GM: characters and history as tools](findings/06-agent-gm.md) |
| 07 | [Format keeper: images, HUDs, status blocks](findings/07-format-keeper.md) |
| 08 | [Community presets vs program mechanisms](findings/08-presets-and-community.md) |
| 09 | [Spoiler-free world guide and story threads](findings/09-world-guide-and-story-threads.md) |
| 10 | [Evaluation methodology](findings/10-evaluation-methodology.md) |
| 11 | [Models by role, October and December 2026](findings/11-models-by-role.md) |
| 12 | [Platform notes: RisuAI plugins, proxies, providers](findings/12-platform-notes.md) |
| 13 | [What failed](findings/13-what-failed.md) |

## How to read the numbers

- **Pairs** are written `A : B : ties`. Unless stated otherwise, every pair was judged in both orders and counted as a win only when both orders agreed.
- **Probes** are questions asked to a character after a scene. A "leak" means the answer uses knowledge the scenario says the character does not have.
- **"dev" and "holdout" cards.** Mechanisms were built on public RisuRealm cards of the "dev" half; final numbers come from the "holdout" halves.
- **Models.** Unless named, they are 2026 models reached through OpenRouter: gpt-5.6-luna, GLM 5.3 Flash, DeepSeek V4 Flash, Claude Haiku 5.5, Gemma 4, Kimi K2.6, Qwen 3.7 Flash, and Claude Opus 5.5 in December.
- **What is not here.** Raw run data, chat transcripts, and texts of third-party cards (copyrighted) are not included, so the numbers cannot be re-derived from this archive alone. The engine and test bench are published separately: [roleplay-orchestrator](https://github.com/roleplay-orchestrator/roleplay-orchestrator).

## License

- Text in this repository: CC BY 4.0 (see [LICENSE](LICENSE)).
- Prompts and scenarios in `snippets/` come from a GPL-3.0 project and stay GPL-3.0-only (see [snippets/LICENSE](snippets/LICENSE)).
