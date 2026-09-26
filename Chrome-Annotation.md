# SZ Annotate Chrome MVP

`chrome-extensions/sz-annotate/` is a standalone Manifest V3 extension, not a Pi extension. Its popup starts annotation mode; content code highlights and selects elements, captures comments and selectors, renders numbered markers, and formats a Markdown prompt. The background service worker coordinates extension actions and screenshot/clipboard helpers. Permissions include `activeTab`, `scripting`, `tabs`, and `downloads`; the manifest registers `<all_urls>` content access and Ctrl/Cmd+Period.

The MV3 service worker, popup, content bootstrap, and command shortcut communicate through page/extension messages to activate annotation and export. Content scripts broadly match `<all_urls>`, while host permissions explicitly include localhost development variants; web-accessible resources support injected page assets. Unsupported pages or missing injected state are reported by the popup/background path rather than silently creating annotations. Export copies Markdown and can download the combined screenshot through the declared `downloads` permission.

The workflow is session-only: annotate a local page, copy the generated Markdown, then capture one combined visible-viewport screenshot and attach it manually in Pi. Refresh/browser restart clears state; there is no direct Pi integration, native messaging, persistence, team sync, authentication, server storage, full-page stitching, or cross-origin iframe annotation. Off-screen annotations may not appear in the screenshot.

Focused tests cover manifest, background utilities, clipboard, DOM utilities, keyboard handling, formatter, metadata, selector, and are named `test/sz-annotate-*.test.mjs`.

- [manifest](https://github.com/stanley50z/sz-pi-extensions/blob/main/chrome-extensions/sz-annotate/manifest.json)
- [annotation README](https://github.com/stanley50z/sz-pi-extensions/blob/main/chrome-extensions/sz-annotate/README.md)

<!-- sidebar: SZ Annotate Chrome MVP -->
