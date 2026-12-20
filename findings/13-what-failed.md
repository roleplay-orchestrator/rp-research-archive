# 13. What failed (and what to do instead)

A consolidated list. Each item links to the study with the numbers.

| Idea | What happened | Do instead |
| --- | --- | --- |
| Generate each NPC in an isolated context, narrator writes the player's view ([01](01-isolation-vs-single-gm.md)) | No leaks, but lost to one GM 44 : 1; writer + isolated minds lost 27 : 8 … 14 : 7 | One GM; isolation as checks and data |
| Knowledge guard: the model checks its own reply and rewrites leaks ([01](01-isolation-vs-single-gm.md)) | Did not reduce leaks; the same model checks itself poorly | Remove the knowledge from the GM's input ([05](05-secrets-and-played-ignorance.md)) |
| State scribe or ledger shown to the GM every turn ([01](01-isolation-vs-single-gm.md)) | Lost 2 : 6, 2 : 6, 3 : 5 on 14–16-turn sessions; the history fit anyway | Full history; state only when history must shrink |
| Ask the GM to write a plan ([02](02-gm-prompt-levers.md)) | Models mostly don't write it; the gain came from *what to consider* | Silent consideration (3 wins, 5 ties, 0 losses) |
| Control reply length in the main prompt ([02](02-gm-prompt-levers.md)) | No short replies at all; GLM inflated 64% of replies | A separate size decision before the turn |
| Rolling summaries for long games ([03](03-long-game-memory.md)) | 4/21 details at 100 turns; each rewrite loses specifics | Full history, then window + verbatim search (20/21) |
| Banned-word list against slop ([04](04-prose-tics.md)) | Best on the metric, worse coherence (0 : 2, 0 : 3) | Short style brief with structural rules |
| Prompt rule "characters guard what they know" ([05](05-secrets-and-played-ignorance.md)) | Leaks 17/72 → 17/72; scenes more passive | Program mechanisms M1 and M2 |
| Mark the player's thoughts "nobody heard this" instead of cutting ([05](05-secrets-and-played-ignorance.md)) | About 3× more mind reading than cutting or doing nothing | Cut them; give them only to listeners who hear thoughts |
| Thought cutting without knowing who hears thoughts ([05](05-secrets-and-played-ignorance.md)) | An inner-voice character went deaf on 8 of 10 turns | Read listeners from the card; track who hears *now* |
| Force the agent GM to consult a character every turn ([06](06-agent-gm.md)) | Poorer characters, lost 5 : 15 | Voluntary consultation; it depends on the model |
| Agent GM to fix played ignorance ([06](06-agent-gm.md)) | Slips stay in lines the GM writes itself | M1 + M2 |
| Single rules from community presets ("player decides their items", "no echo") ([08](08-presets-and-community.md)) | Held-out −14…−23% only on one model; "no echo" worse (26 : 52) | Toggles for taste; test against the best prompt rival |
| Format repair while streaming ([07](07-format-keeper.md)) | Cannot insert into text already shown | Reminder + end-of-reply repair; separate image classifier |
| Instruction "describe only what the player perceives" ([02](02-gm-prompt-levers.md)) | Characters followed the player around | Removed |
| One-order LLM pair judging ([10](10-evaluation-methodology.md)) | First-shown text won 10 of 12 in an A/A test | Both orders, win only on agreement |
| A proxy server as the main way to add mechanisms ([08](08-presets-and-community.md)) | Misreads the player's turn under real presets; needs a PC | A client plugin |
