# Agent TUI landscape

Research date: 2026-12-18. Web survey by research agents; items marked [inf] are inferred and
unverified. Evidence for [[roadmap/items/R011-own-terminal-ui]] and the product definition in
[[roadmap/research/product-definition-2026-12-18]].

## Group 1 — Claude Code, Codex CLI, Gemini CLI, Qwen Code

### Claude Code
- Rendering: React on Anthropic's own differential renderer (replaced Ink, 2.0.72, fixed the
  "signature flicker"). Classic main-screen mode keeps native scrollback; fullscreen alt-screen
  (`/tui fullscreen`) virtualises messages, mouse, fixed input; default for new users since
  2026-05-06; falls back under `tmux -CC`. https://code.claude.com/docs/en/fullscreen
- Layout: transcript, prompt box, footer with mode badges; optional script-fed status line (JSON:
  model, context %, cost, lines changed). Subagent panel below the prompt; in fullscreen a
  `/diff` panel and file viewer beside the conversation (≥110 cols).
- Input: Shift+Enter/Ctrl+J multiline, `@` files, `/` commands+skills, `!` shell mode, image
  chips, per-dir history, Ctrl+R search, Ctrl+S stash draft, vim mode. Enter queues while
  working, Ctrl+Enter sends now, Up pulls queued back. Esc interrupts keeping work.
- Transcript: collapsed tool calls ("Called slack 3 times"); Ctrl+O transcript viewer (search,
  dump to scrollback, open in $EDITOR); `/focus` shows prompt + one-line tool summary + answer.
- Approvals: Yes / Yes don't ask again / No (+comment). Shift+Tab modes: manual → acceptEdits →
  plan → bypass → auto (classifier approves). https://code.claude.com/docs/en/permissions
- Progress: Ctrl+T task checklist survives compaction; spinner with elapsed/tokens [inf].
- Multi-agent: background subagents as a tree under the prompt, their approvals surface in main
  session; `/tasks`; Ctrl+B background; `claude agents` Agent View dashboard grouped Needs input /
  Working / Completed with peek/attach/dispatch. https://code.claude.com/docs/en/agent-view
- Sessions: resume, `/branch`, fork; Esc Esc rewind: restore code / conversation / both /
  summarize from or up to here. `/recap`, auto recap on return.
- Context: `/context` token breakdown [inf], status line context % and cost, CLAUDE.md + auto
  memory, `/btw` side question kept out of history.
- Complaints: fullscreen breaks tmux scrollback and native copy (issue #81472 tracks 42 bugs).

### OpenAI Codex CLI
- Rendering: Rust ratatui. Was inline viewport + scrollback via scroll regions (lost history in
  Zellij/ConPTY); fullscreen default since 0.157 (Sep 2026), `/tui` back to scrollback.
- Layout: composer, configurable footer (`/statusline`, built-ins only). Since 0.171 a "TUI
  workspace" sidebar: side chats (`/side`), file/Markdown previews, subagent transcripts; Agent
  Command Center docks beside the chat; `/diff` beside chat.
- Input: `@` fuzzy files, `!` shell, Ctrl+G external editor, images, Esc Esc edits a previous
  message and forks, vim mode. Enter steers the current turn, Tab queues for next (shifting).
- Transcript: grouped Explored / Ran / Edited cells, "Worked for Xs" [inf]; Ctrl+T overlay;
  reasoning-summary picker (Auto/Concise/Detailed/None).
- Approvals: Ask / Approve for me (AI reviewer) / Full access / Custom; sandbox and approval are
  separate axes.
- Progress: plan checklist, `/plan`, `/goal` + `/persistent` (0.178), timer.
- Multi-agent: subagent threads via `/agent`, approvals from unseen threads, Command Center for
  local and cloud tasks, worktree sessions.
- Context: "N% context left"; `/status` tabbed usage/limits/spend; no per-item breakdown found.
- Complaints: copy/paste and scroll regressions after fullscreen ("Don't mess with my terminal",
  #48542); fast release churn.

### Google Gemini CLI
- Replaced by closed-source Antigravity CLI (`agy`) for consumer accounts on 2026-06-18; kept for
  API-key/Vertex/enterprise (v0.73).
- Rendering: Ink. Alt-buffer UI (v0.15) rolled back within a week over copy complaints; main
  screen default; "Terminal Buffer" static history mode; synchronized output (v0.66).
- Layout: compact banner, footer with cwd, sandbox, model, context (context % hidden default).
- Input: `@`, `!`, collapsed paste placeholders, Tab queues, Ctrl+G editor, Ctrl+R, vim.
- Approvals: Shift+Tab default → auto-edit → plan; Ctrl+Y YOLO; plan mode default since v0.34
  and approving a plan switches to YOLO; policy engine with allow rules.
- Sessions: `/resume`, `/rewind`, `/restore` file checkpoints, `/compress`. Context: `/stats`,
  `/memory`.
- Complaints: flicker, scroll snapping, tmux double rendering, forced migration.

### Qwen Code (Gemini CLI fork)
- Rendering: patched Ink default with virtualised list; OpenTUI opt-in on bundled Bun (Ink
  flicker in Warp/Tabby/PowerShell, weak mouse). Browser "Web Shell" with context/usage panels.
- Footer mode badge and "needs approval" pill; `/statusline` presets.
- Input: Enter steers, Ctrl+Q queues; Ctrl+S stash; Ctrl+X editor.
- Transcript: Ctrl+O expands thinking/tool output; focus-mode PR.
- Approvals: plan → default → auto-edit → auto (LLM classifier) → yolo; agent may enter plan mode
  itself when a task is ambiguous.
- Multi-agent: nested subagent tree (↳), Agent Team, `/fork` to a background agent.
- Context: `/context` and `/context detail` per-item token breakdown, Memory Manager, `/btw`.

### Group 1 cross-agent
- Shared: bottom composer with `@` / `/` / `!` / image paste / Ctrl+R; Shift+Tab mode cycle with
  plan and YOLO; Esc interrupts, Esc Esc rewinds; collapsed tool output with Ctrl+O/T expand;
  todo checklist; context % indicator; resume + compaction.
- Diverge: rendering (Claude Code and Codex went alt-screen in 2026 and got copy/scrollback
  backlash; Gemini retreated; Qwen moving to OpenTUI); queue-first vs steer-first; AI reviewer
  approvals vs rules engines; `/context` breakdowns (Claude Code, Qwen) vs a single %;
  multi-session dashboards (Agent View, Command Center) turning TUIs into workspaces.

## Group 3 — Aider, Goose, Copilot CLI, Kiro CLI, Warp

### Aider
- Slowing (last release 0.86.2, Feb 2026); fork cecli adds a Textual TUI and subagents.
- Inline scrollback: prompt_toolkit input, rich output; streams markdown re-rendering only the last
  6 lines in a Live area. No footer; files in chat listed above the prompt; tokens/cost line per
  reply [inf].
- `/add`, `/read-only`, `/paste`, `/run`, `/voice`, `/web`; typed `(Y)es/(N)o/(A)ll/(S)kip/(D)on't
  ask` prompts. Modes `/code`, `/ask`, `/architect`, `/context`. No tool calls, no subagents.
- Every edit is a git commit, `/undo` reverts. `/tokens` per-file token+cost table, `/map` repo map.
- Complaints: manual file management, stagnation.

### Goose (Block, now aaif-goose)
- Inline line-oriented Rust CLI. A TypeScript TUI over ACP shipped beta Apr 2026 and was removed
  Aug 2026 (#11484).
- No footer; a coloured 20-char context bar printed before each prompt (green <50%, yellow <85%,
  red), optional cost line. Tool header + truncated params, `/r` toggles full output; reasoning
  hidden by default.
- `/mode` auto / approve / smart_approve / chat; Allow / Always Allow / Deny / Cancel; optional bell.
- `--resume`, `--fork`, `--edit` (conversation as YAML in an editor); auto compaction at 80%.
- Emits session status via an OSC 7501 escape.

### GitHub Copilot CLI (v1.0.129)
- Ink; alternate screen mandatory since v1.0.12 — the main complaint (lost scrollback, find, tmux).
- Configurable footer: dir, branch, model, effort, context %, quota %, +/- lines, agent, approval
  mode, PR CI status; Sessions sidebar.
- Enter steers, Ctrl+Q/Ctrl+Enter queues; Esc cancels, Esc Esc rewind picker; voice input.
- Concise by default: each run of tool calls folds into one row; Ctrl+O cycles collapsed / grouped
  / detailed; focused vs full timeline; live reasoning capped at 3 lines.
- Folder trust on first run; Yes / Allow for session or location / No and tell Copilot; Autopilot
  with assisted (model) permissions; plan mode with plan approval; goal panel with todo counts.
- `/fleet` parallel subagents, `/tasks`, `&`/`/delegate` to cloud agent that opens a PR.
- `/rewind` with optional file restore, `/undo` last turn, checkpoints on compaction.
- `/context` token grid by system prompt, instructions, per-MCP-server tools.

### Kiro CLI (v3.12)
- Ink TUI on a Rust core (Ink chosen over Ratatui to avoid full redraws); inline default,
  `/fullscreen` opt-in. Lag grows with conversation length.
- Status bar, approval bar above input, overlay panels (`/context`, `/tools`, `/mcp`), activity
  tray, terminal tab title shows agent state.
- Long pastes collapse into chips; vi mode dropped because chips break vi motions; `!` runs in a
  live terminal card.
- Per-tool components with ✓ / ✗ / ⏸; a turn folds into "ran 1 command · read 4 files".
- Yes / Trust / No, queued requests; shell trust by exact command, prefix or base command; write
  diffs. Busy timer pauses while waiting on the user. `/review` findings by severity.
- Crew/jobs monitor, `kmux` tabs and splits. Tangent branches; `/rewind` forks, never touches files.
- `/context show` per-file tokens, flags oversized steering files. Complaint: "TUI is terrible,
  keep classic" (#7519).

### Warp
- GPU Rust terminal (open source Apr 2026) plus a Warp Agent CLI (Aug 2026) acting like a
  multiplexer over the shell.
- Context indicator hidden below 20% usage, red near the limit, opens a category breakdown.
- Classifier decides command vs prompt. Steps are blocks; "Edited 3 files" nests and collapses
  once approved.
- Approval card replaces the input: Enter approves, Esc rejects, E edits the command; per-action
  profiles (always ask / agent decides / always allow); keyboard hunk review (↑↓ hunks, ←→ files).
- "Agents:" tab bar for orchestrator and children; cloud handoff.
- Full Terminal Use: the agent drives vim/psql/gdb, Ctrl+C takes control, Ctrl+G hands back.
  Review panel sends inline comments to running agents, including Claude Code.

### Group 3 cross-agent
- Shared: one-row folded tool runs; Shift+Tab plan, `!`, `@`, Ctrl+R, editor key, images; 3–4
  option approvals (once / scope / deny with feedback) + yolo in the footer; context % everywhere,
  breakdowns in most; steer vs queue split.
- Diverge: screen model (scrollback pain is the largest user complaint); undo (git commit per edit
  vs file rewind vs conversation-only fork vs none); multi-agent display (tasks dialog, monitor,
  tab bar, nothing); Ink dominates and lags.

## Group 2 — opencode, Crush, Amp, Cursor CLI (now Grok Build)

### opencode (anomalyco, v2.6.4)
- Fullscreen alt-screen on OpenTUI + Solid. Top complaint: no native scrollback; opt-out closed
  "not planned" (#53533). Answer: `opencode mini` prints into scrollback with only prompt and
  status pinned (reprints whole transcript on resize, #60979).
- Transcript, composer, tabs, sidebar (session, tokens, % used, cost, MCP/LSP, todos, modified
  files), footer (tokens, %, cost, running subagents/shells); v2.6 cache-hit rate, subagent spend.
- `@file#20-45` line ranges, `!` shell, Ctrl+P palette, paste chips, stash; Enter steers,
  leader+Enter queues; Ctrl+X leader chords.
- Since v2.3 each run of tool calls/thoughts collapses to one activity row; verbosity setting;
  long output cut from the middle and saved to a file.
- allow/ask/deny rules; Allow once / Allow always (saves pattern) / Reject (+feedback); plan agent
  can only write under its plan dir; Shift+Tab cycles agents.
- Since v2.0 one server shared by TUI, web and desktop; `--server URL` attaches remotely.
  Subagents always background, shown only in a transient tab and timeline cards (#66589); many
  subagents can freeze the TUI.
- `/undo` `/redo` to git snapshot, prompt returns to composer; `/btw` side question outside context.

### Crush (Charm, v1.1.0)
- Fullscreen Bubble Tea v2 / Lip Gloss v2 / Ultraviolet; no native scrollback, own selection+copy.
- Right sidebar (cwd, model, modified files, LSP/MCP, subagents), auto compact mode below a width,
  mode badge as a menu. v1.0 docks an interactive terminal panel above the editor: the agent
  drives `git commit`, REPLs, `gh auth login`; Ctrl+T passes control.
- Enter while busy queues (shown as a pill). Live streaming bash output, tool timers, subagent
  blocks show only latest calls until expanded, denied calls as warnings, inline images.
- allow / allow for session / deny popup; provably read-only bash skips the prompt; dangerous
  commands harder to approve by reflex. Modes normal / yolo / sysadmin / plan; plans saved to
  `.crush/plans/*.md`.
- Named background subagents the agent can message, stop, re-model. Clients sharing a cwd join one
  workspace server (shared sessions, permission queue, LSP/MCP). Compaction keeps recent messages
  verbatim with a card saying how many were replaced.

### Amp
- Fullscreen on its own TypeScript widget framework; "Neo" rebuild (May 2026) cut CPU 84%→17% and
  idle memory 1.8 GB→540 MB on a 5,000-message thread.
- Sidebar removed (Aug 2026): multi-thread management moved to web/native apps; terminal tabs do
  multiplexing. Ctrl+O palette instead of slash commands; custom commands replaced by skills.
- Enter steers by default; step-by-step work collapses into one expandable summary.
- No approval prompts by default; permission policy written in code via the Plugin API.
- TODO list removed (Jan 2026, "no longer needed"); fork, handoff, file rollback, public threads
  removed; auto compaction at 90% so the user never watches percentages.
- Built-in subagents (Search, Oracle, Librarian), agent-to-agent messaging, remote control from
  web and mobile. "Explain Usage" asks where the tokens went.

### Cursor CLI → Grok Build CLI
- 2026-11-30 Cursor's agent harness merged into Grok Build (Rust ratatui, `grok`). Fullscreen
  default, `/minimal` scrollback mode, inline under Zellij/tmux control mode.
- Status row above prompt; todo pane, tasks pane, queue pane, Agent Dashboard, fullscreen viewer
  for one block. Enter queues by default (configurable), Ctrl+Enter sends now; Esc never cancels,
  Esc Esc rewinds. h/l collapse/expand entries, raw markdown toggle.
- Agent → Plan → Ask → Auto (classifier) → Always-approve; plan ends in build locally / cloud.
- Subagents nest 5 levels, indented; Enter on a running subagent, Space to message it.
- `/resume-claude`, `/resume-codex` import other tools' sessions. `/context` lists loaded rule
  files.

### Group 2 cross-agent
- Shared: alt-screen fullscreen default; palette as the main way in; collapsed tool summaries;
  background subagents; steer or queue; `$EDITOR` handoff; auto compaction.
- Shared unsolved problem: native scrollback and copy vs fullscreen (extra scrollback mode, or
  in-app selection + OSC 52).
- Diverge: approval (none/policy-in-code, rules, classifier); dense dashboards vs Amp's
  minimalism; steer vs queue default; shared local server with many clients vs cloud remote
  control.

## Group 4 — Antigravity CLI, Factory Droid, Pi, Kimi Code, Cline, Auggie

- Pi's renderer now sits under three agents: Pi, Kimi Code (fork `@moonshot-ai/pi-tui`), Auggie 1.2
  (rewrite on Pi). By late 2026 Pi, Kimi, Cline, Droid and Auggie default to the alternate screen;
  only `agy` keeps inline scrollback as default.

### Antigravity CLI (`agy`, v1.6.0)
- Inline default, optional alt-screen with own scrollback; viewers open full screen. Go (Bubble Tea
  unconfirmed). tmux/SSH flicker bad enough for a third-party synchronized-output fix.
- Opt-in `ctx 42%`, quota bar on the prompt divider; script status line; active subagents and
  background tasks listed below the prompt. Voice input (F5), `/btw`.
- Verbosity high / medium (groups tool calls and thoughts) / low; long command output floods the
  timeline (main complaint).
- Two axes: agent mode (auto = sandbox + reviewer model / default / accept-edits / plan) and tool
  permission (request-review / proceed-in-sandbox / strict / always-proceed).
- `/agents` panel approves a subagent's pending permission from the main thread; `/swarm` board;
  1.6.0 Agent View split screen grouped Pinned / Needs you / Working with inline approvals;
  `/detach` onto a shared background server. `/context` usage by category.

### Factory Droid (v1.33)
- Full screen, in-app scrolling, Alt+PgUp jumps between user turns.
- Enter while busy delivers after the next tool call; Ctrl+Enter queues; Ctrl+R reviews the queue.
- Autonomy Off / Low / Medium / High matched against each command's risk class; approving a Spec
  plan asks which autonomy level to implement at. An approval ignores keys pressed before it
  appeared (v1.24).
- Spec Mode read-only, plan pinned and survives compaction. `/missions` Mission Control overlay.
- `/compress` moves to a new session; `/context` breakdown, `/cost`.

### Pi (earendil-works, v1.10)
- Own `pi-tui`: components return lines, redraw from the first changed line inside synchronized
  output. Was scrollback-first; full screen default since 1.0 (2026-10-01), `--tui-mode regular`
  keeps scrollback; HN split.
- Startup header lists loaded AGENTS.md files and resources; thinking level and spinners on the
  input border; footer cwd, session, model, context, cost.
- Enter steers, Alt+Enter follow-up, Alt+Up restores queued; `!cmd` output goes to the model,
  `!!cmd` does not.
- No approvals by design ("security theater"), folder trust only. No built-in planning or
  subagents (extensions).
- `/tree` navigates the session tree, summarising an abandoned branch when leaving it; `/fork`,
  `/clone`, `/compact`.
- System prompt + tools under 1,000 tokens; MCP behind "codemode" loads tools on demand; cache-miss
  notices in the transcript.

### Kimi Code (v2.10)
- pi-tui fork with interchangeable main/alt renderers; full screen default since 2.9.0 with find,
  sticky one-line summaries of past user messages, click-to-fold.
- "Updates" panel above input groups subagent progress by agent. Tool density compact / balanced /
  detailed; finished call collapses to a header + one outcome row.
- Plan mode only the user can enter; ExitPlanMode offers 1–3 alternatives. Imports Claude Code and
  Codex sessions.

### Cline CLI (v3.0.77)
- OpenTUI + React 19 (rewritten off Ink). Two-row status bar: model, context bar, cost, Plan/Act;
  branch and "N files +X −Y". Auto-approve on by default. `/team`, background hub, kanban app.

### Auggie CLI (1.x)
- Rewrite on Pi; Pi keymap; `/enhance` adds codebase context to the prompt. Rules allow /
  ask-user / script or webhook / deny, most restrictive wins. `/tree`, `/fork`, `/context`.

### Others
- Herdr: Rust agent multiplexer, sidebar of agent states driven by OSC 7501, not screen scraping.
- CodeWhale (ex DeepSeek TUI): Plan/Agent/YOLO, visible reasoning stream.

### Group 4 cross-agent
- Shared: Esc / Ctrl+O / Ctrl+G / `!` / `@`; steer vs follow-up with pull-back; Shift+Tab mode;
  fork, rewind, compact; script status lines; synchronized output + differential redraw;
  "needs you" reported to the terminal (OSC 7501); shift to alt-screen with app-owned scrolling.
- Diverge: approval (none, on by default, risk tiers, sandbox + reviewer model); planning and
  multi-agent omitted (Pi) vs orchestration dashboards; scrollback vs full screen; grouped
  summaries vs raw stream.
