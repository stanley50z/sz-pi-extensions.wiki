# Quickstart

## Install and load

```bash
git clone https://github.com/stanley50z/sz-pi-extensions.git ~/sz-pi-extensions
cd ~/sz-pi-extensions
npm install
pi install ~/sz-pi-extensions
```

`npm install` runs both package-owned postinstall scripts. The first updates the marked section of the Pi `APPEND_SYSTEM.md`; the second provisions the ignored Ketch skill checkout and best-effort CLI. Pi discovers `./extensions`, local `./skills`, pinned `sz-pi-subagents` skills, and the Ketch skill through the [`pi` manifest](https://github.com/stanley50z/sz-pi-extensions/blob/main/package.json). See [Installation and discovery](Installation-and-Discovery) before changing package registration.

For an existing session, run `/reload` after prompt/config changes. Restart Pi when a process-level or installed dependency change requires it.

## Task routing

| Intent | Canonical page | Entry points | Focused validation |
|---|---|---|---|
| Install or change discovery | [Installation and discovery](Installation-and-Discovery) | `package.json`, `scripts/install-append-system.mjs`, `scripts/install-ketch.mjs` | `npm install`; installation tests |
| Create, replace, resume, or reload a session | [Session workflows](Session-Workflows) | `new-session-cwd.ts`, `reopen.ts`, `reload-all.ts`, `replace-session.ts` | `node --test test/new-session-cwd.test.mjs test/reopen.test.mjs test/reload-all.test.mjs test/replace-session.test.mjs` |
| Add a model-facing tool or input behavior | [Tools and input](Tools-and-Input) | `ask-user.ts`, `file-search.ts`, `commit-button.ts` | corresponding `test/*.test.mjs` |
| Change skill filtering or delegated work | [Skill suites and subagents](Skill-Suites-and-Subagents) | `skill-invocation.ts`, `skill-suites.ts`, `subagents.ts` | skill invocation/suite tests |
| Change footer, usage, or Git status | [Footer and Git view](Footer-and-Git-View) | `sz-pi-footer.ts`, `lib/*usage*`, `sz-git-view/*` | footer, Git, rate-limit, and Copilot tests |
| Change notifications, titles, timing, or updates | [Notifications and session UX](Notifications-and-Session-UX) | `windows-notify.ts`, `cmux-notify.ts`, `ask-user.ts`, `session-title.ts`, `pi-autoupdate.ts` | focused notification/title/timing/update tests; Cmux has no dedicated test |
| Change `/fast`, `/r`, or keybindings | [Fast mode and reasoning](Fast-Mode-and-Reasoning); [Keybindings](Keybindings-and-Configuration) | `openai-fast-mode.ts`, `reasoning-command.ts`, `synced-keybindings.ts` | fast/reasoning/default/keybinding tests |
| Support remote screenshots | [SSH image paste](SSH-Image-Paste) | `ssh-image-paste.ts`, `scripts/ssh-clipboard/` | Node, Python, and typecheck commands |
| Change research setup | [Research integrations](Research-Integrations) | `install-ketch.mjs`, `config/APPEND_SYSTEM.md` | Ketch installer tests and manual CLI doctor |
| Change annotation UI | [Chrome annotation](Chrome-Annotation) | `chrome-extensions/sz-annotate/` | `test/sz-annotate-*.test.mjs` |

## Validation

Run the full regression suite with `npm test`. For a package-load smoke check use:

```bash
pi --offline --no-extensions -e . --list-models
```

For the SSH TypeScript surface use `npm run typecheck:ssh-image-paste`; the SSH page documents Python and Node helper checks. Platform-specific Windows notification/focus behavior cannot be fully proven on non-Windows hosts. See [validation and limits](Validation-and-Limits).

## Backlog and boundaries

There is no deferred repository area required for this initialization. The standalone Chrome annotation tool is intentionally documented as not yet integrated with Pi, and external Ketch, Firecrawl, Herdr, provider, and `sz-pi-subagents` behavior is documented only at this repository's integration boundary.

<!-- sidebar: Quickstart -->
