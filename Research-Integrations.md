# Research integrations

Ketch is an external research transport, not a separately implemented Pi extension here. The package provisions its skill checkout and optionally installs the `ketch` CLI. Configure externally with `ketch config`, `ketch config set backend brave`, provider-key commands, and `ketch doctor --json`; keyless backends are also available through Ketch. Its skill routes web, code/documentation search, extraction, and crawling.

Firecrawl is an optional specialist skill for managed rendering, broad crawling, monitoring, structured extraction, and local parsing. Install/authenticate its CLI separately and check `firecrawl --status`; the skill is credit/concurrency aware and sends authenticated user-browser work to browser-harness instead. Credentials and external service behavior are outside this repository.

The Ketch installer is best effort. `readOptions` accepts repository, destination, Go package, and `--skip-cli` options and normalizes the destination; `installSkillRepo` clones a fresh checkout or fast-forwards an existing Git checkout, rejects an existing non-Git destination, and sets `GIT_TERMINAL_PROMPT=0` so authentication cannot hang npm. Clone/update failures are warnings with manual recovery rather than package-owned feature guarantees. `installCli` skips when requested, otherwise checks PATH, discovers Go, runs `go install`, and warns when the resulting bin directory is not on PATH; absent Go or failed CLI installation does not provide the CLI. Use `node scripts/install-ketch.mjs` or `go install github.com/1broseidon/ketch@latest` manually. Focused evidence is `test/install-ketch.test.mjs` (fresh checkout, npm lifecycle provisioning, and failure paths) and `test/firecrawl-skill.test.mjs`.

- [Ketch installer](https://github.com/stanley50z/sz-pi-extensions/blob/main/scripts/install-ketch.mjs)
- [research feature overview](https://github.com/stanley50z/sz-pi-extensions/blob/main/README.md)

<!-- sidebar: Research Integrations -->
