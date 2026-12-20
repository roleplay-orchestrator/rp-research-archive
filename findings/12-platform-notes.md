# 12. Platform notes: RisuAI plugins, proxies, providers

Engineering facts that cost time to discover.

## RisuAI / PocketRisu plugins (API 3.0)

- **Sandbox.** Plugins run in an iframe (`allow-scripts allow-modals allow-downloads`) with a CSP that has no `unsafe-eval` and `connect-src 'none'`. Consequences:
  - **No code generation from strings.** Handlebars compiling templates at run time, or zod's JIT, fails on every turn. Precompile templates at build time and use zod with `jitless`.
  - **No network.** Models are reachable only through `runLLMModel`, which uses the main or auxiliary model and key the user configured in RisuAI. The plugin needs no key.
  - **A fake RisuAI in tests must forbid what the real one forbids.** A Node test passed while the real app failed, because Node allows `eval`. Run the built file with code generation from strings disabled, and in a browser iframe with the same CSP.
- **`runLLMModel` differs between builds.** In one PocketRisu build it returned a stream, in upstream RisuAI a string. Handle both.
- **Useful hooks:**
  - `addRisuReplacer('beforeRequest')` rewrites every request and receives the request mode, so service requests (memory summaries, translation) can be left alone;
  - `afterRequest` works only without streaming; `addProvider` gives full control, streaming included;
  - `registerMCP` exposes tools to the *main* chat model. It is the only "model calls the plugin" path;
  - storage comes in two kinds: synced (`pluginStorage`) and device-local (`getLocalPluginStorage`).
- **Permissions.** RisuAI asks once whether the plugin may modify requests. Builds from late October 2026 bind permissions to the plugin's code, so every update asks again.
- **Unloading.** Older builds left a reloaded plugin's `beforeRequest` handler behind, and sending could hang after a plugin update. This was fixed upstream in November 2026.
- **Finding the player's turn.** Lorebook entries and author's notes can come *after* the player's message. Do not assume the turn is the last message: match the chat's last user message, or find the user message that closes the exchange.
- **Chat comments.** `{{comment::…}}` is dropped from every request by RisuAI. `{{// …}}` was not handled by the chat parser in one build, so it reached the model.
- **Reasoning display.** A `reasoning_content` field is shown as a collapsible "Thoughts" block and is not fed back into history.

## Proxy servers between client and model

- **Client context windows shift.** Clients drop old messages as the chat grows, so state keyed on "the start of the chat" is lost; one sample lost 137 decisions for 50 items this way. Key per-chat state on a chat id or on content that persists.
- **Under real presets a proxy cannot reliably locate the player's turn** (blocks after it, prefill, fake dialogues), and it sees service requests as GM turns.
- **Cancel in-flight helper calls when the client disconnects** (stop, swipe), or they run on and cost money.
- **Report provider errors precisely.** A 403 from a network filter is not a bad key; 402 means the key is out of credit; moderation refusals need their own message.

## Claude through a CLI-backed proxy (claude-max-api-proxy)

Used in December 2026 to reach Claude Opus 5.5 through a subscription. Pitfalls for roleplay tests:
- **Default system prompt.** The CLI's default system prompt (a coding agent, ~38k tokens of cached context) wraps every request unless it is replaced. The proxy's `CLAUDE_BIN` option allows a wrapper that passes `--system-prompt` and runs in an empty folder.
- **Flattened chat.** The conversation is flattened into one text prompt, and temperature is not passed.
- **Emulated tools.** Tools are a text envelope; the model sometimes closes it with native tags, so a tolerant parser is needed (about 1 call in 4 in one run). `tool_choice` is ignored.
- **Input tokens are not reported.**

## Providers and models

- Some models cannot disable reasoning (GLM 5.3 Flash: HTTP 400). Reasoning tokens are billed as output.
- A model can print its reasoning as the answer when reasoning is off (Kimi K2.6). Count such service text in prose metrics.
- Pin dated model ids and check providers. Aliases have been moved to new versions silently, quality varies by provider, and OpenRouter's default routing stopped always picking the cheapest provider in late October 2026.
- A free proxy tier (ClawRouter) was usable for development but slow, with deduplication and caching quirks, errors inside streams, and reasoning that could not be disabled.
