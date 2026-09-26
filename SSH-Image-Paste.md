# SSH image paste

Start on Windows with `python scripts\\ssh-clipboard\\ssh.py my-mac`, copy a screenshot, and press Alt+V in Pi. The Windows helper forwards a local Unix socket over SSH; `ssh-image-paste.ts` receives a PNG, adds it to the draft, and does not submit it. Text clipboard behavior is unchanged. The helper needs Python, PowerShell/OpenSSH, a Mac SSH server, and remote Unix-socket forwarding; the Mac extension alone cannot read the Windows clipboard.

The extension requires complete launcher-provided socket/token environment configuration and refuses malformed setup. The server binds to loopback, compares a bearer token, exposes `/image` and `/stop`, writes readiness state, watches its parent, and cleans state on shutdown. The client checks status and content type, aborts at 10 seconds, prevents duplicate pastes, cancels pending work during shutdown, and reports live-operation errors to the user.

The listener uses a random token/socket, accepts PNGs up to 20 MiB, and the Windows capture path limits images to 40 megapixels. Client validation checks the PNG signature, IHDR dimensions, IEND and CRC structure, UUID filenames, `O_NOFOLLOW`, file mode, and image directory before attachment. Saved images remain under `~/.pi/agent/ssh-images/` or the configured agent directory and are not automatically deleted; the token is not a boundary against same-user code.

```mermaid
sequenceDiagram
    participant Win as Windows clipboard helper
    participant SSH as SSH socket forwarding
    participant Pi as ssh-image-paste extension
    participant Draft as Pi draft
    Win->>SSH: forward screenshot bytes
    SSH->>Pi: authenticated local socket transfer
    Pi->>Draft: attach PNG without submit
```

Focused validation: `test/ssh-image-paste.test.mjs`, `test/ssh-clipboard-cli.test.mjs`, `test/ssh_clipboard_test.py`, and `npm run typecheck:ssh-image-paste`.

- [Pi extension](https://github.com/stanley50z/sz-pi-extensions/blob/main/extensions/ssh-image-paste.ts)
- [Windows helper README](https://github.com/stanley50z/sz-pi-extensions/blob/main/scripts/ssh-clipboard/README.md)

<!-- sidebar: SSH Image Paste -->
