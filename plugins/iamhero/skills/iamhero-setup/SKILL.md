---
name: iamhero-setup
description: Set up iamhero on this machine once — install the iamhero CLI, get the machine's token by a browser code, allow the iamhero channel in Claude Code managed settings, and choose how claude starts with the channel. Use when the user says "set up iamhero", "iamhero setup", "connect this machine to iamhero", after installing the iamhero plugin, or when the iamhero MCP/hook/channel reports a missing token or binary.
---

# iamhero setup (once per machine)

Walk the user through the steps below in order. Check each step's current
state first and skip what is already done. Never print or echo the token.
The plugin's files are in `${CLAUDE_PLUGIN_ROOT}`.

## 1. The CLI

```bash
"${CLAUDE_PLUGIN_ROOT}/scripts/iamhero-run" --update-now && ~/.local/bin/iamhero runner version
```

It downloads the current release from iamhero.dev into `~/.local/bin/iamhero`,
checks its sha256 against the hub and, on macOS, the iamhero Developer ID
signature. A failed check installs nothing: report the message, don't retry
around it. macOS and Linux only.

## 2. Token

Skip if `~/.config/iamhero/hook-token` exists and is non-empty.

The login waits for the user to approve a code in the browser, so the user
runs it themselves. Ask them to type in the Claude Code prompt:

```
! ~/.local/bin/iamhero login
```

It prints a code and a link; they open the link (logged in to iamhero),
check the code and approve. The token is saved with mode 0600.

## 3. Allow the channel (needs sudo)

Claude Code only accepts the iamhero channel without a confirmation at every
start when it is on the managed-settings allowlist. The command adds it and
keeps everything else in the file (also the official channels).

Check first, exactly (do not judge the file by eye: an entry for another
marketplace, e.g. an old local one, does not count):

```bash
~/.local/bin/iamhero setup allowlist --check
```

Exit 0 means done; skip this step. Otherwise ask the user to run (it asks
for their password):

```
! sudo ~/.local/bin/iamhero setup allowlist
```

macOS: `/Library/Application Support/ClaudeCode/managed-settings.json`;
Linux: `/etc/claude-code/managed-settings.json`. To undo, remove the
`iamhero` entry from that file.

## 4. How claude starts with the channel

Messages from iamhero only reach a session started with the channel. Ask the
user which they want (use AskUserQuestion), show the exact line, and add it to
their shell rc file (`~/.zshrc` or `~/.bashrc`) only after they choose:

1. **Every `claude` gets the channel** (recommended):
   `alias claude='IAMHERO_CHANNEL=1 command claude --channels plugin:iamhero@iamhero'`
2. **A separate command**, plain `claude` stays as it is:
   `alias claudec='IAMHERO_CHANNEL=1 claude --channels plugin:iamhero@iamhero'`
3. **Nothing**: they start it by hand with the flag and `IAMHERO_CHANNEL=1`.

`IAMHERO_CHANNEL=1` tells the channel it was really loaded (without the flag
Claude Code would drop its messages, so it then stays silent). Do not add
`--dangerously-skip-permissions` unless the user asks for it.

**Channels switched off by the organisation.** If the session log or banner
says `channels not enabled by org policy`, the allowlist cannot help. Offer
the socket mode instead: the same alias without the flag,
`alias claude='IAMHERO_CHANNEL=socket command claude'`. Messages then arrive
as `<cross-session-message from-name="iamhero">` through the session's local
messaging socket. That protocol is not documented by Anthropic: the channel
checks the session's `peerProtocol` and stays silent on a version it does
not know (the messages wait on the hub).

## 5. Check

Ask the user to open a new terminal and start claude the chosen way. Then:
- no "development channels" confirmation, and the banner lists
  `plugin:iamhero@iamhero`;
- `/mcp` shows `iamhero` and `iamhero-channel` connected;
- the session appears on https://iamhero.dev/sessions marked "instant".

If the old per-project hook (`scripts/claude-hook/iamhero-hook.sh` in a
project's `.claude/settings.json`) or an old user-level `iamhero` MCP server
in `~/.claude.json` exists, offer to remove it: the plugin now provides both,
and two copies would report every event twice.
