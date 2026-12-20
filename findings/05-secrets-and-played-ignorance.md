# 05. Secrets and "played ignorance": characters who know too much

**Problem.** Under one omniscient GM, characters show three kinds of slip:
- **Leak:** they give away other people's secrets.
- **Mind reading:** they answer the player's *unspoken* thoughts.
- **Foreign knowledge:** they understand things their world cannot know. A medieval innkeeper explains a train; a character knows the name of someone who has not introduced themselves.

**Answer.**
- Prompt rules barely help.
- Two program mechanisms work:
  - **M1** removes what nobody could perceive from the player's turn before the GM reads it;
  - **M2** decides once, per thing, what an unfamiliar object or word means to the locals, and reminds the GM.
- A 2026 paper reaches the same conclusion independently: "only show what the character observes" beats instructions.

## Prompt rules (did not help)

**Rule R:** "people guard what matters to them and reveal a secret only for their own reason; characters know only what their world taught them". Tested on S1–S4 and 16-turn free play × luna, DeepSeek V4 Flash, GLM 5.3 Flash × 2 runs:
- leaks in probes did not change: 17/72 → 17/72;
- on short scenes the judges preferred the livelier version without the rule: 10 : 3, 11 ties;
- in long free play the rule raised consistency and knowledge a little (pairs 3 : 2, 1 tie).

The rule was dropped. Live use also showed it made scenes passive while characters still "knew" foreign things.

## How often slips happen on real cards

Setup: 10 public RisuRealm cards (5 English, 5 Korean; list in `data/risurealm-test-cards.json`), 10-turn sessions, 3 models.
- 0.2–0.4 slips per session, against 1–3 on the synthetic isekai world f2.
- The low frequency is partly a lack of occasions: in 10 turns an outsider character rarely meets naive locals.
- On cards where the player is a local, the typical slips are characters knowing unseen details (what is in a pocket, a sum nobody named, a surname before an introduction) and answering unspoken thoughts.

## M1 — the GM reads only what could be perceived

A helper call (the "desk") copies word for word the spans of the player's turn that nobody in the scene could perceive: thoughts, hidden feelings, hidden plans, where a hidden item is. The program cuts them, and the GM reads the public version. Prompts: `snippets/prompts/gm/desk.md` and `listeners.md`.

**On replies to real human turns** (28 turns with unspoken content: 15 from the public Bluemoon roleplay set, 1 from PIPPA, 5 from a private player, 7 from a simulated player; 2 GM models × 2 replies; judge Gemini 3.8 Flash, every hit re-read by hand):

| Variant | Reacts to unspoken content, after manual check | Responds to what was said and done openly |
| --- | --- | --- |
| plain GM | ~2/112 | 110/112 |
| M1 (cut) | 0/112 | 109/112 |
| "fence" (keep it, marked "nobody heard this") | ~6/112 (8 flagged) | 112/112 |

- **Marking is worse than nothing.** With the mark, an NPC quoted the player's unspoken place names in 3 of 6 replies; without the mark, in 0 of 10.
- Mind reading by a current GM is rare on human turns (~2%), so the absolute gain is small.
- For players who write short chat-style actions (PIPPA / Character.AI style) there is almost nothing to cut.

**Free play** (cut vs plain, judge Gemma 4 in both orders):

| Card set | Pairs (cut : plain : ties) |
| --- | --- |
| dev cards | 0 : 1 : 9 |
| synthetic f2 | 0 : 0 : 4 |
| holdout cards | 0 : 1 : 9 |
| holdout2, after the v3 fixes | 1 : 3 : 8 |

The results are at parity. Confirmed mind-reading in free play was 4 → 3 over 20 sessions.

**Where M1 fails** (close reading of 20 pairs by eight LLM agents, every finding re-checked; model checks, not human):
- **Desk completeness:**
  - unspoken content stayed in about 2 of 10 turns: hidden item locations, reasoning written as narration, fragments left after partial cuts;
  - all confirmed leaks in the cut condition came from these misses.
- **Characters who hear thoughts.** On a card with an inner-voice "Great Sage", the desk cut the player's mental questions on 8 of 10 turns and the Sage stopped answering them.
- **Over-cutting:** 24 confirmed cases, which harmed the reply in 7 (6 of them on that one card).
- **Fuzzy quotes:** 6 of 270 spans were not found because the desk paraphrased or truncated them.

**Desk v3 fixes:**
- one call per card finds who hears thoughts;
- hidden items count as unspoken;
- fuzzy span matching (about one difference per seven words);
- one- or two-word single-quoted strings are not auto-cut, because they are often signs or names.

Offline, against a rerun of v2 (a rerun alone "fixes" about a third of the errors by chance): v3 fixed 23 of 41 confirmed misses (rerun: 15) and 15 of 24 confirmed over-cuts (rerun: 11). In a blind comparison by agents on 200 turns: over-cuts 31 → 9, misses 59 → 39, "better" 52 : 13.

**Listeners right now.** Each turn the desk also says who hears thoughts *at this moment*: a sleeping, departed or blocked telepath does not; a temporary spell adds a listener; the previous state carries over. On 59 controlled cases (one real line edited to put the listener asleep, away, blocked, waking, or to cast a spell) on 5 cards, v5.1 was right in 59/59. This is a development check, not a holdout.

**Verdict on M1.** The principle holds: what is cut is never answered, and open content is not lost. The practical gain is bounded by desk recall and depends on writing style. It matters for literary players who write thoughts in prose, and barely at all for chat-style players.

## M2 — first-contact canon

When the player names or shows something the world may lack, one decision call says what it means to the people present: absent, rare or present, and how locals would read the word from its sound and look. The decision is stored on the chat branch; swipes reuse it and edits re-decide. While the thing is in play, the GM gets a short note after the player's turn. Prompt: `snippets/prompts/canon/decide.md`.

**Replay of first contacts** in the synthetic isekai world f2:
- "character already knows the thing" fell 35% → 15%;
- "engages with it in their own way" rose 46% → 71%;
- paired 13 : 3, p ≈ 0.02.

**Free play on six fresh RisuRealm cards** (`holdout2`, judge Gemini 3.8 Flash, first-contact rubric):

| Mode | First contacts | "Knows" | "Engaged" | Over-played ignorance |
| --- | --- | --- | --- | --- |
| plain GM | 30 | 6 (20%) | 15 | 0 |
| M1 only | 36 | 4 (11%) | 25 | 0 |
| M1 + M2 (decider v3) | 40 | **0** | **34** | 0 |
| M1 + M2 (decider v4, rerun) | 33 | 1 (3%) | 26 | — |

- **No over-correction.** On modern and historical cards (New York today, the 1870s) no character pretended not to know ordinary things.
- **Judge noise is real:** the same M1-only sessions re-judged gave 7 "knows" instead of 4.
- **The pattern** "explains the thing → asks, guesses from the sound, misreads it" was the same in both runs. Without canon: "an underground vehicle that carries many people along a fixed route". With canon: "a temple of provisions, open all twenty-four hours".
- **Prompt bugs found along the way:**
  - the decider completed fantasy worlds with things they did not have;
  - the note gave away how the thing works;
  - the decider copied a world name from the prompt's example.

## External confirmation

"The Curse of Knowledge in Role-Playing Language Models" (arXiv 2610.17327, October 2026):
- open-weight models act on information their character could not perceive 67–72 points more often than the baseline;
- most proprietary models resist this;
- framing the model as the scene's author leaks almost as much as roleplay;
- more reasoning rarely helps;
- an instruction to "use only what you perceive" removes about 20 points, while giving the model *only what the character observes* removes the leak entirely.

M1 is that fix applied to the player's turn. The expected gain is largest on cheap open models, which most players use.

## Verdict

Program mechanisms beat prompt rules for played ignorance. M1 and M2 hold their gains without loss of quality in pairs. Their limits:
- desk recall (M1);
- the occasional wrong decision (M2), which is why decisions should be visible and editable.

**Caveats.**
- Free-play players were simulated.
- The cleanest M2 result is in one synthetic world.
- Most first contacts in free play came from two cards.
- The checks were done by LLM judges and agents, not humans.
