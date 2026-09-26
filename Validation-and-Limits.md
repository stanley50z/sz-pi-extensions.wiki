# Validation and limits

The default regression command is `npm test`; focused Node suites live under `test/`. Package installation runs both postinstall scripts: `install-append-system.mjs` must preserve unrelated prompt text, update only its markers, and be idempotent; `install-ketch.mjs` must be tested for clone/update, custom options, `--skip-cli`, missing Go, failed Go install, and missing PATH recovery. Use `node scripts/install-append-system.mjs` and `node scripts/install-ketch.mjs` for manual recovery.

Prompt installation throws on malformed or duplicate markers without modifying the destination; Ketch clone/fast-forward, missing Go, failed `go install`, PATH, custom destination/repository, and `--skip-cli` paths warn or return manual recovery instructions rather than aborting npm postinstall. SSH tests cover Python transport and Node client limits; readiness/state files and pending requests are cleaned on shutdown, while received images intentionally persist. Footer parsers ignore malformed events, opener failures are ignored, and provider failures render unavailable; invalid prompt markers throw. Skill tests cover completion and queued expansion failure paths.

For package loading, use `pi --offline --no-extensions -e . --list-models`. SSH validation combines `npm run typecheck:ssh-image-paste`, the Node wrapper tests, and Python `test/ssh_clipboard_test.py`; it is cross-platform and depends on the external SSH/clipboard environment. Windows notification URI registration and focus helpers (`windows-notify-launch.vbs`, `windows-notify-focus.ps1`) require Windows-only validation and cannot be fully verified on other platforms.

Known limits include `fd`/ripgrep/PATH requirements for search, bounded search display, 10-second Codex/SSH request or transfer timeouts, 20 MiB PNG and 40-megapixel capture limits, persistent SSH images, narrow-footer omission, five-file Git expansion, undocumented Copilot endpoint and local throttling, daily background autoupdate, and session-only Chrome annotations. Credentials remain external; do not commit them.

Focused feature pages describe each invariant; representative suites include `test/sz-pi-footer.test.mjs`, `test/install-append-system.test.mjs`, `test/install-ketch.test.mjs`, `test/ssh-clipboard-cli.test.mjs`, and the `sz-annotate` tests.

- [package scripts](https://github.com/stanley50z/sz-pi-extensions/blob/main/package.json)
- [test directory](https://github.com/stanley50z/sz-pi-extensions/tree/main/test)

<!-- sidebar: Validation and Limits -->
