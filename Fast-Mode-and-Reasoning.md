# Fast mode and reasoning

`/fast`, `/fast on`, and `/fast off` persist state in `openai-fast-mode.json` under the effective Pi agent directory and synchronize running Pi sessions and native Pi children. The provider hook applies to OpenAI Responses/Codex Responses models; Codex children receive the corresponding `serviceTier`, while Claude Code uses its own harness.

`/r` changes reasoning level. `model-thinking-defaults.ts` maps model families such as Luna/DeepSeek to `max` and Sol/Fable 5.1 to `high`, excluding `minimal`; completed short arguments can submit with one Enter. State changes are restored or invalidated according to model/session lifecycle.

Focused tests: `test/openai-fast-mode.test.mjs`, `test/reasoning-command.test.mjs`, and `test/model-thinking-defaults.test.mjs`.

- [fast mode](https://github.com/stanley50z/sz-pi-extensions/blob/main/extensions/openai-fast-mode.ts)
- [reasoning command](https://github.com/stanley50z/sz-pi-extensions/blob/main/extensions/reasoning-command.ts)

<!-- sidebar: Fast Mode and Reasoning -->
