# iamhero — Claude Code plugin marketplace

One plugin, `iamhero`, that connects Claude Code to [iamhero.dev](https://iamhero.dev):

- **MCP** — the iamhero task tools (find, claim, report, review);
- **hook** — tells iamhero which sessions are alive and what they work on;
- **channel** — pushes messages from the owner (the iamhero Sessions page or
  dispatcher) into the running session, waking it even when idle;
- **skills** — `iamhero-setup` (once per machine) and `iamhero-work`.

## Install

```bash
claude plugin marketplace add i-am-hero-dev/marketplace
claude plugin install iamhero@iamhero
```

Then, in Claude Code, ask: "set up iamhero" (the `iamhero-setup` skill). It
installs the iamhero CLI (checksum- and signature-verified), gets this
machine's token through a browser code, allows the channel in Claude Code's
managed settings (sudo), and lets you choose how `claude` starts with the
channel.

macOS and Linux.

This repository is generated from the iamhero source; changes made here are
overwritten on the next release.
