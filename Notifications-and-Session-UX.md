# Notifications and session UX

`windows-notify.ts` handles Windows URI registration, click-to-focus, persistent background alerts, inactive-tab attention rings, and waiting-input rings. `ask-user.ts` marks the built-in blocked state while a question is open and restores the prior busy indicator after resolution. Windows helper scripts are platform-specific and use per-user registration.

`cmux-notify.ts` is an independent terminal adapter: on Pi's `agent_end` event it asynchronously runs `cmux notify --title "Pi" --body "Ready for input"`. The callback intentionally ignores process and socket errors, so the repository guarantees only an attempted notification with no surfaced error—not that Cmux exists or that a desktop notification was delivered. It requires a runtime where the `cmux` command/socket is available; there is no dedicated repository test for invocation or failure behavior.

`session-title.ts` renders only the explicit Pi session name, with Herdr-specific formatting when `HERDR_ENV=1`. `turn-elapsed.ts` displays live duration and retains the most recent completed duration. `pi-autoupdate.ts` runs `pi update --self` in the background at most daily, honors `PI_OFFLINE=1`, retries failures next session, and stores state under the configured Pi agent directory.

Failure is deliberately non-fatal: notification or update failures report without stopping the session. Focused tests are `test/windows-notify.test.mjs`, `test/ask-user.test.mjs`, `test/session-title.test.mjs`, `test/turn-elapsed.test.mjs`, and `test/pi-autoupdate.test.mjs`; Cmux currently has no focused test. Windows-only helper/focus behavior requires Windows validation.

- [Windows notifications](https://github.com/stanley50z/sz-pi-extensions/blob/main/extensions/windows-notify.ts)
- [autoupdate](https://github.com/stanley50z/sz-pi-extensions/blob/main/extensions/pi-autoupdate.ts)

<!-- sidebar: Notifications and Session UX -->
