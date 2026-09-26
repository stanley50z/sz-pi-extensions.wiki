# Testing and validation

Use `npm test` for the complete Node test suite. For a focused change, run the matching `test/*.test.mjs`; footer changes should start with `node --test test/sz-pi-footer.test.mjs`, installer changes with the two install suites, and SSH changes with both Node SSH suites plus Python. Run `npm run typecheck:ssh-image-paste` for the TypeScript SSH extension.

The package-load smoke check is `pi --offline --no-extensions -e . --list-models`. Windows notification/focus behavior is platform-dependent. Ketch, Firecrawl, provider APIs, Go, fd, ripgrep, SSH, and browser behavior are external prerequisites; tests can validate local adapters and failure paths but not service availability.

- [validation limits](Validation-and-Limits)
- [installation](Installation-and-Discovery)

<!-- sidebar: Testing and Validation -->
