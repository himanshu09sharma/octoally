# ANALYSIS — OctoAlly

> Static-only deep dive. Authorization: **static-only** (no install, no execution).
> Analyst workflow: `repo-deep-dive-analyst`. All structural claims cite file paths; all behavior claims are `[static]`.

## 1. Repos cloned

| Field | Value |
|---|---|
| URL | https://github.com/ai-genius-automations/octoally.git |
| Resolved via | site https://octoally.com/oss → GitHub org `ai-genius-automations` (web search confirmed repo; note the org also hosts a renamed mirror `openflow` — the live upstream is `octoally`) |
| Commit | `47ca9cb03a159a2d5722fa038ce9fcee1195be43` (shallow `--depth 1`) |
| License | Apache-2.0 **with Commons Clause** (`LICENSE`, first lines: "Apache License 2.0 with Commons Clause … 'Commons Clause' License Condition v1.0") — use/modify/embed allowed, **selling OctoAlly itself prohibited** |
| Size on disk | ~11 MB (incl. `.git`) |
| Stack | Node 20+; server = Fastify + tRPC + WebSocket + better-sqlite3 + node-pty (`server/package.json`); dashboard = React + Vite + TanStack Query + xterm.js (`dashboard/`); optional Electron desktop shell (`desktop-electron/`) |
| Latest release (site) | v1.0.87 per octoally.com/oss; `version.json` in repo |

## 2. Architecture map

Entry points: `cli.mjs` (npm wrapper for `npx octoally`), `bin/octoally` (installed CLI), `server/src/index.ts` (Fastify bootstrap), `dashboard/src/main.tsx` → `App.tsx`.

```
octoally/
├── cli.mjs                  npm wrapper: version check → downloads + runs
│                            scripts/install.sh from raw.githubusercontent.com,
│                            then proxies to ~/octoally/bin/octoally
├── bin/, scripts/           installed CLI (start/stop/status/update/logs,
│   └── install.sh           install-service); installer downloads a prebuilt
│        service/            release tarball; systemd/launchd service units
├── server/src/
│   ├── index.ts             Fastify app: cors, static dashboard, @fastify/websocket,
│   │                        tRPC plugin, route registration, startup recovery
│   │                        (killAllSessions, cleanupStaleRunningSessions,
│   │                        autoReconnectDetachedSessions, pending-session watchdog)
│   ├── config.ts            config + one-time ~/.openflow|~/.hivecommand → ~/.octoally
│   │                        migration; port 42010 default
│   ├── db/index.ts          better-sqlite3 (WAL): projects, sessions, events tables;
│   │                        per-project skip_permissions flag (db/index.ts:109)
│   ├── routes/              REST/WS endpoints:
│   │   ├── sessions.ts      session CRUD/launch
│   │   ├── terminal.ts      WS /api/terminal/:sessionId — live PTY output + input
│   │   ├── stream.ts        WS /stream — global event bus fan-out (subscribe → send)
│   │   ├── events.ts        event history queries
│   │   ├── git.ts           status/log/show/diff/stage/unstage/commit/push/pull/
│   │   │                    discard/branches/checkout/fetch, gh accounts, create-repo
│   │   ├── projects.ts, settings.ts, tasks.ts, agent.ts, hooks.ts, files.ts
│   ├── services/
│   │   ├── session-manager.ts  forks one pty-worker child process per session;
│   │   │                     restart-storm detection (3 starts/5 min → skip auto-resume),
│   │   │                     caps: MAX_ACTIVE_SESSIONS=30, RECONNECT_BATCH_SIZE=5,
│   │   │                     MAX_SESSION_RESUMES=3; appends --dangerously-skip-permissions
│   │   │                     when project flag set (session-manager.ts:890,958)
│   │   ├── pty-worker.ts    per-session child: node-pty + dedicated tmux server
│   │   │                    (-L socket), tmux new-session -d, pipe-pane → FIFO for
│   │   │                    output capture; builds launch commands
│   │   │                    (buildSessionCommand/buildAgentCommand, pty-worker.ts:265-310)
│   │   ├── session-state.ts xterm/headless + addon-serialize replay buffers per session
│   │   └── event-store.ts   SQLite events table + in-memory listener set (pub/sub)
│   ├── lib/                 virtual-terminal.ts, ansi.ts, jsonl-reader.ts
│   ├── trpc/                typed router for dashboard data calls
│   └── data/
│       ├── agents/          **36 bundled specialist agent .md files** (Claude Code
│       │                    subagent format: frontmatter name/description/tools/model)
│       ├── default-agents.ts installer: copies them to ~/.claude/agents/ on first run
│       │                    (marker file .octoally-installed; never overwrites existing)
│       └── statusline.sh    Claude Code statusline script
├── dashboard/src/
│   ├── App.tsx              project tabs, global mic/dictation, shortcuts
│   ├── components/
│   │   ├── ProjectDashboard.tsx  project cards + launch + skip-permissions toggle
│   │   ├── ActiveTerminals.tsx   **live session grid** (cols/rows in localStorage)
│   │   ├── SessionView.tsx, SessionLauncher.tsx, NewTaskForm.tsx
│   │   ├── Terminal.tsx     xterm.js client; WS per session with reconnect/replay
│   │   ├── GitPanel.tsx     staging/commit/history UI
│   │   ├── DiffComponents.tsx  unified-diff parser → UnifiedDiff / SplitDiff renderers
│   │   ├── FileExplorer.tsx, EventStream.tsx, HistoryViewer.tsx, AgentGuide.tsx
│   │   └── *Mic*/Model*Modals  Whisper STT (local model or cloud), voice commands
│   └── lib/                 websocket.ts (stream store), api.ts, trpc.ts, speech.ts,
│                            voice-commands.ts, shortcuts.ts, tauri.ts (desktop bridge)
├── desktop-electron/        Electron shell: tray, server lifecycle, native STT
└── docs/                    screenshots
```

## 3. Core flows

### 3.1 Launching a CLI agent session `[static]`
Dashboard `SessionLauncher`/`NewTaskForm` → REST `sessions.ts` → `session-manager.ts` validates caps, resolves the project's configured CLI command, appends ` --dangerously-skip-permissions` for Claude when the per-project `skip_permissions` DB flag is set (`server/src/services/session-manager.ts:890,958`; UI toggle at `dashboard/src/components/ProjectDashboard.tsx:1887`) → `fork()`s `pty-worker.js` as a separate child process (so blocking PTY/tmux work never starves the Fastify event loop — `pty-worker.ts:1-9`) → worker runs `tmux -L <server> new-session -d -s <sessionName>` with status bar off and 50 000-line history (`pty-worker.ts:141-158`), then attaches output capture via `tmux pipe-pane -O -t <name> 'cat > <fifo>'` (`pty-worker.ts:244`). Command construction: Claude → `claude --agent '<type>' '<task>'`; Codex (no `--agent` flag) → role folded into the prompt text plus `--no-alt-screen` to avoid tmux/xterm reflow corruption (`pty-worker.ts:265-310`). Parent↔worker IPC messages: spawn/reconnect/input/resize/kill/replay.

### 3.2 Live session grid + streaming `[static]`
Two WS channels: per-session `/api/terminal/:sessionId` (`server/src/routes/terminal.ts:21`) carries raw PTY output both ways (client `dashboard/src/components/Terminal.tsx` with xterm.js; reconnect triggers server-side replay from the xterm/headless serialize buffer in `session-state.ts`); global `/stream` (`server/src/routes/stream.ts`) fans out every `insertEvent` (tool calls, status changes — `server/src/services/event-store.ts`, SQLite-persisted + in-memory listener set) to the dashboard's stream store (`dashboard/src/lib/websocket.ts`). The grid (`ActiveTerminals.tsx`) renders one live `Terminal` per running session grouped by project, with column/row counts persisted to localStorage (`octoally-active-terminals-cols/rows`), click-to-expand, minimize, and per-CLI branded icons (`CliIcons.tsx`). Terminal output is sanitized worker-side: terminal-response and focus-reporting escape sequences are stripped so TUI agents can't corrupt sibling grid cells (`pty-worker.ts` TERMINAL_RESPONSE_RE / FOCUS_REPORT_RE).

### 3.3 The 36 specialist agents `[static]`
Shipped as plain Markdown files in `server/src/data/agents/` (exactly 36 `.md` files + a license attribution file `LICENSE-lst97-claude-code-sub-agents`); header comment in `server/src/data/default-agents.ts` states they are sourced from `lst97/claude-code-sub-agents` and `wshobson/agents` (both MIT). Format is the Claude Code subagent spec: YAML frontmatter (`name`, `description`, `tools:` whitelist, `model:` — e.g. code-reviewer pins `haiku`) + a role body. `installDefaultAgents()` copies them into `~/.claude/agents/` on first run, keyed by a `.octoally-installed` marker, and **skips files that already exist** to respect user modifications. Launch maps to Claude's native `--agent` flag, so the dashboard never re-implements agent semantics — it delegates to the CLI's own subagent loader.

### 3.4 Built-in git diff review `[static]`
`server/src/routes/git.ts` shells out to `git` for status/log/show/diff/stage/unstage/commit/push/pull/discard/branches/checkout/fetch plus GitHub CLI account listing and repo creation. `dashboard/src/components/DiffComponents.tsx` parses raw unified diff text client-side into hunk structures (`parseHunks` → `HunkInfo` with full old/new side content), then renders either inline (`UnifiedDiff`) or side-by-side (`SplitDiff`, pairing removed/added rows). `GitPanel.tsx` adds categorize (staged/changed/untracked), stage/unstage/discard, commit, and history browsing; `FileExplorer.tsx` reuses the same diff components.

## 4. Run evidence

**Not run: static-only.** No `npm install`, no server/dashboard start, no tests executed (no test suites were observed in the clone). All flows traced from source.

## 5. Risks & notable findings

- **No server authentication observed; default bind is all interfaces.** `server/src/config.ts:101` sets `host: process.env.HOST || '::'` (dual-stack all-interfaces) and `app.listen({ port, host })` (`server/src/index.ts:330`); no auth middleware, token check, or allowlist was found in `server/src/index.ts`/`config.ts` (grep for authorization/Bearer/token returned nothing). Given that sessions can be launched with `--dangerously-skip-permissions`, an OctoAlly port reachable off-loopback is a remote arbitrary-command surface. Users must set `HOST=127.0.0.1` (the comments at config.ts:98-99 suggest localhost intent, but the default says otherwise). **[static — verify at runtime before exposing]**
- **Permission posture:** unattended operation depends on Claude Code's `--dangerously-skip-permissions`; the README/install.sh instruct users to run `claude --dangerously-skip-permissions` once before install, and the per-project toggle appends the flag to every session command. There is no OctoAlly-side risk gate or approval layer — the dashboard trusts the CLI completely. Contrast with Agent AFK's classifier+gate.
- **Install-time remote code execution:** `cli.mjs` downloads `scripts/install.sh` from `raw.githubusercontent.com/.../main` and executes it; docs also endorse `curl | bash`. The installer then fetches a prebuilt release tarball. Standard for the category, but it is curl-pipe-sh semantics.
- **Agent library is third-party content:** the 36 agents are repackaged from two MIT-licensed repos (`default-agents.ts` header; attribution license file present). Fine license-wise; quality/security of those prompts is upstream's.
- **Hardcoded /tmp logs:** `tlog()` appends to `/tmp/octoally-timing.log` and restart timestamps to `/tmp/octoally-restart-timestamps.json` (`session-manager.ts`, `pty-worker.ts`) — predictable-path temp files on shared machines.
- **Product renames in-tree:** config migrates `~/.openflow` and `~/.hivecommand` → `~/.octoally` (`server/src/config.ts` top) — the project has been renamed at least twice; the GitHub org still hosts an `openflow` mirror of the same README.
- **License constraint for CommandDeck:** Commons Clause forbids *selling* OctoAlly itself; embedding patterns/code concepts is fine, but do not redistribute its code inside a commercial product without review.
- **Home-directory writes:** installs agents into `~/.claude/agents/` (shared with the user's own Claude Code setup) — marker-file + skip-existing is polite, but it does mutate global CLI config.
- **Typos/dead content:** `electorn-pro.md` (sic) filename in `server/src/data/agents/`; `RufloDeprecationModal.tsx` references a deprecated "ruflo" integration.

## 6. Confidence & gaps

- **High confidence:** session launch chain (session-manager → pty-worker → tmux/pipe-pane), streaming topology, agent packaging, git/diff UI — all read directly from source.
- **Medium confidence:** the "sessions survive reboots / pop out and adopt back" claim — adopt/reconnect paths exist (`terminal.ts:56` adopt mode, `autoReconnectDetachedSessions`, serialize-buffer replay) but the full pop-out UX flow was not traced end-to-end.
- **Not traced:** tRPC router surface details, hooks.ts route (Claude Code hooks ingestion?) — likely the source of `events`; tasks.ts data model; Electron auto-update path; voice command execution safety.
- **Not verified:** whether any auth option exists behind env config beyond `HOST` (none found, but absence-of-evidence caveat applies); desktop-electron internals.
- **Not run:** everything; no runtime verification of the grid, tmux behavior, or diff rendering.

## 7. Borrow-worthy for CommandDeck

1. **One worker process per agent session** — `fork()` a dedicated child per session so blocking PTY/tmux I/O never stalls the control plane, with a tiny explicit IPC protocol (spawn/reconnect/input/resize/kill/replay) (`server/src/services/pty-worker.ts:1-15`). CommandDeck squads map naturally to worker-per-agent.
2. **tmux as the durability layer** — dedicated tmux server socket (`-L`), detached sessions, `pipe-pane` to a FIFO for output capture, 50k history (`pty-worker.ts:97-158,244`). Gives "sessions survive server restarts / operator can pop out to a real terminal" for free — exactly what a game-style command center wants when a human "possesses" a unit.
3. **Headless xterm replay buffer** — mirror every session into `@xterm/headless` + serialize addon (`server/src/services/session-state.ts`) so any viewer that attaches gets instant full-screen replay without log scraping. Ideal for CommandDeck's spectator view.
4. **Two-channel streaming split** — per-session raw-output WS (`/api/terminal/:sessionId`) *plus* a global typed-event bus WS (`/stream` ← `event-store.ts` with SQLite persistence + in-process pub/sub). Separating "terminal bytes" from "semantic events" keeps the grid fast and the audit/event feed structured.
5. **Operational guardrails that cost nothing** — restart-storm detection (skip auto-resume if 3 starts/5 min), session cap (30), batched reconnect (5 at a time), per-session resume give-up (3) (`session-manager.ts:34-46`). Cheap insurance for unattended orchestration.
6. **Specialist agents as plain Markdown with frontmatter tool whitelists** — `server/src/data/agents/*.md`: name/description/`tools:`/`model:` + role body, installed idempotently with skip-if-exists (`default-agents.ts`). CommandDeck's squad roles could be the same shippable, diffable, user-editable artifact.
7. **Client-side unified-diff parser → split/unified renderers** — `DiffComponents.tsx` turns raw `git diff` text into hunk structures with full old/new context, enabling side-by-side review without a diff service. Directly reusable for CommandDeck's approval-gate diff review.
8. **Escape-sequence sanitization on shared surfaces** — strip terminal-response and focus-report sequences from agent output before rendering in a multi-pane grid (`pty-worker.ts` TERMINAL_RESPONSE_RE/FOCUS_REPORT_RE), so one agent's TUI can't corrupt the whole board.
