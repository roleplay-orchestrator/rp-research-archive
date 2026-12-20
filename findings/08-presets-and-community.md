# 08. Community presets vs program mechanisms

**Question.** RisuAI and SillyTavern players use large community presets (prompt collections, sometimes with Lua or regex). Which preset techniques improve a GM? What do program-level mechanisms add over a good preset?

**Answer.**
- **The prompt layer is already well covered by presets:** GM instructions, "don't write for the player", style, a plan before the reply, a reminder at the end. They are usually broader than a hand-written GM prompt, with toggles for the player.
- **Single rules lifted out of presets did not hold up** on held-out cards and two models.
- **No preset in a 9-family archive calls a model while the request is being rewritten.** Program mechanisms (cutting unspoken thoughts, first-contact canon, per-turn size, format repair) exist only outside presets. Their gain over the *best* prompt rule is mostly untested.

## Single rules from presets (tested)

Setup:
- dev half: 5 public cards with bait turns, plus 20 human turns (13 from a private player, 7 from PIPPA);
- held-out half: 11 cards;
- models: GLM 5.3 Flash and DeepSeek V4 Flash;
- judge: Gemini 3.8 Flash.

**H1 — "the content of the player's items and past is the player's to decide"** (as a line in the instructions, or as a note after the turn):

| | Base | Line | Note |
| --- | --- | --- | --- |
| Dev: GM invents the text of the player's letter | 9/10 | 3/10 | — |
| Held-out: invented content (44 replies) | 35 | 30 (−14%) | 27 (−23%) |
| Held-out pairs vs base (rule : base) | — | 36 : 52 | 35 : 53 |

The effect held only on GLM. The judge slightly preferred replies without the rule, because a letter read aloud is "more interesting".

**H2 — "don't echo the player's lines":**
- removed echo on a bait turn ("It's a long story" → "A long story," he repeated);
- on real human turns, echo did not drop (10 → 13 of 40);
- the judge picked replies with the rule half as often (26 : 52).

A side observation: measures in seconds and inches were a habit of one model (14% of GLM replies in live play, 5% for other models).

**Takeaway.** One prompt line works differently on different models, and judges often disagree that it improves the reply. Toggles fit player-taste rules better than defaults do.

## Preset archive review

Families read in full:
- **RisuAI:** Cupcake, Sodemon, Managem, Memorandum;
- **SillyTavern / Marinara:** Freaky Frankenstein 5.4, AviQF1, Nemo Engine 12.1, Lucid Loom 3.4, Sola V3.

**What every family has:** GM role instructions, player-agency rules, style and tic lists, a hidden plan or reasoning folded away, a reminder at the end of the context, player toggles (control over the player character, POV, tense, length, difficulty, genre, language).

**What presets do better than a bare engine prompt:**
- player-facing settings;
- nothing to install;
- model- and language-specific tic lists;
- block order arranged for prompt caching;
- randomness and off-screen NPC activity (a matter of taste).

**Not found in any preset:** a model call during request rewriting.

**Elsewhere in the community** a module exists of the same kind as the desk: Input-Enhancer for RisuAI uses `axLLM` in Lua `onStart` to rewrite declared outcomes in the player's input ("and he takes out a bag of gold") into attempts.

**Strong prompt rivals for the mechanisms:**
- **RP CORE** (Korean community preset, v0.3.19): perception-first rules — unknown means unknown; minor things pass unnoticed; never narrate that a signal "went unnoticed", because that is itself a reaction. It is the rival M1 should be tested against.
- **"Knowledge Gaps"**: characters show not-knowing through confusion, misreading and confident wrong actions. It is the rival for M2.

**Ideas worth testing (not done):**
- characters need not follow the player; following is a decision;
- a name is knowledge too: no one uses a name before introductions;
- NPCs may reason wrongly;
- a dice roll in code, with the GM receiving only the outcome.

**Not worth taking:**
- jailbreak blocks;
- fake "lock" markers for secrets, which our marking experiment predicts make leaks worse;
- big ban lists without a coherence check.

## What RisuAI itself allows (checked in the source)

- **Lua:**
  - while the request is being rewritten (`editRequest` and the other edit listeners), Lua cannot call a model;
  - Lua with low-level access can call `LLM`/`axLLM` in `onStart`, `onOutput` and `onButtonClick`.
- **A plugin (API 3.0):**
  - can rewrite every request in `beforeRequest` and knows the request mode, so service requests (summaries, translation) can be skipped;
  - can call the user's configured models through `runLLMModel`;
  - can store data in plugin storage.

  That is everything a proxy server can do, without guessing where the player's turn is.
- **A proxy server under real presets misidentifies the player's turn.** Presets put blocks after the turn, prefill the assistant reply or build fake dialogues. Proxies also treat service requests as GM turns. A plugin sees the chat itself.
- **RisuAI already does part of what tools add:** fuzzy image-name matching, showing reasoning, HypaV3 summaries and Hanurai memory.

## Verdict

- Do not compete with presets on GM prompt text.
- Put mechanisms where presets cannot go: model calls inside the client (plugin).
- Test each mechanism against the best prompt rule, not against a bare GM. That test is still open for M1 vs RP CORE and M2 vs "Knowledge Gaps".
