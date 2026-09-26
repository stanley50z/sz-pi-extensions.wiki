# Session workflows

`/new` opens a cwd selector with the active cwd preselected and recent session directories deduplicated by activity; `/neww` creates immediately in the active cwd. `/name` regenerates a model title and `/name <title>` preserves manual naming. Provider endpoint resolution is retained for naming, including Copilot account endpoints.

`/copy-all` copies only the active branch’s user and assistant messages, excluding tool output and hidden reasoning. `/rn` is a replacement-session command, not a new-session shortcut: it creates the replacement and only then deletes the replaced session file. `/reopen` replaces Pi in the same terminal and resumes the saved conversation, preserving project/model/reasoning while refusing RPC mode, active turns, queued messages, or unsaved sessions; its parent waits synchronously for the replacement. Built-in `/reload` refreshes resources in the current instance, whereas `/reload-all` reaches every normal instance using the package, defers busy instances, and leaves Automode unchanged. `/exit` is the custom exit command.

The important lifecycle invariant is that destructive replacement and process relaunch happen only after required state is saved and cleanup is complete. Focused tests: `test/new-session-cwd.test.mjs`, `test/session-auto-name.test.mjs`, `test/session-title.test.mjs`, `test/copy-session.test.mjs`, `test/replace-session.test.mjs`, `test/reopen.test.mjs`, and `test/reload-all.test.mjs`.

- [new session](https://github.com/stanley50z/sz-pi-extensions/blob/main/extensions/new-session-cwd.ts)
- [reopen](https://github.com/stanley50z/sz-pi-extensions/blob/main/extensions/reopen.ts)
- [reload all](https://github.com/stanley50z/sz-pi-extensions/blob/main/extensions/reload-all.ts)

<!-- sidebar: Session Workflows -->
