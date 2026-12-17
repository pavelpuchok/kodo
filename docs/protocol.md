# Kodo protocol

This document describes the behaviour behind the gRPC contracts in
[`proto/kodo/v1`](../proto/kodo/v1): who sends what, in which order, and what each
side guarantees. The message definitions themselves live in the `.proto` files.

## Streams at a glance

Every connection is dialled towards `kodod`. A host keeps one long-lived control
stream; terminal streams are opened on demand.

```mermaid
flowchart LR
    subgraph Client
        C[Android / Linux app]
    end
    subgraph Server
        D[kodod]
    end
    subgraph Host
        A[kodo-agent]
        S[session supervisor + PTY]
    end

    C -- "ClientService.Watch (server stream)" --> D
    C -- "ClientService unary commands" --> D
    C -- "ClientService.Attach (bidi)" --> D
    A -- "AgentService.Connect (bidi, one per host)" --> D
    A -- "AgentService.Terminal (bidi, one per attach)" --> D
    A --- S
```

| Stream | Opened by | Lifetime | Carries |
| --- | --- | --- | --- |
| `AgentService.Connect` | agent | while the host is online | agent → kodod: `AgentReport` (`Hello`, `FullState`, `SessionUpdate`, `CommandResult`); kodod → agent: `AgentCommand` |
| `AgentService.Terminal` | agent, on `OpenTerminal` | one client attach | agent → kodod: `TerminalOutput` (opened, PTY bytes, closed); kodod → agent: `TerminalInput` (input, resize) |
| `ClientService.Watch` | client | while the client runs | snapshot, then state changes |
| `ClientService.Attach` | client | one terminal view | PTY bytes, input, resize, close |

## Agent link

### Handshake and resync

```mermaid
sequenceDiagram
    participant A as kodo-agent
    participant D as kodod

    A->>D: Connect (Authorization: Bearer <host token>)
    A->>D: Hello{protocol_version, agent_version}
    Note over D: host name comes from the token.<br/>protocol_version mismatch → FAILED_PRECONDITION, stream closed
    D-->>D: host online
    A->>D: FullState{projects, sessions}
    Note over D: reconcile, then resend pending commands
    D->>A: commands still waiting for a result (same request_id)
    loop while connected
        A->>D: SessionUpdate{session}
        D->>A: AgentCommand{request_id, command}
        A->>D: CommandResult{request_id, outcome}
    end
```

- **Protocol version.** `Hello.protocol_version` is the version of this contract.
  `kodod` accepts only the version it implements and closes the stream with
  `FAILED_PRECONDITION` otherwise. The current version is `1`.
- **No buffering.** While `kodod` is unreachable the agent keeps its sessions
  running but sends nothing. `FullState` is always the first message after `Hello`
  and carries the current state; `SessionUpdate`s follow only for changes made after
  it. A transition that happened and was superseded while the link was down is not
  reported.
- **Reconcile.** `FullState` is the complete truth about the host:
  - its projects replace the mirrored projects of this host (removed ones produce
    `ProjectRemoved` for clients);
  - each session is applied by the [revision rule](#session-runs-and-revisions);
  - a session `kodod` has as `RUNNING` but the agent does not report is marked
    `EXITED` with no termination info.
- **Presence.** A host is online from an accepted `Hello` until the stream ends.
  gRPC keepalive detects dead connections. If the agent does not reconnect within a
  grace period, `kodod` raises a `HOST_OFFLINE` notification.

### Commands

`kodod` sends a command as `AgentCommand{request_id, command}`; the agent answers
with exactly one `CommandResult` carrying the same `request_id`.

| Command | Idempotency key | Effect | Success payload |
| --- | --- | --- | --- |
| `CreateWorktree` | `task_id` | create branch and worktree, run the project's setup script | `WorktreeCreated{branch, worktree_path}` |
| `RemoveWorktree` | `task_id` | `git worktree remove` (no force); the branch is kept | — |
| `StartAgentSession` | `session_id` | launch the AI agent CLI with a new context in the task worktree | `Session` |
| `ResumeAgentSession` | `session_id` | relaunch the AI agent CLI on an existing context | `Session` |
| `StopAgentSession` | `session_id` | terminate the session process | — |
| `OpenTerminal` | `attach_id` | open an `AgentService.Terminal` stream for the session | — |

- **Idempotency.** Every command is idempotent by its key. Repeating it after it has
  already taken effect returns success with the current result: the existing
  worktree, the already running session, an already stopped session, an already
  removed worktree.
- **Paths are agent-owned.** The agent derives a task's worktree path from
  `(project_id, task_id)` and the project's `worktree_root`. `kodod` never sends a
  path; `Task.worktree_path` is for display only.
- **Delivery.** `kodod` keeps a command pending until its result arrives. If the
  link drops, pending commands are resent with the same `request_id` after the next
  `FullState`; idempotency makes this safe. A command pending for longer than a
  timeout is dropped and its client RPC fails with `DEADLINE_EXCEEDED`. Its effect
  may still happen later and is then visible through `Watch`.

### Session runs and revisions

A **session** is an AI agent context (`Session.id`, chosen by `kodod`). A **run** is
one process attached to it. Starting a session begins run `1`; every resume
increments `Session.run`.

`Session.revision` orders updates. The agent owns it, persists it, and increases it
on every change of the session, across runs and agent restarts. `kodod` applies a
`Session` from `SessionUpdate`, `FullState` or `CommandSucceeded` only if its
`revision` is greater than the stored one, and drops it otherwise. This keeps a late
update from a previous run, or a message from an already broken connection that
`kodod` processes after the new `FullState`, from overwriting newer state.

`Session.termination` is set when `state` is `EXITED` and the exit is known:
`exit_code` for a normal exit, `exit_signal` (e.g. `SIGKILL`) for a process killed
by a signal.

## Client API

### Watch

The first message is always a `Snapshot`. The client replaces its whole cache with
it. Every following message is either an upsert (`*_updated`, the full current
object) or a removal (`host_removed`, `project_removed`), applied in order. On
reconnect the client receives a fresh `Snapshot`. Tasks and sessions are never
removed.

### Commands

| RPC | Preconditions | Result |
| --- | --- | --- |
| `CreateTask` | host online, project exists | task and its first session started with the task prompt |
| `StartSession` | task `IN_PROGRESS`, no running session in it | new session with a new context; empty `prompt` starts it without an initial prompt |
| `ResumeSession` | session `EXITED`, task `IN_PROGRESS`, no running session in it | the same session, next run |
| `StopSession` | — | session stops; the state change arrives through `Watch` |
| `MarkTaskDone` | task `IN_PROGRESS`, worktree clean | running session stopped, worktree removed, task `DONE` |
| `ListNotifications` | — | notifications, newest first, paginated |
| `MarkNotificationsRead` | — | `read_at` set; the change arrives through `Watch` |

Errors use gRPC status codes:

| Code | When |
| --- | --- |
| `NOT_FOUND` | unknown host, project, task, session or notification |
| `FAILED_PRECONDITION` | a precondition above is not met, or the agent reported `CommandFailed` |
| `UNAVAILABLE` | the host is offline when the RPC is called |
| `DEADLINE_EXCEEDED` | the agent did not answer in time (see [delivery](#commands)) |

### Create a task

```mermaid
sequenceDiagram
    participant C as Client
    participant D as kodod
    participant A as kodo-agent

    C->>D: CreateTask{host_name, project_id, title, prompt}
    D->>A: CreateWorktree{project_id, task_id, task_title}
    A-->>D: CommandResult{WorktreeCreated{branch, worktree_path}}
    D-->>D: store task (IN_PROGRESS)
    D-->>C: Watch: task_updated
    D->>A: StartAgentSession{session_id, task_id, project_id, prompt}
    A-->>D: CommandResult{Session{run: 1, RUNNING}}
    D-->>C: CreateTaskResponse{task, session}
    D-->>C: Watch: session_updated
    Note over A: hooks report activity
    A->>D: SessionUpdate{WORKING}
    D-->>C: Watch: session_updated
```

`CreateTask` returns only after the worktree is created, the project's setup
script has finished and the session has started, so a slow setup script makes the
RPC slow. A task is stored only after its worktree exists. If starting the first session
fails, the task stays and the RPC returns the error; the client can retry with
`StartSession`.

### Finish a task

```mermaid
sequenceDiagram
    participant C as Client
    participant D as kodod
    participant A as kodo-agent

    C->>D: MarkTaskDone{task_id}
    opt a session of the task is running
        D->>A: StopAgentSession{session_id}
        A-->>D: CommandResult{succeeded}
    end
    D->>A: RemoveWorktree{project_id, task_id}
    alt worktree clean
        A-->>D: CommandResult{succeeded}
        D-->>D: task DONE
        D-->>C: MarkTaskDoneResponse{task}
    else uncommitted changes
        A-->>D: CommandResult{failed}
        D-->>C: FAILED_PRECONDITION, task stays IN_PROGRESS
    end
```

## Terminal attach

`kodod` relays bytes and never interprets them.

```mermaid
sequenceDiagram
    participant C as Client
    participant D as kodod
    participant A as kodo-agent
    participant S as supervisor

    C->>D: Attach: AttachStart{session_id, size}
    alt session not running
        D-->>C: TerminalClosed{SESSION_EXITED}
    else running
        D->>A: OpenTerminal{attach_id, session_id, size}
        A->>S: connect to session socket
        A->>D: Terminal: TerminalOpened{attach_id}
        A-->>D: CommandResult{succeeded}
        S-->>A: scrollback, then live output
        A-->>D: Terminal: output
        D-->>C: Attach: output
        C->>D: Attach: input / resize
        D->>A: Terminal: input / resize
        A->>S: input / resize
    end
```

Closing:

- the session process exits → the agent sends `TerminalClosed{SESSION_EXITED}`,
  `kodod` forwards it and ends both streams;
- the agent link drops → `kodod` sends `TerminalClosed{AGENT_UNAVAILABLE}`; the
  client may attach again once the host is back;
- the client ends `Attach` → `kodod` ends the matching `Terminal` stream; the
  session keeps running.

Several clients may attach to one session; each gets its own `Terminal` stream. The
last resize wins.

## Notifications

`kodod` raises notifications from applied state changes, stores them and publishes
them through `Watch` as `notification_updated`. A change is the difference between
the stored session and the applied one, whether it comes from a `SessionUpdate` or
from `FullState` after a reconnect: a session stored as `WORKING` and reported as
`IDLE` in `FullState` raises `TURN_FINISHED`.

| Kind | Trigger |
| --- | --- |
| `WAITING_INPUT` | session activity becomes `WAITING_INPUT` |
| `TURN_FINISHED` | session activity goes from `WORKING` to `IDLE` |
| `SESSION_EXITED` | session becomes `EXITED` with exit code `0` |
| `SESSION_FAILED` | session becomes `EXITED` with a non-zero exit code or a signal |
| `HOST_OFFLINE` | host did not reconnect within the grace period |

A notification is unread until `MarkNotificationsRead` sets its `read_at`; the
updated notification is published to every client.
