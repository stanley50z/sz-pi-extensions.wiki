# sz-pi-extensions

This repository is an editable Pi package containing UI extensions, workflow commands, local tools, skills, installation helpers, and a standalone Chrome annotation MVP. Start with [quickstart](quickstart), then use the task-routing table there to reach the owning system and focused tests.

## System map

- [Installation and discovery](Installation-and-Discovery) explains `package.json`, npm lifecycle scripts, Pi manifest registration, global prompt installation, and external package boundaries.
- [Session workflows](Session-Workflows) covers session creation, replacement, resuming, copying, naming, and reload commands.
- [Tools and input](Tools-and-Input) covers `ask_user`, search tools, skill entry, commit actions, and compact rendering.
- [Skill suites and subagents](Skill-Suites-and-Subagents) documents persistent suite filtering and the pinned `sz-pi-subagents` boundary.
- [Footer and Git view](Footer-and-Git-View) documents the integrated status surface and Git event collector.
- [Notifications and session UX](Notifications-and-Session-UX) covers Windows, Herdr, titles, timing, and background update behavior.
- [Fast mode and reasoning](Fast-Mode-and-Reasoning) covers `/fast`, `/r`, persistence, and provider differences.
- [Keybindings and configuration](Keybindings-and-Configuration) covers synchronized Pi keybindings.
- [SSH image paste](SSH-Image-Paste), [research integrations](Research-Integrations), and [Chrome annotation](Chrome-Annotation) document cross-platform and external workflows.
- [Validation and limits](Validation-and-Limits) is the canonical test and operational constraints page; [source map](Public-Commands-and-Source-Map) routes intent to files and symbols.

## Ownership boundary

Source and tests are authoritative. `sz-pi-extensions` owns the code under `extensions/`, `lib/`, `scripts/`, `config/`, and `chrome-extensions/`; Pi, `sz-pi-subagents`, Ketch, Firecrawl, Herdr, and provider APIs remain external systems.

## Source

- [Repository README](https://github.com/stanley50z/sz-pi-extensions/blob/main/README.md)
- [Package manifest](https://github.com/stanley50z/sz-pi-extensions/blob/main/package.json)

<!-- sidebar: Home -->
