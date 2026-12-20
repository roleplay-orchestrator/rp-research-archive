# 07. Format keeper: images, HUDs and status blocks the card requires

**Question.** Many RisuAI cards require output elements in every reply or on events: image tags (`<img="Name smile">`), HUD or status lines, windows. Can a helper "after the GM" keep them in place? Which is better: reminding the GM before the reply, or repairing the reply afterwards?

**Answer.**
- On ordinary cards the model already places the elements.
- Elements drop out mainly when the card's rules sit far from the end of the context. There a reminder helps (0 → 50%) and repair brings them to 100% without changing a word of the reply.
- Streaming limits repair to elements at the end of the reply.

## Setup

- **Extract:** a helper reads the card and its lorebook once and lists the required elements: name, always or on a condition, placement, allowed values (for example, the card's image list).
- **Remind:** a short note before the reply.
- **Repair:** a helper inserts missing elements between paragraphs and must not change the words. Prompts: `snippets/prompts/format/`.
- **Data:**
  - 9 cards (mostly public RisuRealm cards, plus a few from a private library);
  - GLM 5.3 Flash, 72 replies; gpt-5.6-luna, 36 replies;
  - repair applied to the same replies.

## Results (GLM 5.3 Flash)

| Elements | No instructions | Base | Reminder | After repair |
| --- | --- | --- | --- | --- |
| Conditional (e.g. image when expression changes) | 75% | 67% | 80% | 90% |
| Mandatory in every reply | — | 96% | 89% | 100% |

- **The one real failure:** a card whose rules sat far from the end of the context (with an older preset). Images there: 0/6 base, 3/6 with a reminder, 6/6 after repair.
- **On 7 public cards** images were already present in 100% of replies.
- **luna does it itself:** conditional elements 95% in base, 100% with a reminder; mandatory elements 100%.
- **Repair:**
  - inserted 41 tags, all from the card's own lists;
  - changed the words in none of 90 replies;
  - cost a median $0.001 and 1.4 s per reply on GLM Flash ($0.0054 and 5.3 s on luna);
  - was called in 38 of 54 replies, because extraction also finds rare event elements.
- **Placement:** 14 of 15 inserted images were placed after the paragraph where the character's expression changed.
- **Streaming:** in streaming mode with `append`, repair could never put an image inside text the client had already shown. Only end-of-reply elements (HUD, status blocks) can be added there; images inside the text need the reply held back until repair finishes.

## Side findings

- RisuAI already matches image names case-insensitively and with typos of up to 4 letters. A name check on top of it fixes only missing prefixes: 11 of 760 tags in one sample.
- Keeping one last copy of a HUD in old messages is a trade-off. Some cards strip old HUDs themselves, and the model then loses the example.

## Verdict

- A post-GM keeper is reliable and harmless to prose.
- It is needed mostly where presets push the rules far from the end, and for end-of-reply blocks.
- The cheapest default under streaming: a reminder, plus repair only for end elements.
- Images chosen by a separate classifier after the reply, as RisuAI and SillyTavern expression systems do, avoid the problem altogether.
