---
name: iamhero-setup
description: Set up iamhero on this machine, connect an agent to the iamhero MCP, or repair a setup — install the iamhero CLI and its background runner, get the machine's token and runner pairing by one browser code, let the runner deliver the owner's messages into Claude Code, Codex and Pi sessions, turn on plugin auto-update, and add the iamhero MCP to other clients (Codex, Cursor, Gemini CLI) by OAuth. The old iamhero channel is set up only when the user asks for it. Safe to run again: it checks every step and fixes only what is missing or broken. Use when the user says "set up iamhero", "iamhero setup", "connect this machine to iamhero", "add iamhero to codex / cursor / another agent", "install the iamhero MCP", "connect iamhero MCP", "iamhero login", "fix iamhero", "iamhero doesn't update / messages don't arrive", after installing the iamhero plugin, or when the iamhero MCP/hook/channel reports a missing token or binary.
---

# iamhero setup (and repair)

Walk the user through the steps below in order. Check each step's current
state first and skip what is already done. Running it again on a machine
that is already set up is the repair path: every check runs, only broken or
missing steps are redone, and at the end tell the user which steps were
already fine and which were fixed. Never print or echo the token.
The plugin's files are in `${CLAUDE_PLUGIN_ROOT}`.

## 1. The CLI

```bash
"${CLAUDE_PLUGIN_ROOT}/scripts/iamhero-run" --update-now && ~/.local/bin/iamhero runner version
```

It downloads the current release from iamhero.dev into `~/.local/bin/iamhero`,
checks its sha256 against the hub and, on macOS, the iamhero Developer ID
signature. A failed check installs nothing: report the message, don't retry
around it. macOS and Linux only.

## 2. Token and runner (one browser code)

Check: `~/.local/bin/iamhero doctor`. Skip this step when it shows
`ok paired` and `~/.config/iamhero/hook-token` exists and is non-empty.

The login waits for the user to approve a code in the browser, so the user
runs it themselves. Ask them to type in the Claude Code prompt:

```
! ~/.local/bin/iamhero login
```

It prints a code and a link; they open the link (logged in to iamhero),
check the code and approve. The same approval gives the hook token (saved
with mode 0600) and, on a machine that is not a runner yet, pairs it as a
runner. If it says "Not paired as a runner: …" (plan limit), tell the user;
the hook token still works.

Then install the background runner (`iamhero serve` under launchd on macOS,
a systemd user service on Linux) and check it:

```bash
~/.local/bin/iamhero install && ~/.local/bin/iamhero doctor
```

`doctor` must show `ok session relay`: the runner is what brings the
owner's messages into the sessions on this machine.

## 3. Let the runner's messages in

Claude Code treats a message from the runner like one from another local
session. A session started with `--dangerously-skip-permissions` holds such
messages ("Held peer message") until the user approves each one, unless
Claude Code's setting "Messages from your other sessions" is accept
(`crossSessionInbound: "accept"`). It lets any local session write into the
user's sessions without asking, so it is the user's call: explain that, and
if they want it, they set it themselves in `/config` → Messaging. Never
change it for them. Sessions without bypass mode do not need it.

## 4. Plugin auto-update

Claude Code updates only official marketplaces on its own; for third-party
ones like iamhero auto-update is off by default, so the plugin would stay on
the version it was installed with. Check:

```bash
python3 -I -c 'import json,os,sys;d=json.load(open(os.path.expanduser("~/.claude/plugins/known_marketplaces.json")));sys.exit(0 if d.get("iamhero",{}).get("autoUpdate") else 1)'
```

Exit 0 means done. Otherwise ask the user to turn it on in the Claude Code
prompt: `/plugin` → Marketplaces → iamhero → Enable auto-update. (Setting
`"autoUpdate": true` on the `iamhero` entry of that file does the same.)
From then on each start of Claude Code fetches a new plugin version; a
running session picks it up after `/reload-plugins` or a restart.

## 5. How claude starts

No flags are needed for iamhero: any `claude` session on the machine gets the
owner's messages through the runner. If the user's rc file (`~/.zshrc`,
`~/.bashrc`) has an old alias with `IAMHERO_CHANNEL=…` or
`--channels plugin:iamhero@iamhero`, offer to comment it out (keep it for
rollback) and add the same alias without those parts, e.g.
`alias claude='command claude'`. Change the file only after they agree.

## 5b. Codex and Pi (only if the user uses them; ask first)

The background runner (`iamhero serve`, step 1) also carries the owner's
messages to Codex and Pi sessions on this machine. Each is off until the
user agrees:
- Codex CLI 0.178+ (`codex --version`): `~/.local/bin/iamhero codex on`.
  Every thread open in a Codex TUI then shows on the Sessions page; a
  message starts a turn there and the turn's final answer is the reply.
  Off again: `iamhero codex off`.
- Pi 1.10+ (`pi --version`): `~/.local/bin/iamhero pi install` writes
  `~/.pi/agent/extensions/iamhero.ts` (nothing else in Pi's folders is
  touched). Open Pi sessions pick it up after `/reload`. Off again:
  `iamhero pi uninstall`.
`~/.local/bin/iamhero doctor` shows both ("codex channel", "pi extension").
If the binary says the command is unknown, it is older than these: run
step 1 again to update it.

## Other MCP clients (Codex, Cursor, Gemini CLI, ...)

Use this when the user asks to add the iamhero MCP to an agent other than
Claude Code. The iamhero server (`https://iamhero.dev/mcp`) speaks OAuth 2.1
with dynamic client registration (S256, scope `tasks:write`; discovery at
`https://iamhero.dev/.well-known/oauth-authorization-server`). A client that
supports OAuth logs in by itself in the browser, and the user approves once.

**Which credential belongs where.** `~/.config/iamhero/hook-token` is for the
Claude Code hook (and the channel) only. An MCP client that supports OAuth
uses OAuth and never reads that file. Do not put a token in a client's config
file, in an environment variable such as `IAMHERO_TOKEN`, or in `~/.zshrc` /
`~/.bashrc`, and do not print or copy the token anywhere. Do not build a token
scheme from the plugin's `plugin.json` or `scripts/mcp-headers`: they are
Claude Code's own wiring.

**Codex** (`codex --version`; `codex mcp` needs a Codex with the `mcp` command):

```bash
codex mcp add iamhero --url https://iamhero.dev/mcp
```

The OAuth login opens in the browser; the user checks the page and approves.
Nothing else is written: no token in `~/.codex/config.toml`, no env var, nothing
in the shell rc. If the login did not run or was closed, run
`codex mcp login iamhero`. Check:

```bash
codex mcp list        # the iamhero row shows Auth: OAuth, Status: enabled
codex exec "call the iamhero list_tasks tool with view available and show the first 3 task keys" </dev/null
```

`codex exec` needs stdin closed (`</dev/null`), otherwise it waits for input.
The `Auth` column only says the server uses OAuth; the `list_tasks` call is the
proof that the login worked. `config.toml` must show only `url` for iamhero,
no `bearer_token_env_var`.

**Other clients** (Cursor, Gemini CLI, ...): the endpoint is
`https://iamhero.dev/mcp`, the auth is OAuth 2.1 with dynamic client
registration; add it as a remote (streamable HTTP) MCP server and let the client
run its own login. If a client cannot do OAuth, stop and ask the owner what to
use instead; never copy `hook-token` into that client's config.

Messages from the owner reach Codex sessions through the runner, not through
the MCP: see 5b.

## 6. Check

Ask the user to open a new terminal and start claude. Then:
- `/mcp` shows `iamhero` connected;
- the session appears on https://iamhero.dev/sessions;
- a message sent there from the Sessions page shows up in the session.

## The channel (only when the user asks for it)

The `iamhero-channel` MCP server is the older way to get messages and stays
as a fallback (for example if Claude Code changes its local messaging). The
plugin no longer starts it. When the user asks for it, write
`~/.config/iamhero/channel-mcp.json` (replace HOME with their home folder):

```json
{"mcpServers":{"iamhero-channel":{"command":"HOME/.local/bin/iamhero","args":["channel"],"env":{"IAMHERO_CHANNEL":"socket"}}}}
```

and start Claude with it, e.g. an alias the user agrees to:
`alias claudec='command claude --mcp-config ~/.config/iamhero/channel-mcp.json'`.
Messages then come through the channel's own socket (`iamhero-<pid>.sock`).
Off again: drop the flag (or delete the file). The runner can stay on: the
hub hands each message to one consumer only. `iamhero setup allowlist` (sudo) is only for the
`--channels` mode and is not needed for this socket mode.

## After setup

Nothing else is needed day to day: the plugin updates itself on start, and
the CLI updates itself through `iamhero-run`. Run this skill again when
something stops working (no messages from iamhero, MCP not connected, a
"missing token" error) or on a new machine.

If the old per-project hook (`scripts/claude-hook/iamhero-hook.sh` in a
project's `.claude/settings.json`) or an old user-level `iamhero` MCP server
in `~/.claude.json` exists, offer to remove it: the plugin now provides both,
and two copies would report every event twice.
