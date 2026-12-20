# Snippets

Prompts and scenarios referenced by the findings. They are copied as they were used, with a front-matter header (`id`, `version`, `description`, `inputs`) and a Handlebars body. They come from a working engine, so some refer to engine paths (`src/...`), and the scenarios use the engine's YAML format. Read them as reference, not as a library.

| Path | Used in |
| --- | --- |
| `prompts/judge/` | All LLM judges: leaks, POV, facts, transfer, quality, pairwise (short and session), continuity, played ignorance, first contact, authorship — [10](../findings/10-evaluation-methodology.md), [05](../findings/05-secrets-and-played-ignorance.md) |
| `prompts/baseline/`, `prompts/compat/gm.md` | Single-GM prompts: plain, with private plan, silent consideration — [01](../findings/01-isolation-vs-single-gm.md), [02](../findings/02-gm-prompt-levers.md) |
| `prompts/ensemble/` | The "writer + isolated minds" design that lost to one GM — [01](../findings/01-isolation-vs-single-gm.md) |
| `prompts/guard/`, `prompts/scribe/` | Knowledge guard and state scribe (both failed) — [01](../findings/01-isolation-vs-single-gm.md) |
| `prompts/gm/desk.md`, `listeners.md`, `size.md` | The per-turn desk: unspoken spans, listeners now, reply size — [02](../findings/02-gm-prompt-levers.md), [05](../findings/05-secrets-and-played-ignorance.md) |
| `prompts/canon/decide.md` | First-contact canon decision — [05](../findings/05-secrets-and-played-ignorance.md) |
| `prompts/agent/` | Agent GM tools and the isolated character — [06](../findings/06-agent-gm.md) |
| `prompts/memory/` | Recall and chronicler — [03](../findings/03-long-game-memory.md) |
| `prompts/style/` | Style brief (`plain.md`), the failed reserve rule, size ranges — [04](../findings/04-prose-tics.md), [05](../findings/05-secrets-and-played-ignorance.md) |
| `prompts/format/` | Format keeper: extract and repair — [07](../findings/07-format-keeper.md) |
| `prompts/world/`, `prompts/story/` | World guide and story threads — [09](../findings/09-world-guide-and-story-threads.md) |
| `prompts/player/sim.md` | Simulated player — [10](../findings/10-evaluation-methodology.md) |
| `scenarios/s1`–`s4` | Short scenes with probes and ground truth (S1–S4) |
| `scenarios/f1-wakefield.yaml`, `f2-crestia.yaml` | Free-play worlds (16 turns) |
| `scenarios/f4-crestia-long100.yaml` | 100-turn long game with planted details — [03](../findings/03-long-game-memory.md) |
