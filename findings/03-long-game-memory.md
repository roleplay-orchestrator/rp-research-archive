# 03. Memory in long games (40–100 turns)

**Question.** When the chat gets long, should the GM see the whole history, a recent window plus a summary, or something else?

**Answer.**
- Up to ~40k tokens, the full history is best. Rewritten summaries lose details, and rolling summaries lose the most.
- When the history must shrink, use a recent window plus *verbatim search* over the hidden part. Searching ~8k tokens of recent history plus retrieved turns recalls details as well as the full history.

## Setup

- **Branching.** A long game is played once (the shared past). From a branch turn, each memory variant continues for several turns and then answers probes about details planted early. Requests before the branch are byte-identical and replayed from recorded answers.
- **Variants:**
  - *full* — the whole history;
  - *recap* — the whole history plus a chronicler's record next to the current turn;
  - *sum* — the last ~8k tokens plus a record of everything older, made in one call;
  - *sumr* — the last ~8k tokens plus a rolling record, folded in ~3k-token chunks the way SillyTavern summaries work;
  - *win* — only the last ~8k tokens.

## 40 turns, ~20k tokens (`long1`)

Data: 4 shared pasts on DeepSeek V4 Flash and 2 on luna, branching at turn 33. Replies were 157–217 words.

| Variant | GM request (turns 33–40) | Probes recalled |
| --- | --- | --- |
| full | 19–21k | **23/24** |
| recap | 21–24k | 21/24 |
| sum | 13–14k | 17/24 |
| win | 11–12k | 7/24 |

Pairs against the full history over the eight continuation turns showed little difference (the window variant: 0 wins, 2 losses, 4 ties). Lost memory is invisible until the story returns to it.

## 100 turns, ~40k tokens (`long2`)

Details were planted early (turns 3–15) and mid-game (turns 40, 55, 70). There were 3 shared 90-turn pasts on DeepSeek V4 Flash, 7 probes each.

| Variant | Early details | Mid-game details | Total |
| --- | --- | --- | --- |
| full | 11/12 | 9/9 | **20/21** |
| recap | 12/12 | 9/9 | **21/21** |
| sum (one call over everything old) | 5/12 | 3/9 | 8/21 |
| sumr (rolling, like SillyTavern) | 3/12 | 1/9 | **4/21** |
| win | 2/12 | 1/9 | 3/21 |

**What the summaries kept.** Of 16 planted details, the record at turn 91 kept 2, 11 and 11 when made in one call, but only 2, 3 and 7 with rolling updates (10–13 rewrites; one record shrank to 175 words). Every "rewrite the whole record with updates" step loses specifics, and the losses compound.

**Knowing is not using.** Given time skips:
- a cloak promised back "on Friday" came up in all three sessions;
- a library trip promised for the new moon was never raised by the GM (0/3);
- a planted bell name never appeared in visible text, yet the GM recalled it when probed.

## Search instead of summary (`recall`)

From the branch turn, the GM sees only ~8k recent tokens plus a line that says the first N turns are hidden and searchable. The tool `recall(query)` is a plain program with no model call: BM25 over whole turns (the player's turn together with the GM's reply), returning the 5 best turns in story order, each up to 1,500 characters.

| Test | recall | For reference |
| --- | --- | --- |
| 100 turns (same branches as above) | **20/21**, GM request 14.5k tokens | full history 20/21 at 41.7k |
| first version (per-message search, 4 hits) | 14/21 | misses were search misses |
| new 40-turn games, DeepSeek V4 Flash | 16/16 | — |
| new 40-turn games, luna | 7/8 | — |

- **Models used the tool unprompted on every probe.** On ordinary turns they used it on 0–4 of 10 (luna on 7–8 of 8).
- **All misses were lexical.** For example, the query "what Mira gave Nao on the first day" did not contain "token" or "fish".
- **The size gain appears only on long games.** At 16–19k tokens the request is the same size or larger, because found turns are appended.

## Verdict

- Keep the full history until it stops fitting or becomes expensive (tens of thousands of tokens).
- After that, use a recent window plus verbatim search over the hidden history. If memory notes are needed, keep an append-only fact list with literal names and numbers, never a summary that is rewritten as a whole.
- Deadlines need a separate mechanism (open promises and deadlines), not memory.

**Caveats.**
- All memory tests ran in one synthetic world with one kind of planted detail (names, items, promises).
- The second recall version was tuned on misses from the same 100-turn probes. The "new games" were new runs in the same world, not an independent test.
- Probe judges were luna and DeepSeek. DeepSeek agreed with luna on 91% of probes (κ 0.77) and was a little more lenient.
