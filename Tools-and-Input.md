# Tools and input

`minimal-tool-output.ts` registers the built-in `read`, `bash`, `edit`, `write`, `find`, `grep`, and `ls` definitions through `registerMinimalTool`. The wrapper delegates execution using `ctx.cwd` at call time, not only the registration process directory. It indexes tool-call/result messages into groups and renders compact collapsed output, pending output, errors, and skill reads; extension reload clears the shared grouping state. `test/minimal-tool-output.test.mjs` covers registration, delegation, grouping, skill-read rendering, and reload safety.

`ask_user` validates a question, two to five choices, option labels/descriptions, and a free-form answer, then reports waiting state to the UI/Herdr. Custom answers may read clipboard text and optional images, writing clipboard PNG data to a temporary file; clipboard failures are swallowed. Predefined selection, custom answer, dismissal, cancellation, and no-UI outcomes are distinct, and each clears the blocked state and restores the prior indicator. `find_files` and `search_text` wrap `fd` and ripgrep, require both on `PATH`, bound displayed output, and save complete truncated results to a temporary file.

`skill-invocation.ts` provides `$skill-name` autocomplete and equivalent skill expansion; unknown `$name` remains text. `commit-button.ts` exposes a commit button and queues it while busy. Explicit commit invocation temporarily selects `deepseek/deepseek-flash` when available and restores prior settings. `minimal-tool-output.ts` hides result bodies and image previews, keeps skill/subagent summary lines, and uses Ctrl+O for collapsed/grouped views. Alt+V is documented in [SSH image paste](SSH-Image-Paste).

Focused tests: `test/ask-user.test.mjs`, `test/file-search.test.mjs`, `test/commit-button.test.mjs`, `test/skill-invocation.test.mjs`, and `test/minimal-tool-output.test.mjs`.

- [ask_user](https://github.com/stanley50z/sz-pi-extensions/blob/main/extensions/ask-user.ts)
- [local search](https://github.com/stanley50z/sz-pi-extensions/blob/main/extensions/file-search.ts)

<!-- sidebar: Tools and Input -->
