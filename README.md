# Kodo

Kodo is an orchestrator for CLI AI coding agents (Claude Code first, others later).
It has no AI of its own: it runs existing agent CLIs inside git worktrees on remote
hosts, watches what they are doing, and lets you follow and drive them from Android
and Linux clients.

Kodo consists of three components:

- **`kodod`** — the daemon. Runs on a dedicated server and is the hub between clients and hosts.
- **`kodo-agent`** — runs on every host where AI agents work. Launches and monitors sessions locally.
- **Clients** — Android and Linux apps built from one codebase.

## Architecture

```
 Android client ──┐                            ┌── kodo-agent (host A)
                  │  gRPC/TLS       gRPC/TLS   │     └─ launcher (local / ssh / script)
                  ├──────────► kodod ◄─────────┤          └─ claude in a worktree (PTY)
                  │                            │
 Linux client  ───┘                            └── kodo-agent (host B, via SSH tunnel)
                                                     └─ ...
```

Every connection is initiated **towards `kodod`**: clients dial in, and agents dial
out from their hosts. Hosts need no open ports and may sit behind NAT. Clients never
talk to agents directly.

## Domain model

These are the concepts a user operates on in a client.

| Concept | Meaning | Source of truth |
| --- | --- | --- |
| **Host** | A machine running `kodo-agent`. Has a name, online/offline presence, agent version, last-seen time. | `kodod` (registry); presence comes from the agent's connection. |
| **Project** | A directory on a specific host together with its settings: base branch, worktree root, launcher, AI agent adapter, environment, setup script. | `kodo-agent` (host-local config); mirrored to `kodod`. |
| **Task** | A unit of work: title, prompt, branch, worktree. Gets its own AI agent session. | `kodod`. |
| **Task status** | `in-progress` or `done`. | `kodod`. |
| **Session** | An AI agent context (a UUID chosen by kodo) and, while it runs, the process/PTY attached to it. Runtime state: `running` / `exited`. Activity: `working` / `waiting-input` / `idle` / `failed`. | `kodo-agent` (runtime state); mirrored to `kodod`. |

Relations: a host has many projects, a project has many tasks, a task has many
sessions over its lifetime, and at most one of them is running at a time.

Task, process and AI-agent session are **separate identities** with separate
lifetimes: a process can die and a terminal can close while the task and its AI
context remain and can be resumed.

## Requirements

**R1. Multiple projects.** Kodo manages any number of projects spread across any
number of hosts. A client shows all of them in one place.

**R2. Flexible launch.** How and where a session runs is defined by a pluggable
*launcher* configured per project:

- `local` — run directly on the host;
- `ssh` — run on another machine via `ssh user@host`;
- `script` — run through a user-provided wrapper script (e.g. one that sandboxes the
  agent with bubblewrap).

Every command `kodo-agent` executes for a project (git, the AI agent CLI, setup
scripts) goes through the project's launcher. A launcher must make the agent's hook
socket reachable inside its environment (e.g. `ssh -R` unix-socket forwarding,
a bind mount for bubblewrap), otherwise session status cannot be tracked.

**R3. Clients for Android and Linux** from a single codebase.

**R4. Separation of daemon and agents.** `kodod` runs on a separate server and is
only the hub between clients and agents. `kodo-agent` runs on each host and launches
and monitors sessions locally. The agent↔daemon link works either directly over TLS
or through an SSH tunnel.

**R5. Technology.** `kodod` and `kodo-agent` are written in Go. Clients are written
in Kotlin with Compose Multiplatform (Android + JVM desktop).

**R6. Worktrees only.** All work happens in git worktrees: one worktree and one
branch per task. Kodo never runs an agent in the project's main checkout.

**R7. Client vocabulary.** Clients operate on host, project, task, task status and
session exactly as defined in the [domain model](#domain-model).

**R8. Notifications.** Clients display notifications produced by `kodod`:

- in-app / system notifications from the live event stream while the client runs;
- push notifications on Android when the app is not running (UnifiedPush via a
  self-hosted ntfy; FCM optional);
- freedesktop (D-Bus) notifications on Linux while the client runs.

Notification triggers: a session is waiting for input or permission, an agent
finished its turn, a session exited or failed, a host went offline.

### Non-functional requirements

- **N1.** Sessions survive client disconnects, `kodod` outages and `kodo-agent`
  restarts. A PTY is owned by a per-session supervisor process; the agent re-attaches
  to it after a restart.
- **N2.** After any reconnect, `kodo-agent` sends its full state and `kodod`
  reconciles it with what it has stored.
- **N3.** Kodo never overwrites the user's AI agent settings. Hooks are merged into
  existing settings, and user entries are preserved.
- **N4.** Terminal output is never parsed to determine status. Status comes from the
  AI agent's hooks, with its transcript (JSONL) as a fallback.

## Responsibility boundaries

Each responsibility belongs to exactly one component.

### `kodod` — daemon

**Does:**

- Authenticates and authorises agents and clients.
- Keeps the host registry and tracks host presence.
- Stores tasks and task status, mirrored projects and sessions, and notification
  history (SQLite).
- Routes client commands to the right agent.
- Fans out agent events to all connected clients.
- Relays PTY byte streams between agents and clients without interpreting them.
- Generates notifications from events and delivers them (event stream + push).

**Does not:**

- Execute processes or touch git or the filesystem of any host.
- Parse terminal output.
- Know anything specific to a particular AI agent CLI.

### `kodo-agent` — host agent

**Does:**

- Maintains the outbound connection to `kodod`, reconnects, and resyncs its full state.
- Owns the host-local project configuration.
- Manages the git worktree lifecycle: creates a worktree and branch when a task
  starts, removes them on cleanup.
- Manages the session lifecycle through the project's launcher and AI agent adapter:
  launch, resume, stop.
- Owns session PTYs (via per-session supervisors): keeps a scrollback ring buffer,
  accepts input and resize.
- Detects session activity: installs AI agent hooks (`SessionStart`,
  `UserPromptSubmit`, `Notification`, `Stop`, `SessionEnd`) that call
  `kodo-agent hook`, which reports to the agent over a local unix socket; reads the
  JSONL transcript as a fallback; normalises everything to kodo session statuses.
- Keeps working while `kodod` is unreachable and sends its full state when it reconnects.

**Does not:**

- Talk to clients directly.
- Decide task status.
- Send notifications.
- Manage the AI agent CLI's login or credentials.

### Clients — Android and Linux

**Does:**

- Connect to `kodod` only.
- Browse hosts, projects, tasks and sessions with their statuses.
- Create a task, mark it done; start, resume and stop sessions.
- Attach to a session terminal: render the PTY stream, send input, report resize.
- Show notifications and register a push endpoint with `kodod`.

**Does not:**

- Connect to agents.
- Hold authoritative state (a local cache is for display only).
- Contain any AI agent specific logic.

## Protocols and storage

- **Client ↔ `kodod`** and **`kodo-agent` ↔ `kodod`**: gRPC with bidirectional
  streams (Go on the server side, grpc-kotlin in clients).
- **Protobuf definitions** live in `proto/` and are shared by all components. Their
  behaviour (handshake, commands, ordering, flows) is described in
  [docs/protocol.md](docs/protocol.md).
- **Hook → `kodo-agent`**: JSON over a local unix socket.
- **`kodod` storage**: SQLite.
- **`kodo-agent` storage**: a local config file (projects) and a state file (sessions).

## AI agent adapters

Each AI agent CLI is supported through an adapter with a common interface:
launch, resume, stop, install hooks, read status from the transcript.

Claude Code is the first adapter:

- kodo chooses the session UUID itself and passes it via `claude --session-id <uuid>`,
  so the transcript path is known in advance;
- a dead session is resumed in the same worktree with `claude --resume <uuid>`;
- hooks are written to `.claude/settings.local.json` in the worktree.

Further adapters (e.g. Codex) are added without changes to `kodod` or clients.

## Planned repository layout

```
cmd/kodod/         daemon entry point
cmd/kodo-agent/    host agent entry point
proto/             protobuf / gRPC definitions
pb/                Go code generated from proto/
auth/              authentication shared by daemon and agent
daemon/            kodod packages
agent/             kodo-agent packages
client/            Compose Multiplatform project (Android + desktop)
```

## Development

The toolchain is pinned with [devbox](https://www.jetify.com/devbox). Run every
command through it:

```
devbox run build   # build kodod and kodo-agent into bin/
devbox run test    # go test ./...
devbox run lint    # buf lint, go vet, govulncheck, mermaid diagrams in docs/
devbox run gen     # generate Go code from proto/ with buf
```

## Out of scope (for now)

- Calling LLMs directly — kodo only runs existing agent CLIs.
- Windows hosts.
- Managing AI agent CLI login.
- Pull request and CI automation.
- Multiple users / tenancy.
