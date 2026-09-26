# Footer and Git view

`sz-pi-footer.ts` composes cwd/branch/session identity, token speed and cost, context, model/provider/reasoning, fast state, subscription usage, and Copilot consumption. Speed resets at session/turn start, updates during assistant deltas, finalizes at message end, and is cleared when no active generation exists. It refreshes on Pi lifecycle events and ignores malformed Git, Codex, and subagent payloads rather than corrupting state. Copilot usage is gated on a Copilot model and supported OAuth refresh credential; requests have a 10-second timeout, are deduplicated/throttled per unchanged credential, cancel or become stale on auth/model/shutdown changes, and display loading, valid zero, or `unavailable` states. Codex windows are accepted only when validated percentages and positive integer durations meet the parser rules.

The cwd is clickable in fullscreen mode and opener errors are ignored; centered Git totals are clickable when width permits. `extensions/sz-git-view/collector.ts` is read-only: it summarizes tracked/staged changes and untracked text lines, publishes `sz-git-view:update`, and publishes `null` outside Git or during shutdown. The collector chooses `sessionManager.getCwd()` and falls back to `ctx.cwd` when no session manager cwd is available. Tool completions, `turn_end`, and `session_start` trigger refresh; a null/shutdown update collapses visible details. The footer can expand at most five files ordered by changed lines and tolerates deleted/changed files through collector failure handling. It does not run a server, browser, socket, visual commit graph, history, or code-diff viewer; narrow terminals may omit centered content.

```mermaid
sequenceDiagram
    participant Pi as Pi lifecycle
    participant Footer as Footer extension
    participant Git as Git collector
    participant Usage as Usage clients
    participant Tui as Pi footer UI
    Pi->>Footer: session or turn event
    Footer->>Git: collect summary
    Git-->>Footer: summary or null
    Footer->>Usage: read validated usage when due
    Usage-->>Footer: data or unavailable
    Footer->>Tui: render width-aware state
```

Focused tests: `test/sz-pi-footer.test.mjs`, `test/sz-git-view.test.mjs`, `test/codex-rate-limits.test.mjs`, and `test/copilot-usage.test.mjs`.

- [footer](https://github.com/stanley50z/sz-pi-extensions/blob/main/extensions/sz-pi-footer.ts)
- [Git collector](https://github.com/stanley50z/sz-pi-extensions/blob/main/extensions/sz-git-view/collector.ts)
- [Codex limits](https://github.com/stanley50z/sz-pi-extensions/blob/main/lib/codex-rate-limits.ts)

<!-- sidebar: Footer and Git View -->
