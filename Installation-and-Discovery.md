# Installation and discovery

Clone the repository, run `npm install`, then install the editable package with `pi install ~/sz-pi-extensions` (use the local path appropriate to the machine). `package.json` declares extensions at `./extensions`, skills at `./skills`, pinned `sz-pi-subagents/skills`, and `node_modules/ketch/skills/ketch`; peer Pi packages and optional clipboard support are not bundled as implementation. The first two roots are tracked; dependency and Ketch roots become available after installation.

`postinstall` runs `scripts/install-append-system.mjs` and `scripts/install-ketch.mjs`. The tracked prompt source is `config/APPEND_SYSTEM.md`; the installed destination is `APPEND_SYSTEM.md` under `~/.pi/agent`, or under the directory selected by `PI_CODING_AGENT_DIR` (a leading `~` is expanded to the home directory). The installer replaces only the package-marked block and preserves unrelated instructions. A project `.pi/APPEND_SYSTEM.md` or explicit Pi `--append-system-prompt` can take precedence at runtime, but that resolution belongs to Pi, not this repository; this installer performs no semantic conflict resolution. It throws before writing when exactly one marker is present, markers are reversed, or either marker is duplicated, leaving the destination unchanged; no-marker files receive the block, and repeating installation updates only the managed block. `test/install-append-system.test.mjs` covers model guidance, preservation, repeat idempotence, insertion, malformed and duplicate layouts; there is no repository test proving Pi's project-file versus explicit-flag precedence, so that runtime behavior requires Pi-level or manual validation. The second clones/updates Ketch into ignored `node_modules` and best-effort installs its Go CLI. Neither external failure should make the package unusable; manual recovery is documented in [research integrations](Research-Integrations).

```mermaid
flowchart TD
    Install["npm install"] --> Prompt["Install marked APPEND_SYSTEM section"]
    Install --> Ketch["Clone Ketch skill and provision CLI"]
    Install --> Pi["Pi reads package.json pi manifest"]
    Pi --> Ext["Load ./extensions"]
    Pi --> Skills["Load local and dependency skills"]
```

Validate with `npm test` and `pi --offline --no-extensions -e . --list-models`. Do not commit credentials; Ketch configuration and Pi auth live outside this repository.

- [manifest](https://github.com/stanley50z/sz-pi-extensions/blob/main/package.json)
- [prompt installer](https://github.com/stanley50z/sz-pi-extensions/blob/main/scripts/install-append-system.mjs)
- [Ketch installer](https://github.com/stanley50z/sz-pi-extensions/blob/main/scripts/install-ketch.mjs)

<!-- sidebar: Installation and Discovery -->
