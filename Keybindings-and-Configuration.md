# Keybindings and configuration

`synced-keybindings.ts` merges package defaults into `~/.pi/agent/keybindings.json` (or the configured Pi agent directory) when Pi loads the extension. It currently adds Ctrl+Backspace for `tui.editor.deleteWordBackward` alongside Pi defaults, preserves unrelated user bindings, and lets the package recreate the preference on another machine. It is persistent configuration, not a transient shortcut implemented only in the TUI.

The change surface is the extension’s default map and merge logic; users should customize Pi’s configuration while preserving the package-owned invariant. Existing sessions receive the behavior through Pi resource loading, so use `/reload` when appropriate. Focused validation is `test/synced-keybindings.test.mjs`; broader resource loading is covered by the package-load smoke check in [validation](Validation-and-Limits).

- [synchronized keybindings](https://github.com/stanley50z/sz-pi-extensions/blob/main/extensions/synced-keybindings.ts)

<!-- sidebar: Keybindings and Configuration -->
