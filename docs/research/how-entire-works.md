# How Entire works

Date researched: 2026-12-07

## Summary

Entire (https://entire.com) describes itself as "a Git forge for agent-human collaboration". The part most people know, an open-source CLI that captures AI coding agent sessions and links them to git commits as "checkpoints", is still there and is the foundation, but it is now one component of a larger hosted product: distributed Git hosting (native repositories and GitHub mirrors), "Trails" (a change-review surface that replaces the pull request, with agent-run evals), hybrid search over code, commits and sessions, and a "continuous memory" layer (entire-brain and entire-graph).

The prior belief going into this research was: "a developer tool with a CLI that captures AI coding agent sessions and ties them to git commits as checkpoints". That is correct for the CLI's session-capture feature, and too narrow for the product. Four specifics of the older picture are out of date:

| Older picture | What the sources say now |
| --- | --- |
| Entire is a CLI for session capture | Entire is a forge; the CLI is its terminal client and also does session capture, which works with no account ([cli] `README.md`) |
| Sessions are stored on shadow branches plus an `entire/checkpoints/v1` branch | Shadow branches are legacy and no longer written. Nothing is written to git between commits. New repositories store one git ref per checkpoint under `refs/entire/checkpoints/`; the `entire/checkpoints/v1` branch is the legacy backend ([cli] `docs/architecture/ref-checkpoint-backend.md`, `CHANGELOG.md` line 364) |
| There are several strategies (manual-commit, auto-commit) and a `rewind` command | Manual-commit is the only strategy. Auto-commit was removed, and `rewind` plus the whole worktree-restore path were removed. Only transcript ("logs-only") resume remains ([cli] `docs/development/checkpoint-implementation.md`, `CHANGELOG.md` lines 888 and 1774) |
| It hooks Claude Code and Gemini CLI | Built-in agents are Claude Code, Codex, Cursor, Copilot CLI, OpenCode, Antigravity, Factory AI Droid and Pi. Gemini CLI support was removed ([cli] `CHANGELOG.md` line 482) |

The session-capture core in one paragraph: `entire enable` installs hooks into each agent's own hook config and five git hooks. Agent hooks run `entire hooks <agent> <verb>`, which normalises the agent's payload into lifecycle events (session start, turn start, turn end, subagent start/end, session end). At turn end the CLI records which files the agent touched (with their git blob hashes) in a JSON state file under `.git/entire-sessions/` and keeps a sanitized transcript copy under `.entire/metadata/`. At `git commit`, `prepare-commit-msg` adds an `Entire-Checkpoint: <id>` trailer when the staged files overlap a session's touched files, and `post-commit` "condenses" the session: it sanitizes, redacts and writes the transcript, prompts and metadata as a git tree on its own ref. `pre-push` pushes those refs, fast-forward only, to one elected remote. The hosted service indexes the pushed refs for the web viewer and search.

### Sources and citation conventions

| Tag | Source | Version |
| --- | --- | --- |
| [cli] | https://github.com/entireio/cli (MIT) | commit `a1966955aaab05af2df4869d429de28570b76038`, committed 2026-12-04; latest changelog entry 0.13.6, 2026-12-02 |
| [site] | https://entire.com and its feature and blog pages | fetched 2026-12-07 |
| [docs] | https://docs.entire.com | fetched 2026-12-07 |
| other repos | the `entireio` GitHub organisation | commit hashes given where each is cited |

Paths after [cli] are relative to that repository's root. Claims are marked **Inference** where they are my reading and not stated by a source, and **Unverified** where I could not confirm them. The hosted backend is closed source, so everything about it comes from what the client code, the docs and the marketing site say about it.

## 1. What the product is

### 1.1 Problem and audience

Entire's stated problem: agents write code faster than humans can review it, the reasoning behind agent-written code (prompts, decisions, tool calls) is thrown away when the session ends, and existing forges were not built for agent-scale traffic. Its answer is to store "the intent behind code" beside the code and to build review and hosting around agents ([site] https://entire.com/; https://entire.com/blog/the-git-forge-for-agent-human-collaboration).

It is for software teams and individual developers who use coding agents. Session capture works on any git repository with no account ([cli] `README.md`, "Quick Start").

### 1.2 Company

- Legal entity "Entire Inc, registered in the State of Delaware"; the site was formerly entire.io ([site] https://entire.com/terms).
- Thomas Dohmke, former GitHub CEO, is co-founder and CEO ([site] https://entire.com/news/former-github-ceo-thomas-dohmke-raises-60-million-seed-round). Georg Friedrich is called "our CTO" ([site] https://entire.com/blog/heres-how-entire-stores-your-code-in-region). Other co-founders are not named on the pages read.
- "$60 million seed round at $300 million valuation", led by Felicis (same news URL).
- Timeline from first-party posts:

  | Date | Event | Source |
  | --- | --- | --- |
  | 2026-02-10 | Company and open-source CLI ("Checkpoints") launch, supporting Claude Code and Gemini CLI | https://entire.com/blog/hello-entire-world; [cli] `CHANGELOG.md` first entry 0.4.2 |
  | 2026-07 | Git mirroring network in preview; ForgeMark benchmark; ref-based checkpoint storage | https://entire.com/blog/an-entirely-new-git-hosting-network |
  | 2026-09-03 | Agentic Search | https://entire.com/blog/introducing-agentic-search-for-code-and-context |
  | 2026-10-26 | Forge launch: Trails, native hosting, Continuous Memory, CI partners | https://entire.com/blog/the-git-forge-for-agent-human-collaboration |

### 1.3 Feature list

**Shipped** (documented as available; "preview" noted where the source says so):

| Feature | What it is | Source |
| --- | --- | --- |
| Entire CLI | Session capture, checkpoints, resume, plus a client for everything on entire.com | [cli] `README.md` |
| Session storage and web viewer | Checkpoints pushed to an Entire remote are stored and indexed; the web app shows a timeline with filters and attribution | [docs] https://docs.entire.com/security; https://docs.entire.com/guides/sessions/sessions-in-entire-com |
| Code hosting | Entire-native repositories (`/et/<project>/<repo>`) and GitHub mirrors (`/gh/<owner>/<repo>`) on regional clusters: US, EU, Australia, India, UK, Singapore, Brazil | [site] https://entire.com/regions; [docs] https://docs.entire.com/guides/repositories/mirrors |
| Trails | "our replacement for the pull request for agentic coding": a project-level trail holds intent; each linked repository branch is a "change" that is reviewed, approved and merged on its own | [docs] https://docs.entire.com/guides/trails/overview |
| Project agents (evals) | Review agents that run on each push to a trail and raise findings. Presets in the docs are "Code review", "Security review" and "Slop"; custom agents choose a harness (`claude`, `codex`, `pi`), model, instructions and triggers; they run in cloud sandboxes or self-hosted | [docs] https://docs.entire.com/guides/trails/agents |
| Gates | Per-repository merge gates: Up to Date, Human Review, Findings, Checks, plugin CI gates | [docs] https://docs.entire.com/guides/trails/gates |
| CI integrations (public preview) | Depot, Buildkite, Dagger, RWX through plugins; GitHub mirrors still trigger GitHub Actions | [docs] https://docs.entire.com/guides/ci/overview; [cli] `README.md` |
| Agentic Search | Semantic search over commits and sessions plus literal code search, one CLI command, exposed to agents as a Skill | [docs] https://docs.entire.com/guides/search/overview |
| Activity, recap, dispatch | Usage overview, time-window summaries, and generated write-ups of recent agent work | [docs] https://docs.entire.com/cli-reference/activity, `/recap`; https://docs.entire.com/guides/dispatches/overview |
| Continuous Memory | `entire-graph` (local code map) and `entire-brain` (per-repo memory store), both CLI plugins, with opt-in hosted sync | [docs] https://docs.entire.com/guides/graph/how-graph-works; https://docs.entire.com/guides/brain/overview |
| Reference State Log | gittuf RSL entries for branch, tag and checkpoint-ref updates on native repos, verified with the `entire-rsl` plugin | [docs] https://docs.entire.com/guides/repositories/reference-state-log |
| Service accounts and OIDC CI auth | `svc_<ULID>` accounts, 90-day secrets, GitHub Actions OIDC binding via `entireio/setup-entire` | [docs] https://docs.entire.com/guides/configuration/service-accounts; https://docs.entire.com/guides/ci/github-actions |
| Plugins | `entire-<name>` executables, a git-hosted plugin index, and a server-side plugins API with webhooks | [cli] `docs/architecture/external-commands.md`; [docs] https://docs.entire.com/guides/api/authentication |
| Editor extensions | VS Code and IntelliJ extensions exist as public repos | `entireio/entire-vscode`, `entireio/entire-intellij` (GitHub org listing, 2026-12-07) |

**Experimental or hidden in the CLI**: `entire review` (multi-agent local review with a judge), `blame`, `why`, `tokens`, `investigate`, listed under `entire labs`; `entire runner` (older file-based trail runners in `.entire/runners/`) ([docs] https://docs.entire.com/cli-reference/labs, `/runner`; [cli] `docs/architecture/review-command.md`).

**Announced or roadmap**:

- "Upcoming features are self-hosting of Git nodes, public repositories, live-streamed sessions, and more integrations" ([site] https://entire.com/news/entire-launches-an-independent-git-forge-for-agent-human-collaboration).
- "We will open source EntireDB in the coming months" ([site] https://entire.com/blog/a-git-forge-without-a-center).
- "SOC 2 Type II Audit in progress" ([site] https://entire.com/).
- "Creating secrets in entire.com is coming soon" ([docs] https://docs.entire.com/guides/configuration/service-accounts).

**Removed** (in the CLI changelog): auto-commit strategy, `rewind`, shadow-branch writes, Gemini CLI support ([cli] `CHANGELOG.md` lines 1774, 888, 364, 482).

A naming conflict to be aware of: the CLI README lists project agents "such as risk, confidence, drift, security, and review" ([cli] `README.md`, "Trails"), while the docs name the presets "Code review", "Security review" and "Slop" and attribute risk/confidence/drift to the older Runners ([docs] https://docs.entire.com/guides/trails/agents, `/cli-reference/runner`). I could not tell which is current.

### 1.4 Pricing and licensing

- "Code hosting, Trails and the rest of Entire are free. Agents are pay-as-you-go: buy credit and pay for the tokens they use at each model provider's rates." The page is headed "Early Access Pricing"; Enterprise is "Contact sales" ([site] https://entire.com/pricing).
- Credits are prepaid (minimum $10), expire after 365 days, and are billed to the account or organisation that owns the repository. Preset agents run on free credit ([docs] https://docs.entire.com/billing; [cli] `README.md`).
- No storage, seat or repository-size limits were found.
- Terms: content is not used to train models without opt-in ([site] https://entire.com/terms).

### 1.5 What is open source

| Open (MIT unless noted) | Closed |
| --- | --- |
| `entireio/cli`: the CLI and `git-remote-entire` | The forge server ("EntireDB"), announced for open-sourcing later |
| `entire-brain`, `entire-graph`, `entire-rsl`, `entire-stream`, `entire-investigate`, `entire-run`, `entire-upgrade` plugins | Control plane ("Core") and data plane ("entire-api") |
| `git-sync` (ref mirroring), `auth-go` (OAuth client), `go-nuts` (NATS helpers), `xet-go`, `forgemark`, `searchmark`, `pgr` | The entire.com web app |
| `external-agents`, `roger-roger` (example agent), `skills`, `setup-entire`, editor extensions | Hosted search and indexing pipeline, project-agent scheduler |

Source: `gh api orgs/entireio/repos` on 2026-12-07. `external-agents` and `plugin-index` showed no licence in that listing.

## 2. User-facing workflow

### 2.1 Install

```bash
brew install --cask entireio/tap/entire          # macOS and Linux
curl -fsSL https://entire.com/install.sh | bash  # macOS and Linux
irm https://entire.com/install.ps1 | iex         # Windows
```

A nightly channel, Scoop and `go install` also exist. Packaged installs include `git-remote-entire` ([cli] `README.md`, "Install").

### 2.2 Enable in a repository

`entire enable` asks which agents to connect, writes their hook config, installs the five git hooks (keeping existing ones), writes `.entire/settings.json` with `checkpoints.primary.type: git-refs`, and ends by naming where checkpoints will be uploaded with a privacy notice ([cli] `README.md`; `docs/architecture/ref-checkpoint-backend.md`, "Configuration and rollout"; `docs/architecture/sessions-and-checkpoints.md`, "Committed Checkpoints").

### 2.3 Day to day

The user works with their agent and commits as usual. With the default `commit_linking: "prompt"`, a commit from a terminal asks whether to link the session; a commit made with no terminal (typically the agent's own) or under `"always"` takes a fast path with no prompt ([cli] `cmd/entire/cli/settings/settings.go:75-77, 179-182`; `docs/development/checkpoint-implementation.md`, "no-TTY / `commit_linking=always` fast path").

| Task | Command |
| --- | --- |
| See sessions and upload destination | `entire status` |
| List checkpoints on the branch; what the next push uploads | `entire checkpoint list`, `--outgoing`, `--pending` |
| Read a checkpoint | `entire checkpoint explain <id>` |
| Continue earlier work | `entire session resume <branch>` |
| Link a session after the fact; import old sessions | `entire session attach`, `entire import` |
| Other session commands | `entire session current`, `info`, `tokens`, `stop`, `adopt` |
| Remove a checkpoint | `entire checkpoint delete <id>` |
| Add an agent; change settings | `entire agent add <name>`, `entire configure` |
| Diagnose and clean up | `entire doctor`, `entire clean` |
| Turn off | `entire disable` (`--uninstall` removes it) |
| Search and summaries (signed in) | `entire search`, `entire activity`, `entire recap`, `entire dispatch` |
| Guidance written for agents | `entire agent-help`, `entire mcp` |

Sources: [cli] `README.md`; `cmd/entire/cli/root.go`; [docs] https://docs.entire.com/cli-reference.

### 2.4 Hosted workflow

```bash
entire login
entire repo mirror add                       # mirror a GitHub repo (needs the Entire GitHub App)
entire repo clone /gh/<owner>/<repo> --nearest
entire project create && entire repo create <name> --project <project>
git switch -c add-rate-limiting
entire trail create --title "Add rate limiting"
entire trail show | watch | finding | approve | merge
```

Control-plane command groups are `org`, `project`, `repo`, `cluster`, `service-account`, `grant`, `auth`, `api` ([cli] `README.md`; `cmd/entire/cli/root.go`).

### 2.5 What the user sees

- **CLI**: Charm-based TUIs (pickers, forms, markdown rendering) with a plain-text and `--json` path for every read-only workflow ([cli] `CLAUDE.md`, "CLI behavior and output").
- **In the agent**: a session-start banner and, for some agents, injected context pointing at `entire agent-help` ([cli] `docs/architecture/agent-guide.md`).
- **In git**: an `Entire-Checkpoint: <id>` trailer on commits, and refs under `refs/entire/checkpoints/`.
- **Web app**: repository pages, commit pages showing agent activity, session timelines, trail pages with monitors, gates and findings, and project "Agents" configuration ([site] https://entire.com/features/trails, `/features/sessions`; [docs] https://docs.entire.com/guides/sessions/sessions-in-entire-com). I did not sign in, so the web app is described from docs and marketing pages only.

## 3. Architecture and mechanisms

This section is from the CLI source and its in-repo architecture docs unless a line says otherwise.

### 3.1 Session capture

**Design.** Agents are "passive data providers": each agent package translates its native hook payload into a normalised `Event`, and one framework dispatcher does everything else. The flow is `agent hook → ParseHookEvent() → Event → DispatchLifecycleEvent() → framework actions` ([cli] `docs/architecture/agent-guide.md`, "Architecture Overview"; dispatcher at `cmd/entire/cli/lifecycle.go:56`).

**Built-in agents** live under [cli] `cmd/entire/cli/agent/`: `claudecode`, `codex`, `cursor`, `copilotcli`, `opencode`, `antigravity`, `factoryaidroid`, `pi`, plus `external` (the plugin protocol). Antigravity is labelled "Preview" in the agent guide.

**How hooks get installed.** Three patterns ([cli] `docs/architecture/agent-guide.md`, "Hook Installation Patterns"):

| Pattern | Agents | What is written |
| --- | --- | --- |
| Edit the agent's JSON hook config | Claude Code (`.claude/settings.json`), Cursor (`.cursor/hooks.json`), Factory Droid (`.factory/settings.json`), others | Entries whose command is `entire hooks <agent> <verb>` |
| Write a whole plugin file | Pi (`.pi/extensions/entire/index.ts`), OpenCode (`.opencode/plugin/entire.ts`) | A TypeScript extension embedded in the Go binary that shells out to `entire hooks …` |
| Machine-global hook | Antigravity "title-tee" in `~/.gemini/antigravity-cli/settings.json` | Token counts only ([cli] `docs/security-and-privacy.md`) |

The installed Claude Code command is wrapped so a missing binary is a no-op: `sh -c 'if ! command -v entire >/dev/null 2>&1; then exit 0; fi; exec entire hooks claude-code post-task'` ([cli] `.claude/settings.json`, the repo's own dogfooded config).

**Claude Code hook events** ([cli] `cmd/entire/cli/agent/claudecode/hooks.go:28-37, 234-249`):

| Claude Code hook | Matcher | Entire verb | Normalised event |
| --- | --- | --- | --- |
| SessionStart | all | `session-start` | SessionStart |
| UserPromptSubmit | all | `user-prompt-submit` | TurnStart |
| Stop, StopFailure | all | `stop`, `stop-failure` | TurnEnd |
| PreToolUse | `Agent` | `pre-task` | SubagentStart |
| PostToolUse | `Agent`, `Skill` | `post-task` | SubagentEnd (not final) |
| SubagentStart | `workflow-subagent` | `subagent-start` | background launch record |
| SubagentStop | all | `subagent-stop` | SubagentEnd (final) |
| SessionEnd | all | `session-end` | SessionEnd |

The per-agent mapping for the other agents is the "Event Mapping Reference" table in [cli] `docs/architecture/agent-guide.md` (for example Cursor `beforeSubmitPrompt` → TurnStart, Copilot CLI `agent-stop` → TurnEnd).

**What each event does** (same table, "Framework Actions" column, and [cli] `docs/architecture/sessions-and-checkpoints.md`, "Turn-End State"):

- **SessionStart**: shows a banner, checks for concurrent sessions, may spawn a detached zombie-session sweep.
- **TurnStart**: captures pre-prompt state (git status including the untracked-file baseline and stat data, transcript position), initialises session state, records the owning process identity, and may inject text into the model context.
- **TurnEnd**: reads the agent's transcript, derives modified files from the transcript analyzer plus `git status`, hashes each file with `git hash-object`, and saves a "step" into session state. Writes no git objects.
- **SubagentStart / SubagentEnd**: keep a `TaskRecord` per subagent as a pointer to the subagent's own transcript; the payload is materialised at commit time.
- **SessionEnd**: marks the session ended and eagerly condenses pending work.

**What transcript data is read, and from where.** Entire reads the agent's own session file and never modifies it ([cli] `docs/security-and-privacy.md`, "Local copies of transcript content"). Each agent answers `GetSessionDir()` and `ResolveSessionFile()`, honouring the agent's relocation variables (`CLAUDE_CONFIG_DIR`, `CODEX_HOME`, `COPILOT_HOME`, and so on) ([cli] `docs/architecture/agent-guide.md`, core interface table). Hook payloads normally carry the transcript path. OpenCode is the exception: its plugin runs `opencode export <sessionID>` at turn end. Optional agent capabilities add file extraction (`TranscriptAnalyzer`), token counting (`TokenCalculator`, `UsageCounterSource`), subagent handling and transcript sanitizing.

**Context injection.** For agents that support it, Entire injects two things into the model's context at turn start: a one-line turn anchor (`<entire-anchor v="1" session="claude-code:<id>" turn="<turn id>"/>`) so a later reader can join the agent's log to checkpoints, and once per session a pointer to `entire agent-help`. Claude Code and Codex receive it through `hookSpecificOutput.additionalContext` on UserPromptSubmit ([cli] `docs/architecture/sessions-and-checkpoints.md`, "Turn anchors"; `docs/architecture/agent-guide.md`, `ContextInjector` row).

**External agents.** Any executable named `entire-agent-<name>` on `$PATH` can be an agent. The protocol is stateless subcommands with JSON over stdin/stdout (`info`, `detect`, `parse-hook`, `read-transcript`, `install-hooks`, and capability-gated extras), protocol version 1. Discovery executes binaries, so it is off unless `external_agents` is set in an untracked `.entire/settings.local.json` ([cli] `docs/architecture/external-agent-protocol.md`).

### 3.2 Session state and its state machine

Session state is one JSON file per session at `.git/entire-sessions/<session-id>.json`, in the git common dir so all worktrees share it ([cli] `cmd/entire/cli/session/state.go`; `docs/architecture/sessions-and-checkpoints.md`, "Session"). Key fields: `SessionID`, `BaseCommit`, `WorktreeID`, `Phase`, `StepCount`, `FilesTouched`, `TouchedFileHashes`, `LastCheckpointID`, `AgentType`, `Owner` (process identity), `TaskRecords`, token usage.

Phases are `active`, `idle`, `ended` ([cli] `cmd/entire/cli/session/phase.go:19-21`). Transitions ([cli] `docs/architecture/checkpoint-scenarios.md`, "State Machine"):

```
[*] → IDLE (SessionStart)
IDLE → ACTIVE (TurnStart)        ACTIVE → IDLE (TurnEnd)
ACTIVE → ACTIVE (GitCommit: condense)   IDLE → IDLE (GitCommit: condense)
IDLE/ACTIVE → ENDED (SessionStop)       ENDED → ACTIVE (TurnStart, resume)
ENDED → ENDED (GitCommit: condense if files touched)
```

Pending work between commits lives in two places only: the state file, and `.entire/metadata/<session-id>/` holding `full.jsonl` (sanitized transcript copy, rewritten every Stop, mode 0600, not redacted) and `prompt.txt` ([cli] `docs/architecture/sessions-and-checkpoints.md`, "Where Checkpoint State Lives").

One predicate, `State.HasPendingWork()` (steps, touched files or task content), gates condensation, session-end condensation, sweeps and `entire doctor` ([cli] `docs/development/checkpoint-implementation.md`).

### 3.3 Checkpoint data model

A checkpoint is the permanent record of one or more sessions' work, linked to a code commit by a trailer ([cli] `docs/architecture/sessions-and-checkpoints.md`, "Checkpoint").

**IDs.** Two formats, and readers accept both ([cli] `cmd/entire/cli/checkpoint/id/id.go`):

- 12 lowercase hex characters (random), minted when the primary backend is `git-branch`.
- A 26-character ULID (Crockford base32, time-sortable), minted when the primary backend is `git-refs`.

**Link to commits: a commit-message trailer.** `Entire-Checkpoint: <id>` in the user's commit message. No git notes are used. Other trailer keys defined in [cli] `cmd/entire/cli/trailers/trailers.go` are `Entire-Session`, `Entire-Strategy`, `Entire-Metadata`, `Entire-Agent` and `Entire-OPF-Applied`; `Entire-Session` and `Entire-Strategy` appear on the checkpoint-storage commits, not on user commits. Lookup is bidirectional: commit → trailer → checkpoint tree, and checkpoint ID → search branch history for the trailer.

**Tree layout** (identical in both backends; [cli] `docs/architecture/sessions-and-checkpoints.md`, "Committed Checkpoints"):

```
<checkpoint root>/
├── metadata.json            # CheckpointSummary: id, strategy, branch, files_touched, sessions[], token_usage
├── 0/                       # first session (0-based; one folder per session)
│   ├── metadata.json        # per-session metadata, incl. redaction counts
│   ├── full.jsonl           # agent-native transcript, sanitized + redacted (chunked above a size cap)
│   ├── transcript.jsonl     # "Entire Transcript Format v1" compact form, best-effort
│   ├── prompt.txt           # user prompts scoped to this checkpoint
│   └── content_hash.txt     # sha256 of full.jsonl
├── 1/ …                     # further concurrent sessions
└── tasks/<tool-use-id>/     # subagent work
    ├── agent-<agent-id>.jsonl
    └── task.json
```

Points that matter when designing a similar model:

- Sessions and checkpoints are many-to-many. One commit can condense several concurrent sessions into one checkpoint, and one session spans many checkpoints.
- Every checkpoint stores the session's **full** transcript so far, not a delta, so any single surviving checkpoint can rebuild the session. `checkpoint_transcript_start` and `compact_transcript_start` mark where this checkpoint's slice begins. The cost is redundancy, which the docs list as a known caveat ([cli] `docs/architecture/checkpoint-scenarios.md`, "Known Caveats").
- Token usage is stored per checkpoint as a delta since the previous condensation.
- The compact transcript format is specified in [cli] `transcript/README.md`: one JSON object per line with `v`, `type` (`user`, `assistant`, `anchor`), `agent`, `ts`, `model`, token fields and `content` blocks. The same Go module is described as shared with the backend for live sessions.

**Strategies.** There is exactly one: `*strategy.ManualCommitStrategy`, with no interface ([cli] `CLAUDE.md`; `docs/development/checkpoint-implementation.md`). "Manual-commit" was previously called "shadow". Auto-commit was removed in an early release ([cli] `CHANGELOG.md` line 1774).

### 3.4 Git integration

**Git hooks installed** ([cli] `cmd/entire/cli/strategy/hooks.go:50`, `buildHookSpecs` at line 705):

| Hook | Script body calls | Purpose |
| --- | --- | --- |
| `prepare-commit-msg` | `entire hooks git prepare-commit-msg "$1" "$2" 2>/dev/null \|\| true` | Decide whether the commit links to a session; stamp the trailer |
| `commit-msg` | `entire hooks git commit-msg "$1" \|\| true` | Remove the trailer if the message has no other content, so git aborts an empty commit |
| `post-commit` | `entire hooks git post-commit 2>/dev/null \|\| true` | Condense linked sessions into the checkpoint |
| `post-rewrite` | `entire hooks git post-rewrite "$1"` (stdin saved to a temp file) | Remap session linkage after amend or rebase |
| `pre-push` | `entire hooks git pre-push "$1"` with git's ref list on stdin | Push checkpoint data alongside the user's push |

Existing hooks are preserved: a pre-existing hook is renamed `<hook>.pre-entire` and chained. `core.hooksPath` and hook managers are handled ([cli] `cmd/entire/cli/strategy/hooks.go`, `hook_managers.go`, `hook_backup.go`). All hooks swallow failures except `pre-push`, which may abort a push in specific privacy-critical cases.

**How a commit gets linked** ([cli] `docs/architecture/sessions-and-checkpoints.md`, "Commit-to-session linking"; `cmd/entire/cli/strategy/session_identity.go`, `content_overlap.go`):

1. Candidate sessions are the union of (a) every session with pending content in the committing worktree and (b) the session whose agent process is an ancestor of the committing process. The second is found by comparing the hook's process ancestry against the `Owner` fingerprint recorded at turn start. It is unavailable on Windows.
2. Linking is by file **name**: a commit that carries any path in a session's `FilesTouched` links that session, whatever the content. Blob hashes are used only afterwards, to decide which files still hold uncommitted agent work ("carry-forward").
3. `prepare-commit-msg` mints an ID and writes the trailer, recording what it stamped in `entire-stamped-trailers.json` in the per-worktree git dir. With a TTY and `commit_linking: "prompt"` (the default) the user is asked; `"always"` links silently.
4. `post-commit` condenses each linked session into that ID, clears committed files from state, and carries forward the rest.

Hard cases the implementation handles explicitly, each a place a naive clone will go wrong: squash commits inherit the squashed commits' trailers; commits redone after `git reset` inherit trailers from the reflog; amends keep their trailer; only the final trailer block of a message counts; a deleted checkpoint's trailer is dropped on the next commit; multiple worktrees and moved or re-added worktrees are tracked by an `entire-incarnation` marker.

**Storage backends** ([cli] `docs/architecture/ref-checkpoint-backend.md`):

| | `git-refs` (default for new setups) | `git-branch` (legacy, config-less fallback) |
| --- | --- | --- |
| Where | One ref per checkpoint: `refs/entire/checkpoints/<shard>/<id>` | Subtrees of one branch, `entire/checkpoints/v1`, at `<id[:2]>/<id[2:]>/` |
| Shard | last two characters of the ID | first two characters of the ID |
| Commit shape | Orphan commit on first write, parented afterwards; tree root is the checkpoint | A commit on the shared branch with subject `Checkpoint: <id>` |
| ID format | ULID | 12-hex |
| Why it exists | No shared tip to contend on; fetch one checkpoint at a time | Original design; a serialisation point for every write and push |

Trees are built in memory with go-git plumbing; the working tree and the user's branch history are never touched. A `kindRoutingStore` reads across both backends by ID format so mixed repositories work, and `entire doctor migrate` moves old data ([cli] `cmd/entire/cli/checkpoint/routing_store.go`, `refs_store.go`, `persistent.go`). A filesystem mirror backend exists as a write-only fan-out target ([cli] `cmd/entire/cli/checkpoint/fsstore/`). Checkpoint commits can be signed using the user's git signing config ([cli] `docs/architecture/checkpoint-signing.md`).

**Push and sync** ([cli] `docs/architecture/ref-checkpoint-backend.md`, "Push and fetch"; `cmd/entire/cli/strategy/manual_commit_push.go`, `cmd/entire/cli/checkpoint/pushqueue.go`):

- Each write appends `{"ref", "hash"}` to a flock-protected JSONL queue, `entire-checkpoint-push-queue.jsonl`, in the git common dir.
- `pre-push` drains the queue and pushes the refs in chunks of at most 200 as exact `hash:ref` refspecs, removing entries only after a confirmed push. The flush is time-budgeted and never fails the user's push.
- Pushes are fast-forward only, never forced. On a non-fast-forward rejection the CLI fetches the remote ref, replays local commits on top and retries. The single exception is `entire checkpoint delete`, which uses `--force-with-lease`.
- Checkpoints go to exactly one "elected" remote: `strategy_options.checkpoint_push_remote`, else a remote captured from the user's actual push habit, else `origin`, else the sole or first remote. Pushes to any other remote carry no checkpoint data, which is a deliberate guard against leaking transcripts.
- A separate repository can hold checkpoints: `strategy_options.checkpoint_remote = {"provider": "github"|"gitlab", "repo": "owner/repo"}`. The CLI repository itself does this, pointing at `entireio/cli-checkpoints` ([cli] `.entire/settings.json`).
- A per-clone push policy (`automatic` or `manual`) is stored in `entire/checkpoint-push-policy` in the git common dir; under `manual`, `entire checkpoint push <id>` uploads named refs.
- Reads fetch a missing ref on demand, and `entire checkpoint list` can discover remote-only checkpoints with `git ls-remote refs/entire/checkpoints/*`.

**Resume, rewind and restore.**

- **Rewind does not exist any more.** "There is no restore path… Nothing in the strategy writes checkpoint contents back over the worktree" ([cli] `docs/development/checkpoint-implementation.md`). Checkpoints no longer contain file snapshots at all, only transcripts and metadata; the code itself is in the user's commits.
- **Resume is logs-only.** `entire session resume <branch>` checks out the branch, finds the checkpoint from trailers on commits unique to that branch, writes the stored `full.jsonl` back into the agent's own session directory through the agent's `WriteSession`, and prints or runs the agent's resume command (for example `claude --resume`) ([cli] `cmd/entire/cli/resume.go`; `cmd/entire/cli/strategy/manual_commit_pending.go:283`, `RestoreLogsOnly`). Transcript paths are recomputed from the current repo location, never stored, so this works across machines.
- **Inference, stale help text:** the `resume` help still says that when newer commits without checkpoints exist it "will reset your Git status to the most recent commit with a checkpoint" ([cli] `cmd/entire/cli/resume.go:57-59`). `resume.go` contains no reset call; the matching code only asks "Resume from this older checkpoint?" before restoring that checkpoint's logs (lines 264-268, 725-732). I read that as leftover wording, not as a reset that still happens, but I did not trace every callee.
- `entire session attach` links an existing agent session to a commit after the fact, and `entire import` brings in sessions that predate enabling Entire.

### 3.5 Storage layout and configuration

In the repository working tree ([cli] `.entire/.gitignore`, `cmd/entire/cli/settings/settings.go`):

| Path | Tracked? | Contents |
| --- | --- | --- |
| `.entire/settings.json` | yes | Project settings |
| `.entire/settings.local.json` | no | Per-developer overrides |
| `.entire/metadata/<session>/` | no | `full.jsonl`, `prompt.txt` working copies |
| `.entire/logs/`, `.entire/tmp/` | no | Logs, scratch |
| `.entire/redactors/*.yaml` | yes (`local/` is not) | Custom redaction rule packs |
| `.entire/worktrees/` | no | Managed worktrees for `entire review --target` |
| agent config, e.g. `.claude/settings.json` | usually yes | Agent hook entries |

In the git directory:

| Path | Contents |
| --- | --- |
| `<common>/entire-sessions/<id>.json` | Session state |
| `<common>/entire-checkpoint-push-queue.jsonl` (+ `.lock`) | Push queue |
| `<common>/entire-checkpoint-sync-remotes.json` | Captured sync-remote election |
| `<common>/entire-deleted-checkpoints.json` | Local tombstones |
| `<common>/entire/checkpoint-push-policy`, `<common>/entire/preferences.json` | Per-clone policy and preferences |
| `<worktree git dir>/entire-stamped-trailers.json`, `entire-stamped-sessions.json` | Hand-off from prepare-commit-msg to post-commit |
| `<common>/worktrees/<id>/entire-incarnation` | Worktree identity marker |
| `.git/hooks/*` and `*.pre-entire` | Hooks and backups |

Main settings keys ([cli] `cmd/entire/cli/settings/settings.go:105-250`): `enabled`, `strategy` (`manual-commit`), `strategy_options` (`push_sessions`, `checkpoint_remote`, `checkpoint_push_remote`, `checkpoint_ref_list_timeout_seconds`), `checkpoints.primary.type` (`git-refs` or `git-branch`), `commit_linking` (`prompt` or `always`), `redaction` (`pii`, `custom_redactions`, `images` / `drop_images` / `externalize_images`, `betterleaks`, `goredact`, `openai_privacy_filter`), `summary_generation` (`provider`, `model`), `session_intent`, `sign_checkpoint_commits`, `external_agents`, `telemetry`, `log_level`, review profiles. Environment overrides include `ENTIRE_CHECKPOINTS_PRIMARY`, `ENTIRE_TOKEN`, `ENTIRE_LOG_LEVEL`, `ENTIRE_TELEMETRY_OPTOUT`.

Settings are layered (project file, local file, clone-local preferences) with explicit trust rules: anything that can cause a binary to run or steer a permission-bypassed agent is honoured only from a developer-owned, untracked layer, and a tracked `settings.local.json` is ignored wholesale ([cli] `docs/development/checkpoint-implementation.md`; `cmd/entire/cli/settings/*_trust.go`).

### 3.6 Privacy and security handling

What leaves the machine, by default: on `git push` to the elected remote, the checkpoint refs (redacted transcripts, prompts, metadata). That remote is the user's own git host, so a public repository makes transcripts public ([cli] `README.md`, "Security & Privacy"). Separately, anonymous telemetry goes to PostHog (command name, agent, version, OS, flag names, hashed machine ID; no prompts, paths or repo identifiers), with three opt-outs ([cli] `docs/security-and-privacy.md`, "Telemetry"). When signed in, commands such as `search`, `activity`, `dispatch` and `trail` call Entire's APIs.

The transcript pipeline is **sanitize → externalize or drop images → redact**, in that order, on every path that writes a git object ([cli] `docs/development/checkpoint-implementation.md`):

1. **Sanitize** (per agent, always on): strip non-replayable agent state and blank text the agent attached to its model requests (system prompt, `CLAUDE.md` / `AGENTS.md` bodies, memory notes). Records keep their line position and IDs.
2. **Images**: move inline images out to `assets/` with a manifest, or replace each with a 1x1 placeholder when `redaction.drop_images` is on.
3. **Redact** ([cli] `redact/`; `docs/security-and-privacy.md`, "What Entire redacts automatically"): seven secret-detection passes replace matches with `REDACTED`:
   - Shannon-entropy scoring (threshold 4.5) with documented exemptions
   - pattern scanners: Betterleaks (default on) and/or goredact (default off)
   - provider token shapes
   - credentialed URIs
   - database connection strings
   - shell-stdin secret literals
   - bounded credential key/value detection

   Optional additions: custom rules, opt-in PII redaction (`[REDACTED_EMAIL]` and similar), and a deprecated OpenAI Privacy Filter path ("OPF") that can rewrite refs at pre-push.

Engineering details worth copying: redaction is per-line and stateless, which allows sharding across goroutines and an append-only prefix cache so each Stop costs O(new lines); scanner selection is fail-closed (both engines off is a settings error; a failed sole scanner fails the write); redaction counts per layer are stored in checkpoint metadata, never the values. Stated limits: best-effort, JSON keys are not scanned, images are not understood, deleting a checkpoint is not a full purge.

Other security work visible in the source: filesystem access confined through `os.Root`-style anchors with symlink refusal ([cli] `docs/development/filesystem-safety.md`); a past path-traversal fix for IDs read from shared checkpoint data ([cli] `CHANGELOG.md` line 1216); HTTP redirect policy that never downgrades a credential-bearing request ([cli] `docs/development/api-routing.md`); plugin installs verified against `checksums.txt` ([cli] `README.md`).

### 3.7 Hosted platform, as seen from the client

The server is closed source. What the client code and docs reveal:

- **Two planes.** A control plane called "Core" (orgs, projects, repos, mirrors, clusters, service accounts) and a data plane called "entire-api", deployed per jurisdiction as "cells". A repository's data lives in exactly one cell; a user's `/me/*` activity lives in their home cell; there is no server-side cross-cell aggregator, so the CLI fans out and merges for cross-region queries. A web BFF ("entire.io") proxies to cells ([cli] `docs/development/api-routing.md`).
- **Endpoints named in the client** (described as internal and unstable): `/api/v1/me`, `/api/v1/clusters`, `/api/v1/me/recap`, `/api/v1/me/dispatches`, `/api/v1/me/project-trails`, `/api/v1/trails?projectId=`, `/api/v1/repos/{repo_id}/changes`, `/checkpoints/{id}`, `/commits/{sha}/checkpoints`, `/project-resolver/{forge_prefix}/{project}` ([cli] `README.md`; `docs/development/api-routing.md`; `docs/architecture/project-trails-cli.md`). The control-plane client is generated with ogen from an OpenAPI spec vendored at [cli] `internal/coreapi/spec`.
- **Auth.** `entire login` uses an OAuth flow with a device-code option ([cli] `cmd/entire/cli/login.go`; library `entireio/auth-go`). The login JWT is the bearer at every cell and for git transport. Tokens are stored in the OS keyring (`zalando/go-keyring`) with a file fallback. CI uses `ENTIRE_TOKEN`, either a JWT or a service-account secret of the form `ent_svc_<juri>_<account ULID>_<secret ULID>_<random><check>` that is exchanged at `https://<juri>.auth.entire.io` for a JWT living at most 10 minutes ([cli] `docs/development/api-routing.md`).
- **Git transport.** `entire://<cluster>/…` URLs are served by a separate small binary, `git-remote-entire`, a git remote helper that speaks smart-HTTP to the cluster, discovers replicas, and attaches the bearer ([cli] `cmd/git-remote-entire/main.go`; `internal/remotehelper/`). Repo references are `/et/<project>/<repo>` (native) or `/gh/<owner>/<repo>` (GitHub mirror). For a mirror, GitHub stays the source of truth and pushes are forwarded to it, including checkpoint refs ([cli] `README.md`; `docs/development/checkpoint-implementation.md`, "Single checkpoint sync remote").
- **Server-side indexing of checkpoints.** The server reads pushed checkpoint refs (refs first, then the v1 branch) to populate sessions on the web and search; when a ref is deleted "removing indexed rows on entire.io is the backend's job when it observes the ref delete" ([cli] `docs/architecture/sessions-and-checkpoints.md`, "Deleting a Checkpoint"; `docs/architecture/ref-checkpoint-backend.md`).
- **Trails.** A Trail is a project-scoped unit of intent with one or more "Changes" (a branch in a repository). The CLI drives it over REST with ETags and idempotency keys, and streams events over SSE for `trail watch` ([cli] `docs/architecture/project-trails-cli.md`). "Project agents" are server-scheduled review agents; a self-hosted worker (`entire project agent serve`) polls for jobs with a service account and runs Claude Code locally in restricted mode ([cli] `docs/architecture/self-hosted-project-agents.md`).

What Entire's own blog and docs add about the backend:

- **Git server.** "internally named EntireDB", "a Git-compatible server we built using go-git". A cell is "one PostgreSQL database that holds refs and a set of EntireDB nodes which hold loose objects and packfiles", and "Every ref update is a compare-and-swap". On push the pack is staged on storage providers, "At least two providers in distinct availability zones must confirm", then it is validated, promoted, and the ref is swapped. Replication between cells is asynchronous with one writable home cell, using the open-source `git-sync`. Tested with Antithesis deterministic simulation ([site] https://entire.com/blog/a-git-forge-without-a-center).
- **Mirror pushes.** "A push to a mirror stores the objects in the cell, forwards the push to GitHub, and updates the local refs only if GitHub accepts the push" (same post). The GitHub App asks for Contents and Pull requests read/write among others ([docs] https://docs.entire.com/guides/repositories/github-app-access).
- **Hosts.** Cores at `https://{jurisdiction}.auth.entire.io`, region APIs such as `https://aws-us-east-2.api.entire.io`, and a `/.well-known/entire-federation` endpoint ([docs] https://docs.entire.com/guides/api/regions-and-routing).
- **Search pipeline.** A push produces events on an "event stream"; consumers chunk session logs and commit messages; chunks are "stored in turbopuffer" (BM25 and vector search in one query); the code index is stored in S3. Semantic search covers user prompts and assistant prose and leaves out tool-only turns ([site] https://entire.com/blog/introducing-agentic-search-for-code-and-context; [docs] https://docs.entire.com/guides/search/what-is-indexed).
- **Vendors** listed as subprocessors: AWS and Cockroach Labs (infrastructure), Cloudflare, Anthropic, OpenAI, Cohere and Turbopuffer (semantic search), Daytona and E2B (agent sandboxes), WorkOS (SSO), Stripe and Metronome (billing) ([site] https://entire.com/subprocessors). **Inference:** the "PostgreSQL" that holds refs may be CockroachDB, since Cockroach Labs is listed and no other database vendor is; no source says so.
- **Roles.** Organisation owner/admin/member; project and repository admin/writer/reader; mirror access follows GitHub collaborator permissions ([docs] https://docs.entire.com/guides/configuration/members-and-roles).

What the other open-source repositories reveal about the backend. These were read by a delegated reader; I re-checked the lines marked ✓ myself and relay the rest.

- **Internal service names** appear in comments: "entire-core (entiredb)", "entire-api" and "mirror-pipeline" share NATS plumbing ✓ (`entireio/go-nuts` @ `b7ebeaa21ca5`, `doc.go:35-37`). Named JetStream consumers there are `repoops`, `permswebhook`, `ingest`, `fanoutengine`. So the event stream between git core, API ingest and mirror fan-out is NATS JetStream. **Inference** from open-sourced helpers, not a published architecture statement.
- **Node discovery.** A cluster answers with an `X-Entire-Replicas` header naming per-node hosts ✓ (`entireio/forgemark` @ `654e95a18db7`, `internal/bench/endpoint.go:58`). GitHub mirrors "write-through to GitHub on every push" (same repo).
- **Server limits seen from a client.** "entire-server" accepts 25,000 ref updates per push, quarantines incoming packs, and applies ref updates by compare-and-swap (`entireio/git-sync` @ `83c2b667c59d`, `internal/gitproto/push.go`).
- **Cross-region auth.** A request to the wrong region gets HTTP 421 with `{home_core_url, jurisdiction}`; the client follows only hosts in `peer_auth_hosts` from `/.well-known/entire-federation` ✓; a foreign-region token gets `401 cross_juris_token_required` ✓ and is exchanged for a short-lived one (`entireio/auth-go` @ `f3d099d20e7b`, `crossjuris/`). Login JWT lasts about 8 hours, refresh token about 14 days (same repo, design doc).
- **CI auth.** `entireio/setup-entire` @ `582928eebdf6` exchanges a GitHub OIDC token (RFC 8693) at `https://us.auth.entire.io/oauth/token` for a service-account token exported as `ENTIRE_TOKEN`.
- **Signed ref log.** `entireio/entire-rsl` @ `6dc36c9b9de1` reads `refs/gittuf/reference-state-log` and checks hard-coded Entire root-of-trust and per-cluster signer fingerprints. **Inference:** the forge writes a signed RSL entry on each push.
- **Live session streaming.** `entireio/entire-stream` @ `6c65ee17f566` tails an agent transcript, redacts locally, and POSTs sequenced events to `{cellApi}/api/v0/repos/{repoId}/stream/sessions/…/events`.
- **Editor extensions hold no credentials or HTTP client.** They shell out to the CLI (`checkpoint explain --json`, `search --json`, `trail show --json`, `entire api --to cell …`) (`entireio/entire-vscode` @ `49e88b9fcb7b`, `entireio/entire-intellij` @ `591af29eac78`).

### 3.7a A real checkpoint repository

`entireio/cli-checkpoints` is the public store the CLI repo pushes its own checkpoints to. `git ls-remote` on 2026-12-07 showed about 4,800 refs of the form `refs/entire/checkpoints/<2-char shard>/<26-char ULID>`, the legacy `entire/checkpoints/v1` branch as default branch, and a few aggregate refs (`refs/entire/checkpoints/v1/{main,full}`, `v2/main`, `v2/full/…`). One sampled ref was a commit with one parent, message "Finalize transcript for Checkpoint: <id>", whose tree held `metadata.json` and `0/{metadata.json, prompt.txt, transcript.jsonl, full.jsonl, content_hash.txt}`. This matches the documented layout. The `v2/…` refs are not explained by the docs I read (the changelog mentions an abandoned "Checkpoints v1.1" effort); their meaning is **unverified**.

### 3.7b Continuous memory: entire-brain and entire-graph

Both are CLI plugins that run locally. Read by the delegated reader; ✓ marks lines I re-checked.

**entire-graph** (`entireio/entire-graph` @ `5400594834ce`, MIT; GitHub labels it C because of checked-in generated tree-sitter parsers):

- Parses the repository locally with tree-sitter and makes no network or model calls ✓ (`README.md:16`). 36 languages with semantic extraction.
- Stores a gzipped JSON snapshot plus a SQLite copy per cache key, in the plugin data directory, not in git. Tables: files, symbols, relations, externals. Edge kinds include CALLS, DEFINES, USES_TYPE, IMPORTS, EXTENDS, IMPLEMENTS and route handlers, each with a confidence label.
- Ranking is BM25 over bodies, identifiers, signatures and paths followed by graph expansion to callers and callees. No embeddings.
- CLI only (`query`, `def`, `explain`, `neighbors`, `impact`, `diff`); the README says there is no MCP server. `setup` writes `.entire/agent-guide.md` and agent hooks.
- The marketing figure "up to 71% fewer tokens" has no supporting data in the repository, according to the reader. **Unverified.**

**entire-brain** (`entireio/entire-brain` @ `1ecfec71e1c0`, MIT, Go):

- **Inputs:** checkpoint refs (enumerated with `git for-each-ref refs/entire/checkpoints/`, content read by shelling out to `entire checkpoint explain --json`), repository docs, and the graph.
- **Storage:** per-repo directory under the plugin data dir; facts in one JSON file; history and docs in SQLite FTS5.
- **No embeddings:** "Semantic (embedding) retrieval was removed" after an eval found BM25 matched or beat it ✓ (`README.md:307-312`).
- **Fact extraction ("distill")** does not call a model API. It spawns the user's own agent CLI headless (`codex exec …`, `claude --print …` with tools disabled, or local Ollama) and a second "reconcile" pass deduplicates against existing facts (`internal/cli/internal/base/agent_args.go`, `internal/cli/reconcile.go`).
- **Fact record:** content-addressed ID (hash of normalised text plus paths), `kind` (decision, invariant, gotcha, preference, convention, closed-negative), status, confidence, and provenance anchors (`session_id`, `commit`, `checkpoint_id`, `turn_id`, transcript line) (`factmerge/record.go`).
- **Agent access:** CLI commands (`brief`, `recall`, `query`), managed blocks in `AGENTS.md` / `CLAUDE.md`, and a Claude `PreToolUse` hook on edit tools that pushes relevant memory in, because agents rarely query it unprompted. The docs state Brain v0.5.1 has no MCP command ([docs] https://docs.entire.com/guides/brain/overview).
- **Hosted sync** is opt-in (`entire brain connect`): NDJSON fact upload and paged download at `{cell}/api/v1/brain/repos/{id}/facts`, using a token minted per sync with `entire auth token`. No conflict resolution; conflicting facts sit side by side (`internal/factsync/perfact.go`, `internal/cli/hosted_sync.go`). The server side ("brainstore") is closed.

### 3.8 Code base

- **Language and shape.** Go (go.mod says 1.27.4), one module `github.com/entireio/cli`, two binaries: `cmd/entire` and `cmd/git-remote-entire` ([cli] `go.mod`, `CLAUDE.md`).
- **Main packages** ([cli] `CLAUDE.md`, "Project map"):

  | Path | Role |
  | --- | --- |
  | `cmd/entire/cli/` | Cobra commands |
  | `cmd/entire/cli/agent/` | Agent integrations and the external protocol |
  | `cmd/entire/cli/strategy/` | Manual-commit strategy, git hook handlers, push |
  | `cmd/entire/cli/checkpoint/` | Persistent stores, IDs, push queue, redaction cache |
  | `cmd/entire/cli/session/` | Session state and phases |
  | `cmd/entire/cli/settings/` | Settings load, merge, trust gates |
  | `redact/` | Redaction engine |
  | `transcript/` | Public library for the compact transcript format |
  | `api/checkpoint/` | Public checkpoint metadata types |
  | `internal/entireclient/`, `internal/coreapi/` | Auth, API clients, discovery |
  | `internal/remotehelper/` | git remote helper protocol and transport |

- **Key dependencies** ([cli] `go.mod`): `spf13/cobra`; Charm `bubbletea`, `huh`, `lipgloss`, `glamour` for TUI; `go-git/go-git/v6` (pinned to a pre-release commit) alongside the git CLI; `betterleaks/betterleaks` and `lastpersonlabs/goredact`; `oklog/ulid`; `gofrs/flock`; `zalando/go-keyring`; `entireio/auth-go`; `ogen-go/ogen`; `posthog/posthog-go`; `denisbrodbeck/machineid`.
- **Mixed git access.** go-git for object and tree plumbing; the git CLI for checkout, reset, status and push, because go-git was found unsafe for some operations ([cli] `CLAUDE.md`, "Git and subprocess safety").
- **Tests** ([cli] `CLAUDE.md`, "Verification"; `e2e/README.md`): unit tests beside the code; integration tests in `cmd/entire/cli/integration_test/` that simulate hook invocations against temporary repositories; end-to-end tests in `e2e/` that drive real agents in tmux and cost money; and "Vogon", a deterministic fake agent used as a free CI canary on Linux and Windows across both storage backends. Source-scanning "guard" tests enforce safety rules. Tooling is `mise`, `golangci-lint`, a cognitive-complexity gate and a duplication check.
- **Release.** Homebrew cask, Scoop, install scripts, with a second download origin at `install.entire.com` read before GitHub ([cli] `docs/architecture/release-origins.md`).

## 4. Decomposition into independently buildable features

Ordered from the smallest useful core outward. The ordering and grouping are my proposal (**inference**); the "real implementation" pointers are facts. Stages 1 to 5 give a working local product for one agent. Each later stage is usable without the ones after it.

### Stage A: local capture for one agent

**1. Hook receiver and session state**

- Does: a CLI with `hooks <agent> <verb>` subcommands that read the agent's JSON payload on stdin, normalise it to an event, and keep one JSON state file per session with a phase (idle, active, ended).
- Learn: the agent's hook system (for Claude Code: SessionStart, UserPromptSubmit, Stop, SessionEnd and their payload fields); `git rev-parse --git-common-dir`; atomic file writes and file locking.
- Real: [cli] `cmd/entire/cli/hooks_cmd.go`, `lifecycle.go`, `agent/claudecode/lifecycle.go`, `session/state.go`, `session/phase.go`; `docs/architecture/claude-hooks-integration.md`.

**2. Hook installer (`enable` / `disable`)**

- Does: idempotently merges hook entries into the agent's settings file and removes them again, without clobbering the user's own hooks.
- Learn: JSON round-tripping that preserves unknown keys; idempotency markers; wrapping the command so a missing binary is a silent no-op.
- Real: [cli] `agent/claudecode/hooks.go`, `agent/hook_command.go`, `setup.go`.

**3. Turn tracking: which files did the agent touch**

- Does: at turn start records a baseline (untracked files, transcript position); at turn end derives touched files from the transcript and `git status`, hashes them, and copies the transcript to a local working directory.
- Learn: the agent's transcript format (JSONL, tool-use records); `git status --porcelain`, `git hash-object`; why blob hashes beat mtime.
- Real: [cli] `lifecycle.go` (`handleLifecycleTurnStart`, `handleLifecycleTurnEnd`), `strategy/manual_commit_git.go` (`SaveStep`), `strategy/touched_file_hashes.go`, `agent/claudecode/transcript.go`.

**4. Commit linking with a trailer**

- Does: `prepare-commit-msg` checks staged paths against touched files and appends `Entire-Checkpoint: <id>`; `commit-msg` strips it from otherwise-empty messages.
- Learn: git hook arguments and environment (`GIT_INDEX_FILE`); git trailer grammar and comment or scissors lines; chaining pre-existing hooks.
- Real: [cli] `strategy/hooks.go`, `strategy/manual_commit_hooks.go` (`PrepareCommitMsg`, `CommitMsg`), `trailers/trailers.go`, `strategy/content_overlap.go`.

**5. Checkpoint store: write a git tree on its own ref**

- Does: `post-commit` builds a tree (metadata, transcript, prompts) in memory, commits it as an orphan commit, and points `refs/<ns>/checkpoints/<shard>/<id>` at it.
- Learn: git object model (blob, tree, commit), plumbing (`hash-object -w`, `mktree`, `commit-tree`, `update-ref`) or a library such as go-git; ULIDs; ref sharding; compare-and-swap ref updates.
- Real: [cli] `checkpoint/refs_store.go`, `refs_naming.go`, `persistent_write.go`, `id/id.go`, `strategy/manual_commit_condensation.go`; `docs/architecture/ref-checkpoint-backend.md`.

**6. Read side: `list` and `explain`**

- Does: walks branch history, extracts trailers, reads the checkpoint tree, renders prompts and transcript.
- Learn: `git log` parsing; reading blobs from a ref without checkout; terminal rendering.
- Real: [cli] `explain.go`, `checkpoint/routing_store.go`, `strategy/common.go` (`ListCheckpoints`).

### Stage B: safe to share

**7. Redaction pipeline**

- Does: scrubs secrets from every byte before it enters a git object; per-line and stateless.
- Learn: Shannon entropy; secret-pattern rule sets (gitleaks-style); JSON-aware scanning that skips structural fields; fail-closed design; false-positive control.
- Real: [cli] `redact/`, `checkpoint/redact_cache.go`; `docs/security-and-privacy.md`.

**8. Push and fetch**

- Does: a `pre-push` hook pushes queued checkpoint refs, fast-forward only, to one chosen remote; reads fetch a missing ref on demand.
- Learn: refspecs; pre-push stdin protocol; non-fast-forward recovery by fetch and replay; never blocking the user's push; why transcripts must not follow every push target.
- Real: [cli] `checkpoint/pushqueue.go`, `strategy/manual_commit_push.go`, `strategy/push_common.go`, `strategy/checkpoint_sync_remote.go`, `checkpoint/remote/`.

**9. Resume**

- Does: restores a checkpoint's transcript into the agent's session directory and launches the agent's resume command.
- Learn: where each agent stores sessions and how it resumes them; relocation environment variables.
- Real: [cli] `resume.go`, `strategy/manual_commit_pending.go` (`RestoreLogsOnly`), `agent/resume_command.go`.

### Stage C: correctness under real git usage

**10. Partial commits, amend, rebase, squash, reset**

- Does: carry-forward of uncommitted agent files; `post-rewrite` remapping; trailer inheritance for squashes and redone commits.
- Learn: `post-rewrite` input; reflog; `SQUASH_MSG`; the many ways a commit message reaches the hook.
- Real: [cli] `strategy/manual_commit_redo.go`, `manual_commit_hooks.go` (`PostRewrite`), `docs/architecture/checkpoint-scenarios.md`, `docs/KNOWN_LIMITATIONS.md`.

**11. Concurrency: multiple sessions and worktrees**

- Does: several sessions per commit, sessions that edit other worktrees, process-ancestry attribution, zombie-session sweeps, `doctor` and `clean`.
- Learn: git worktrees and the common dir; process trees and PID-reuse guards; flock; detached background processes.
- Real: [cli] `strategy/session_identity.go`, `proclive/`, `strategy/worktree_*.go`, `session_sweep.go`, `doctor.go`.

**12. Settings layers and trust gates**

- Does: project, local and per-clone settings with rules about which layer may enable anything that executes code.
- Learn: threat model of a cloned repository's committed config; tracked versus untracked detection.
- Real: [cli] `settings/`, `docs/development/filesystem-safety.md`.

### Stage D: breadth

**13. Agent abstraction and more agents**

- Does: an `Agent` interface with optional capabilities; adapters per agent; a subprocess protocol for third-party agents.
- Learn: interface design by capability; each agent's hooks and transcript format.
- Real: [cli] `agent/agent.go`, `agent/capabilities.go`, `agent/external/`, `docs/architecture/agent-guide.md`, `docs/architecture/external-agent-protocol.md`; `entireio/external-agents`, `entireio/roger-roger`.

**14. Subagents and token accounting**

- Does: task records for subagents, materialised at commit; per-checkpoint token deltas.
- Learn: exactly-once completion under racing hooks; usage dedup by message ID.
- Real: [cli] `docs/architecture/sessions-and-checkpoints.md` ("Task Records"), `strategy/token_ledger.go`, `session/token_ledger.go`.

**15. Normalised transcript format and summaries**

- Does: converts each agent's native transcript to one compact JSONL format; optional LLM summary by invoking an installed agent CLI.
- Learn: streaming-fragment merging; format versioning; prompt isolation for untrusted transcript text.
- Real: [cli] `transcript/` and `transcript/README.md`, `cmd/entire/cli/summarize/`.

**16. Plugin system**

- Does: `tool-<name>` executables on `$PATH`, a git-hosted index, checksum-verified installs.
- Learn: kubectl/krew-style plugins; supply-chain checks; environment filtering.
- Real: [cli] `docs/architecture/external-commands.md`; `entireio/plugin-index`.

### Stage E: hosted service

**17. Accounts and CLI auth**

- Does: OAuth device and loopback flows, keyring token storage, service accounts and token exchange for CI.
- Learn: RFC 8628, PKCE, RFC 8693, OIDC federation with GitHub Actions.
- Real: `entireio/auth-go`; [cli] `login.go`, `auth/`, `internal/entireclient/`; `entireio/setup-entire`.

**18. Checkpoint ingest and web viewer**

- Does: a server that notices pushed checkpoint refs, parses the tree, stores session rows, and renders sessions beside commits.
- Learn: post-receive events or polling; an event queue; idempotent ingest keyed by ref and commit.
- Real: closed. Contract visible in [cli] `api/checkpoint/`, `transcript/README.md`, and the read-order notes in `docs/architecture/ref-checkpoint-backend.md`. An interim route is a GitHub App or webhook on an ordinary GitHub repository (**inference**).

**19. Search**

- Does: hybrid search over session prose and commit messages, plus code search.
- Learn: chunking; BM25 and vector retrieval; what to leave out of the index (tool output, thinking).
- Real: closed server; described in https://entire.com/blog/introducing-agentic-search-for-code-and-context. Client in [cli] `search_cmd.go`, `search_v4.go`. Benchmark in `entireio/searchmark`.

**20. Review surface (Trails) and evals**

- Does: a change object per branch with findings, gates, approvals and server-side merge; agents triggered on push that post findings.
- Learn: optimistic concurrency with ETags; idempotency keys; SSE; sandboxed agent execution; job claim and lease for self-hosted workers.
- Real: closed server. Client contract in [cli] `docs/architecture/project-trails-cli.md`, `docs/architecture/self-hosted-project-agents.md`, `project_trail_*.go`, `trail_*.go`; [docs] https://docs.entire.com/guides/trails/agents, `/gates`.

**21. Git hosting**

- Does: a smart-HTTP git server with compare-and-swap refs, replicated object storage, GitHub write-through mirroring, a custom remote helper, and regional cells.
- Learn: git wire protocol v2, pack format, remote helpers, quorum writes, cross-region replication. This is by far the largest item and is not needed for any earlier stage.
- Real: closed server, described in https://entire.com/blog/a-git-forge-without-a-center. Open pieces: [cli] `cmd/git-remote-entire/`, `internal/remotehelper/`; `entireio/git-sync`; `entireio/forgemark`.

**22. Memory layer**

- Does: a local code graph, and distilled facts with provenance back to checkpoints, pushed into agent context by hooks.
- Learn: tree-sitter; SQLite FTS5; content-addressed records; using a headless agent CLI as the model.
- Real: `entireio/entire-graph`, `entireio/entire-brain`. Depends only on stages 5 and 6, so it can be built before any hosted work.

## 5. Open questions and unknowns

**Could not verify**

- Anything inside the closed backend: EntireDB's storage engine, the schema behind sessions and trails, how mirror pushes authenticate to GitHub (user token or App token), how checkpoint refs are detected and indexed, how project agents are scheduled and sandboxed.
- Whether the ref database is PostgreSQL or CockroachDB (blog says PostgreSQL; subprocessor list names Cockroach Labs).
- NATS JetStream as the event bus: inferred from `go-nuts` comments, not stated on the site or docs.
- Whether `xet-go` is used in production. Nothing on the site mentions Xet.
- The "up to 71% fewer tokens" and "89× faster pushes" figures. They are Entire's own claims; the benchmark tools are open but I did not run them, and the 71% figure has no data in `entire-graph`.
- The current project-agent preset names (README says risk, confidence, drift, security, review; docs say Code review, Security review, Slop).
- The meaning of the `refs/entire/checkpoints/v2/…` aggregate refs in `cli-checkpoints`.
- The web app's actual screens. I did not sign in.
- Free-tier limits on storage, repositories or seats. None are stated.
- Co-founders other than Thomas Dohmke.
- Satellite-repo findings without a ✓ were read by a delegated reader and not re-checked line by line.

**Contradictions between sources**

- Marketing says "Sensitive data never leaves your machine" (https://entire.com/features/sessions); the docs and CLI say redaction is best effort and transcripts are pushed to the git remote.
- `entireio/external-agents`' README says to enable external agents in `.entire/settings.json`; the CLI honours that key only from an untracked `.entire/settings.local.json` ([cli] `docs/architecture/external-agent-protocol.md`). The CLI is authoritative.
- The `resume` help text mentions a git reset that the code no longer appears to perform (section 3.4).

**Worth researching next**

- The OpenAPI specs: [cli] `internal/coreapi/spec` and the docs API reference, for exact request and response shapes.
- The hosted entire-api contract for sessions (`/api/v1/repos/{repo_id}/sessions`) as used by the editor extensions.
- How Claude Code's hook payloads and transcript format have changed across versions, since the CLI carries many version-specific workarounds.
- Cost of the "full transcript in every checkpoint" choice on a long-lived repository (`cli-checkpoints` is about 5.5 GB after nine months).
- Whether a reduced design (trailer plus one ref per checkpoint plus a GitHub webhook) gets most of the value without a custom forge.
