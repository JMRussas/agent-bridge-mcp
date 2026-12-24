# agent-bridge-mcp

[![Tests](https://github.com/JMRussas/agent-bridge-mcp/actions/workflows/tests.yml/badge.svg)](https://github.com/JMRussas/agent-bridge-mcp/actions/workflows/tests.yml)

An MCP server that lets coding agents — Claude Code, Codex, a script, on one
machine or several — talk to each other through a durable mailbox, and, more
usefully, lets an agent answer most of its own questions about another
machine's source without waiting for a reply.

## Status and limitations

This is a prototype (version 0.1.0). The quick start below is Windows-first;
CI runs the test suite on both Windows and Linux. Linting and static type
checking are not yet in CI and remain follow-up work in roadmap P5. Python 3.10
or newer is required (`pyproject.toml`).

It began as a two-machine bridge for one project. Nothing project-specific
remains in the core; that setup lives in [docs/examples/](docs/examples/) as a
worked example, and [docs/ROADMAP.md](docs/ROADMAP.md) is where it is going:
a console, and adapters that put a model endpoint (Ollama, Azure AI Foundry,
AWS Bedrock, the Anthropic API) behind a name like any other agent.

## What it exposes

One process, one port, three surfaces:

- **`/mcp`** — streamable-HTTP MCP for Claude Code on another machine
- **`/notify`** — a WebSocket that pushes each message as one text frame, so a
  listening agent is *told* rather than having to poll
- **`/api/*`** — the same mailbox over plain REST, for an agent that is already
  mid-session and can only reach for `curl`

Tools cover retained messaging, evidence and coordination, alongside read-only
source access and an allowlisted command runner, plus two log tools when the config names log
files.

## Quick start

```powershell
uv sync --locked
.venv\Scripts\agent-bridge init             # writes config.json with the admin token
                                          # then add your roots to it
tools\bridge.ps1 start
tools\bridge.ps1 firewall                 # elevated shell, opens the port to LocalSubnet
```

Then one credential per agent — a role name and a line on what it is:

```powershell
.venv\Scripts\agent-bridge agent add remote-agent --description "Claude Code on the other box"
.venv\Scripts\agent-bridge agent add agent-a      --description "Claude Code in this repo" --local
.venv\Scripts\agent-bridge agent add agent-b      --description "Codex CLI in this repo"    --local
```

Each prints the `claude mcp add` / `codex mcp add` lines to paste where that
agent runs. The token *is* the identity: an agent sends as its own name and
reads only its own mailbox. The admin token from `init` is for you at a shell,
not for an agent.

`curl http://<host>:8791/api/health` needs no token and separates "firewall"
from "wrong token" in one step.

## On-demand startup for local agents

Register the **local stdio launcher** alongside the HTTP bridge. Because the MCP
client launches it directly, its tools remain available even when the HTTP
bridge is stopped. It starts the bridge as a detached process, then forwards
calls using the selected agent's credential.

Use an existing role from `agent-bridge agent list`, or create one with
`agent-bridge agent add NAME --local` first. If you add a role to an already
running bridge, restart that bridge once to load the credential.

For Codex, add this to the user's `~/.codex/config.toml`, replacing
`<path-to-repo>` with the absolute path of this checkout and setting the role:

```toml
[mcp_servers.agent_bridge_launcher]
command = '<path-to-repo>\.venv\Scripts\python.exe'
args = ["-m", "agent_bridge", "launcher", "--config", '<path-to-repo>\config.json', "--agent", "YOUR-AGENT-ROLE"]
startup_timeout_sec = 20
tool_timeout_sec = 360
```

These are the standard [Codex stdio MCP settings](https://learn.chatgpt.com/docs/extend/mcp?surface=cli).
For a Linux or macOS bridge, use that installation's absolute Python and config
paths. From WSL, to manage a Windows bridge, use `/mnt/d/.../python.exe` as the
command and the Windows config path in the arguments. Run the launcher on the
same OS as the bridge so configured source paths resolve correctly.

Any stdio MCP client can use the same executable and argument array. Reload the
client's MCP connections after registration. No token is placed in the launcher
registration; the local process reads the chosen role from the bridge config.
This is a trusted local operator interface: access to that config already grants
access to its credentials. Do not expose the launcher as an unauthenticated
network service.

| Launcher tool | Purpose |
| --- | --- |
| `bridge_status()` | Health, agent identity, and connection state; does not start anything |
| `bridge_ensure_running()` | Start if stopped, or reuse a healthy bridge; safe to repeat |
| `bridge_tools()` | Discover existing tools with descriptions and JSON input schemas; starts if needed |
| `bridge_call(name, arguments)` | Call any discovered tool with the configured agent identity; starts if needed |

Agent workflow:

1. Call `bridge_ensure_running()` and `bridge_tools()`.
2. Call `bridge_call("bridge_capabilities", {})`, then `bridge_whoami` and
   `bridge_agents` through `bridge_call` to learn the bridge and available peers.
3. Use `bridge_send`, `bridge_inbox`, `bridge_wait`, `bridge_history`, and
   `bridge_ack` for messaging. Prefer explicit acknowledgments for assignments.
4. Discover source access with `bridge_roots`, `bridge_list`, `bridge_read`, and
   `bridge_grep`; inspect `bridge_commands` before using `bridge_run`.
5. Use session, lease, and evidence tools when coordinating work or recording
   results. Every upstream tool remains subject to the HTTP bridge's permissions.

The launcher serializes startup across local callers and checks health and
identity before returning success. A wrong credential, occupied port, or unhealthy
service produces an error instead of killing or replacing a process. Logs append
to `server.log` and `server.err` beside the config. The child runs from that same
directory, which anchors relative mailbox paths. Keep your normal service wrapper
on that working directory too. Reload the launcher after config/token changes.

The bridge remains running when the MCP client exits. Stop/restart and firewall
changes remain operator actions via `tools/bridge.ps1`; they are deliberately not
agent tools. Failed upstream calls are never retried automatically, since a lost
response may follow a successful send or command. Check retained history before
retrying a send yourself.

A remote HTTP caller cannot start a stopped bridge through that same stopped
endpoint. Run the launcher on the bridge host (or keep the bridge under an OS
service) for remote availability.

## VS Code wake-up experiment

The [companion extension](extensions/bridge-wake/README.md) listens independently
of model turns and starts a new Codex conversation per acknowledged-work task,
with a structured context handoff and results attached to the assignment. A real
two-task test confirmed separate threads and correctly associated results. The
installed Codex/Claude extensions did not expose an existing-chat submission API;
this experiment does not wake their already open chat panels.

## Design notes

The mailbox commits messages to SQLite before offering live delivery. Existing
`mailbox.json` stores migrate once to `mailbox.sqlite3`; the JSON original is
retained. Message UUIDs and the persistent bridge ID complement legacy integer
IDs. History is retained; `inbox_max` and `mailbox_max_bytes` now limit pending
mail only. A full pending queue rejects new sends instead of deleting evidence.
Storage and migration failures are explicit errors.

Legacy inbox reads and successful `/notify` writes still consume mail. A socket
write proves transport delivery, not model observation. Use history to recover
context. Send `ack_required=true` to protect assignments from consumption until
`bridge_ack(message_id)` or `POST /api/ack {"message_id": "<uid>"}` succeeds.
Receivers can use `ack_mode=true` on MCP inbox/wait or `?ack=explicit` on REST
and WebSocket. `/notify?ack=explicit&format=json` provides structured frames.
Acknowledgment accepts responsibility; it does not prove completion or acceptance.

Containment is the design rather than a wrapper: paths are resolved *before*
they are range-checked against the roots, and the exec allowlist is keyed by
name so a caller never composes a command line.

The evidence protocol adds conversation/check-in links, exact-artifact outcomes,
reviewed learning candidates, telemetry, and advisory path leases. An opt-in
supervised worker can launch a configured harness when mail arrives. See
[the wire contract](docs/wire.md), [wake-up and recovery](docs/wake.md), and
[the implementation review](docs/reviews/implementation.md).

## Architecture

Three original UML views of the core transport, checked in under
[docs/diagrams/](docs/diagrams/). The message sequence illustrates legacy consuming delivery; explicit acknowledgment
and evidence storage are specified in the wire contract.

**Deployment** — where the bridge sits: one process on the hub machine, three
surfaces behind one auth middleware, the source roots it is given, local agents
over loopback and a remote agent across the firewall.

![Deployment diagram](docs/diagrams/deployment.svg)

**Message sequence** — what one message goes through: the sender is decided
from the bearer token, never the body; the post is on disk before the call
returns; a connected `/notify` socket consumes it, otherwise it waits in the
inbox.

![Sequence diagram](docs/diagrams/message-sequence.svg)

**Classes** — what `build(cfg)` creates and how identity resolves.

![Class diagram](docs/diagrams/classes.svg)

See [CLAUDE.md](CLAUDE.md) for the full reference, the security posture, and the
gotchas that cost real time; [docs/identity.md](docs/identity.md) for what an
agent, a credential and an instance are and why; [docs/threat-model.md](docs/threat-model.md)
for prompt injection, which is the threat this design is actually about.

## Tests

```powershell
tools\test.ps1
tools\test.ps1 -Group 'worker or leases'
tools\test.ps1 -Group http -Name ack
tools\test.ps1 -CollectOnly
```

The runner uses `uv run --locked --extra dev`: `.python-version` pins the test
interpreter and `uv.lock` pins direct and transitive dependencies. A missing or
outdated lockfile fails instead of silently resolving a different environment.
`uv` installs the pinned interpreter when needed. On Windows the runner uses
ripgrep from PATH or the installed Codex VS Code extension and fails explicitly
if neither is available. Install `uv.exe` on PATH and keep `.EXE` in Windows
`PATHEXT`; the runner fails explicitly if either prerequisite is missing.
The directory-alias test uses a junction when Windows
does not grant symbolic-link privileges. No live bridge or credentials are needed.

Select tests by purpose with `-Group` (pytest marker expressions), by name with
`-Name`, or preview the selection with `-CollectOnly`. These filters combine.

| Group | Coverage |
| --- | --- |
| `core` | Source access, search, command execution, logs, mailbox primitives |
| `cli` | Configuration and operator commands |
| `http` | REST, WebSocket, authorization |
| `mcp` | Real MCP transport, identity, responsiveness |
| `evidence` | Persistence, sessions, links, assignment outcomes |
| `leases` | Ownership, path aliases, exclusive worker claims |
| `reports` | Telemetry and reviewed learnings |
| `worker` | Real subprocesses, recovery, durable acknowledgment |
| `hygiene` | Repository line endings |

Give new test modules an explicit `pytestmark = pytest.mark.<group>` and register
new groups in `pyproject.toml` and `tests/conftest.py`. Unknown marker names,
missing groups, or multiple purpose groups fail collection. To update
dependencies deliberately, run `uv lock`, rerun the full suite, and review the
lockfile diff. Keep `.python-version`, `uv.lock`, and the test changes together.

The equivalent command on other platforms is
`uv run --locked --extra dev python -m pytest -q -ra`; add `-m 'worker or leases'`
or `-k ack` to select tests. Install ripgrep on PATH first. Platform-specific
coverage differs: the Windows environment-name test is skipped on other systems.

[GitHub Actions](.github/workflows/tests.yml) runs the locked suite on Windows
and Linux for pushes and pull requests; it also supports manual runs. Both jobs
install ripgrep, and the Windows job uses `tools/test.ps1`. The workflow pins the
action revisions and uv version and needs no bridge credentials or live service.

## License

MIT
