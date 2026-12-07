# Language options for the capture CLI

Date researched: 2026-12-07

## Summary

Four options are realistic for our capture CLI: Go, Rust, TypeScript compiled with Bun, and TypeScript on Node. Python and Zig were checked and have no real case (section 9).

The evidence favours **Go**, for three reasons that are specific to this project and one that is general:

1. **The reference is in Go.** Entire's CLI is about 370,000 lines of Go plus about as many lines of Go tests. Every design question we will have is answered in Go, with go-git types in the answer. Any other language adds a translation step to every reading session, and we have to learn to read Go either way.
2. **go-git covers what the capture CLI writes** (blobs, trees, commits, refs, without a working-tree checkout), and Entire's repository documents exactly where it does not and what to do there (shell out to `git`). Entire also funds go-git's maintenance. No other option comes with a field guide like that.
3. **Distribution is the simplest of the four**: one statically linked binary per platform, cross-compiled from one machine with two environment variables, released with the same tool Entire uses (GoReleaser).
4. Go is the smallest language to learn of the three, with a short official path.

**Rust** is the credible alternative and the better choice if the goal is mainly "learn the language the git ecosystem is moving to": jj and gitoxide are Rust, and Git itself plans to make Rust mandatory in 3.0. The cost is a steeper language, a pure-Rust git library (gitoxide) that cannot push yet, and a harder cross-compile story. **TypeScript with Bun** is workable and is how Claude Code ships, but its git library has the smallest maintainer base, and the binary carries a whole JavaScript runtime. **TypeScript on Node** only works well if we accept "the user already has Node" as an install requirement, which is the thing OpenAI's Codex CLI gave as its first reason for leaving TypeScript.

In every option, the practical design is the same: **a library (or our own code) for writing objects, and the `git` executable for pushing, transactional ref updates and anything that must honour the user's git configuration.** Entire, jj, GitHub CLI and lazygit all shell out to `git` for at least the remote operations. So "which git library is complete" matters less than it first appears, and a version of the capture CLI that only shells out to `git` plumbing commands is possible in any language.

No published, like-for-like startup measurements across these languages were found from primary sources. What exists is listed in section 4. I ran no benchmarks.

The decision belongs to a separate ticket. Section 10 is a getting-started guide for Go, as the front-runner on this evidence.

### Sources and conventions

| Tag | Source | Version |
| --- | --- | --- |
| [cli] | https://github.com/entireio/cli (MIT), local read-only clone | commit `a1966955aaab05af2df4869d429de28570b76038`, 2026-12-04 |
| [how] | `docs/research/how-entire-works.md` in this repository | 2026-12-07 |
| URLs | official documentation, the projects' own repositories, and statements by their maintainers | fetched 2026-12-07 |

Paths after [cli] are relative to that repository's root. Release versions, dates and archive sizes come from each project's GitHub Releases metadata on 2026-12-07. A claim marked **Inference** is my reading, not something a source states. A claim marked **Unverified** is one I could not confirm from a primary source. Words such as checkpoint, session, transcript and checkpoint trailer are used as defined in `GLOSSARY.md`.

## 1. What the capture CLI demands of a language

From [how] sections 3.1, 3.4 and 3.8, the capture CLI has to:

- **Start, do a little, exit, very often.** It runs as a hook on every agent turn and on five git hooks (`prepare-commit-msg`, `commit-msg`, `post-commit`, `post-rewrite`, `pre-push`). Process startup is paid every time.
- **Read agent transcript files** (JSONL) and write JSON state files with file locking.
- **Write git objects and refs directly**: build a tree in memory, write an orphan commit, point a custom ref (`refs/entire/checkpoints/<shard>/<id>`) at it, without touching the working tree or the user's branch.
- **Read and write a checkpoint trailer** in commit messages.
- **Push refs** to a remote, using whatever authentication the user's git already has.
- **Ship as an installable binary** on macOS, Linux and, ideally, Windows.

## 2. Comparison table

| | Go | Rust | TypeScript + Bun | TypeScript + Node |
| --- | --- | --- | --- | --- |
| Git library for objects, trees, refs | go-git: pure Go, v5.19.4 stable, v6 in beta. Writes objects and refs; Entire builds checkpoints with it | gitoxide (`gix` 0.91): pure Rust, writes objects, trees, commits, refs. Or git2 (libgit2 bindings, C) | isomorphic-git 1.45: pure JS, `writeBlob`/`writeTree`/`writeCommit`/`writeRef` | same as Bun |
| Known gaps in that library | no reftable; ref updates do not take git's lock; no prefix ref iteration; partial-clone objects not fetched on demand (all documented by Entire) | `gix`: no push, no hooks, no reftable, no signed commits. git2: C build, own transport stack | no SSH transport listed; maintained by two volunteers doing review only; no trailer API | same as Bun |
| Push | go-git can push, but Entire shells out to `git push` | shell out to `git push` (jj does) | HTTP only through the library; shell out for the user's SSH and credential setup | same as Bun |
| Single binary | Yes, static by default | Yes; fully static on Linux needs a musl target | Yes, with the Bun runtime embedded | Experimental ("Active development") single executable application; otherwise needs Node installed |
| Cross-compilation | Set `GOOS`/`GOARCH`; no extra toolchain when cgo is off | `rustup target add` plus a linker for each target | `--target` flag, 8 targets | Possible for SEA with code cache and snapshot off |
| Published binary sizes (compressed release archives) | Entire 22–24 MB (two binaries); gh 14–15 MB; lazygit 7–8 MB | jj 11–12 MB | Bun runtime itself 40–54 MB zipped, embedded in every compiled binary | not measured; a SEA embeds the `node` binary |
| Startup, published | Official wording only: "immediate startup time". No official figure found | No official figure found | Bun docs: hello world 5.2 ms on Linux | Bun docs: hello world 25.1 ms on Linux (Bun's measurement of Node) |
| Release tooling | GoReleaser (Entire uses it): archives, checksums, Homebrew cask, Scoop | dist (formerly cargo-dist) v0.34: shell, PowerShell, npm, Homebrew, MSI installers. GoReleaser also builds Rust | GoReleaser lists a Bun builder and an npm publisher; or npm with per-platform binary packages | npm |
| Learning curve (**Inference**) | Lowest of the three | Highest: ownership and borrowing | Low if JavaScript is known; tooling choices add up | same |
| Official learning material | Tour of Go, How to Write Go Code, Effective Go | The Book, Rustlings, Rust by Example, Command Line Book | TypeScript Handbook, Bun docs | TypeScript Handbook, Node docs |
| Studying Entire's Go code (**Inference**) | Direct: same language, same library | Translate idioms and map go-git calls to `gix` | Translate idioms and map go-git calls to isomorphic-git | same |
| Who chose it | Entire, GitHub CLI, lazygit, Git LFS | jj, gitoxide, Codex CLI (moved from TypeScript), Git itself in part | Claude Code | Gemini CLI |

Each cell is sourced in the sections below.

## 3. Git support

### 3.1 The pattern everyone converges on: library plus `git`

Before the libraries, the most useful finding: none of the comparable tools relies on a library alone.

- **Entire** uses go-git "for most git operations, but with important exceptions" ([cli] `docs/development/git-safety.md`). Its own audit recommends: "Keep native Git for repository discovery, transactional refs, clean filters, general user-config/transport compatibility, hook-running operations, and diagnostics intended to show native Git's view" ([cli] `docs/development/git-cli-audit.md`, "Recommendation"). In the code: trees are encoded with go-git and stored with `Storer.SetEncodedObject` ([cli] `cmd/entire/cli/checkpoint/tree_build.go:123-130`); ref updates go through `git update-ref --stdin` ([cli] `cmd/entire/cli/gitrepo/refs.go:60-70`); pushes run `git push --no-verify --porcelain` ([cli] `cmd/entire/cli/checkpoint/remote/git.go:543`).
- **jj** reads and writes commits and refs with gitoxide ("The `GitBackend` … uses gitoxide to read and write commits and refs", https://docs.jj-vcs.dev/latest/technical/architecture/) and runs the `git` executable for fetch and push: "`git` is used for remote operations under the hood" (https://docs.jj-vcs.dev/latest/git-compatibility/). jj made that switch deliberately: 0.26.0 introduced it because it "fixes SSH bugs when interacting with Git remotes due to `libgit2`s limitations", 0.27.0 made it the default, "improving compatibility with Git fetches and pushes", and 0.30.0 removed the libgit2 path entirely (https://github.com/jj-vcs/jj/blob/main/CHANGELOG.md).
- **GitHub CLI** has no git library. Its `git/client.go` finds the binary with `safeexec.LookPath("git")` and runs it with `exec.CommandContext` (https://github.com/cli/cli/blob/trunk/git/client.go).
- **lazygit** likewise: "All communication to the git binary happens here" about `pkg/commands/git_commands` (https://github.com/jesseduffield/lazygit/blob/master/docs/dev/Codebase_Guide.md). Its `go.mod` has no go-git dependency (https://github.com/jesseduffield/lazygit/blob/master/go.mod).

What shelling out costs: one process spawn per call, text parsing of output, and a dependency on the installed git version. Entire's audit warns against assuming the library is faster: "eliminating one subprocess is not a win if the replacement walks the entire worktree or graph" ([cli] `docs/development/git-cli-audit.md`). What it buys: the user's credentials, SSH config, `insteadOf` rewrites, reftable and SHA-256 repositories all work because git itself is doing the work.

**Inference:** the capture CLI's whole write path can be done with git plumbing commands alone (`git hash-object -w`, `git mktree`, `git commit-tree`, `git update-ref`, `git push`), in any language. That is a legitimate first version, and it makes the library question a matter of speed and convenience, not of feasibility. A checkpoint with a few files needs a handful of spawns per commit, not per turn, because nothing is written to git between commits ([how] summary).

### 3.2 Checkpoint trailers

No option needs a library for trailers. Entire parses and formats them with its own small package using regular expressions ([cli] `cmd/entire/cli/trailers/trailers.go`). Git ships `git interpret-trailers` (https://git-scm.com/docs/git-interpret-trailers). Library support varies: go-git's `object` package has no trailer type or function (https://pkg.go.dev/github.com/go-git/go-git/v6/plumbing/object); gitoxide's status file lists "parse trailers" as not done under `gix-object` (https://github.com/GitoxideLabs/gitoxide/blob/main/crate-status.md); git2 has `message_trailers_strs` (https://docs.rs/git2/latest/git2/); isomorphic-git's API index has nothing for trailers (https://isomorphic-git.org/docs/en/alphabetic).

### 3.3 Go: go-git

- **What it is.** "A highly extensible Git implementation in pure Go", usable "at low level *(plumbing)* or high level *(porcelain)*", with pluggable storage including in-memory (https://github.com/go-git/go-git).
- **Maturity.** v5.19.4 is the latest stable release (2026-12-02). v6 is at `v6.0.0-beta.2` (2026-12-02), and the README on `main` documents the v6 import path. Entire pins a v6 pre-release commit ([cli] `go.mod` line 34). The README says the project "is backed by GitSight … and by Entire, which supports ongoing maintenance and development of new features".
- **Fit for our write path.** The API has `Tree.Encode`, `Commit.Encode` and the `Commit` fields we need (`Message`, `TreeHash`, `ParentHashes`) (https://pkg.go.dev/github.com/go-git/go-git/v6/plumbing/object). go-git's compatibility table marks the *commands* `commit-tree`, `write-tree` and `update-ref` as not supported (https://github.com/go-git/go-git/blob/main/COMPATIBILITY.md). **Inference:** that table tracks command equivalents, not the object API, because Entire does exactly those three things through the API (see 3.1).
- **Gaps, as documented by Entire** ([cli] `docs/development/git-safety.md`, `docs/development/git-cli-audit.md`, `CHANGELOG.md`):
  - A plain `git.PlainOpen` "fails outright" on reftable repositories and cannot follow object alternates; Entire wraps every open.
  - go-git's compare-and-swap ref update "does not take native Git's reference lock", which let a concurrent write be silently lost; Entire moved ref updates to `git update-ref --stdin` (`CHANGELOG.md` line 642).
  - No prefix-scoped ref iteration: "with 5,000 loose refs that measured about 400 ms against about 10 ms native". This matters to us because the default storage is one ref per checkpoint.
  - go-git v5 `Reset`/`Checkout` can delete ignored, untracked directories; Entire uses the CLI for those. We do not need checkout or reset ([how] 3.4, "Rewind does not exist any more").
  - Worktree status walks are slow enough that Entire budgets them.
  - Loose objects written through `SetEncodedObject` can accumulate and trigger `git gc --auto` ([cli] `docs/KNOWN_LIMITATIONS.md`).
  - go-git's table also says partial-clone objects "can't be fetched on demand" and merge is fast-forward only (COMPATIBILITY.md).
- **Reading these as a cost or a benefit.** The gaps are real, but each one comes with Entire's worked-out answer in Go. In any other language we would meet that library's gaps without a guide.

### 3.4 Rust: gitoxide (`gix`) and git2

- **gitoxide.** "A tasteful, lean, fast & safe pure Rust implementation of Git" (https://github.com/GitoxideLabs/gitoxide). Latest `gix` crate release is 0.91.0 (2026-11-22). It is pre-1.0: "A *major-zero crate* (`0.x`) may introduce breaking API changes in minor releases", which the README says "says nothing about its quality, completeness, or suitability for production use".
- **Fit for our write path.** `gix::Repository` has `write_blob`, `write_object`, `edit_tree`, `commit`, `commit_as`, `new_commit`, `reference`, `edit_reference` and `edit_references` (https://docs.rs/gix/latest/gix/struct.Repository.html). The status file marks "create new commit from tree", "edit trees efficiently and write changes back" and ref "create/update/delete with reflog" as done (https://github.com/GitoxideLabs/gitoxide/blob/main/crate-status.md).
- **Gaps.** The same status file lists as not done: `push`; hook discovery and execution; "Git 3.0 compatibility (`SHA-256`, `reftable`)"; signed commits and tags; partial clone. `SHORTCOMINGS.md` adds that V1-protocol fetches over stateful connections "may hang" (https://github.com/GitoxideLabs/gitoxide/blob/main/SHORTCOMINGS.md). So a Rust capture CLI on gitoxide must shell out to `git push`, as jj does.
- **git2.** "libgit2 bindings for Rust" (https://github.com/rust-lang/git2-rs). Its API lists `TreeBuilder`, `Commit` and `Reference` types and a trailer parser (https://docs.rs/git2/latest/git2/). **Unverified in this research:** that it can push; I believe libgit2 does, but did not confirm it on a doc page. The costs: it is a C library compiled into the build (the README says the libgit2 source is "included in the libgit2-sys crate" and built if no suitable system copy exists); network support needs the `https` and `ssh` features, with OpenSSL on Linux; and its `main` branch currently requires libgit2 `2.0.0-rc.1`. jj's experience with libgit2's SSH limitations (3.1) is the relevant warning for pushing through it. **Inference:** using git2 only for local object writing avoids the transport problems but keeps the C build, which complicates cross-compilation (section 5).

### 3.5 TypeScript: isomorphic-git, simple-git, nodegit

- **isomorphic-git.** "A pure JavaScript implementation of git for node and browsers!", which works by "modifying files in a \".git\" directory" and "aims for 100% interoperability with the canonical git implementation" (https://github.com/isomorphic-git/isomorphic-git). Latest release 1.45.3 (2026-12-06). The API has `writeBlob`, `writeTree`, `writeCommit`, `writeRef`, `readObject`, `push`, `fetch` and `packObjects` (https://isomorphic-git.org/docs/en/alphabetic).
- **Gaps.** The README's status section says the original author left and "the project is still maintained by two volunteers", who mainly review, so features depend on contributors. The documented clients are `fs` and `http`; no SSH transport appears in the API index or the README. **Unverified:** I found no page that states "SSH is not supported" in those words; I am inferring it from its absence. The FAQ says git protocol version 2 is "Not yet" supported (https://isomorphic-git.org/docs/en/faq). I found no statement on reftable, SHA-256, alternates or ref locking; **Unverified** either way.
- **simple-git.** "A light weight interface for running git commands in any node.js application" (https://github.com/steveukx/git-js), version 4.2.1 (2026-12-06). It is a wrapper over the `git` executable, so it is the shell-out route with types.
- **nodegit.** libgit2 bindings for Node. The repository is archived and its last release was v0.27.0 in 2020 (https://github.com/nodegit/nodegit). Not an option.

## 4. Startup time

Hooks run on every agent turn and every commit, so this was looked for specifically. **No primary source was found that measures Go, Rust, Bun and Node startup like for like.** I did not run benchmarks. What is published:

| Source | What it says | Caveat |
| --- | --- | --- |
| Go, official use-case page | "programs written in Go have an immediate startup time", compared to C or C++ (https://go.dev/solutions/clis) | Qualitative; no number |
| Go runtime docs | `GODEBUG=inittrace=1` prints per-package init time, the official way to measure our own binary (https://pkg.go.dev/runtime) | A tool, not a figure |
| Rust | Nothing found in official Rust documentation | **Inference:** an ahead-of-time compiled binary with no runtime to boot should be in the same class as Go or faster; unmeasured here |
| Bun docs | "The benchmark runs a Hello World script on Linux": `bun hello.js` 5.2 ms, `node hello.js` 25.1 ms; "On Linux, Bun starts 4x faster than Node.js" (https://bun.sh/docs/cli/run) | Vendor's own benchmark; hello world, not a CLI with dependencies |
| Bun compile docs | `--bytecode` makes "tsc start 2x faster"; one large CLI's cold start went from 1.0 s to 0.53 s (https://bun.com/docs/compiler/executables) | Shows that real JavaScript CLIs can sit in the hundreds of milliseconds |
| Node docs | Single executable applications can embed a V8 code cache or startup snapshot to cut startup (https://nodejs.org/api/single-executable-applications.html) | No figure given |
| Entire, own analysis | A plain `git commit` with no Entire hooks took "~25-30ms" on their test clone ([cli] `docs/architecture/commit-hook-perf-analysis.md`, marked historical) | Useful as the budget: a hook that costs more than this is slower than the commit it rides on |
| Entire, own audit | go-git ref enumeration, 5,000 loose refs: about 400 ms against about 10 ms for native git ([cli] `docs/development/git-cli-audit.md`) | Library behaviour can dominate language startup |

Reading of the table (**Inference**): the language's own startup is a few milliseconds for Go and Rust and for a trivial Bun script, and tens of milliseconds for Node. What the program does after starting (opening the repository, enumerating refs, parsing a large transcript) is likely to matter more than the language. Entire's history supports that: its hook latency fixes were about lock contention, ignored-directory walks and tree walks, not about Go ([cli] `CHANGELOG.md` lines 898 and 1700). TypeScript carries the most risk here, because every dependency imported at the top of the program is loaded on every hook.

## 5. Distribution: single binary, cross-compilation, size

**Go.** The linker "creates statically-linked binaries by default", and all binaries "include the Go runtime"; a hello world "weighs a couple of megabytes" (https://go.dev/doc/faq). Cross-compiling is setting `GOOS` and `GOARCH`: "In effect, you are always cross-compiling" (https://go.dev/doc/install/source). cgo "is disabled by default when cross-compiling" (https://pkg.go.dev/cmd/cgo), and go-git is pure Go, so no C toolchain is involved. Entire builds darwin, linux and windows for amd64 and arm64 with `CGO_ENABLED=0` and `-s -w` ([cli] `.goreleaser.yaml`). Published archive sizes: Entire v0.13.6 is 22.5–24.3 MB compressed for two binaries with a TUI, API clients and secret scanners; gh v2.106.1 is 14.3–15.4 MB; lazygit v0.67.0 is 7.1–7.8 MB. **Inference:** a capture-only CLI would be at the small end of that range.

**Rust.** `rustup target add` "only installs the Rust standard library for a given target" and "There are typically other tools necessary to cross-compile, particularly a linker" (https://rust-lang.github.io/rustup/cross-compilation.html). Linux targets link the C runtime dynamically by default except musl targets such as `x86_64-unknown-linux-musl`, which are static by default (https://doc.rust-lang.org/reference/linkage.html). The targets we would ship are Tier 1 (`aarch64-apple-darwin`, `x86_64-unknown-linux-gnu`, `aarch64-unknown-linux-gnu`, both Windows MSVC targets) or Tier 2 (`x86_64-apple-darwin`, the musl targets) (https://doc.rust-lang.org/rustc/platform-support.html). jj ships a musl Linux build; its v0.48.0 archives are 10.5–12.3 MB. **Inference:** in practice Rust projects build each platform on a matching CI runner instead of cross-compiling from one machine, which dist automates (section 6). With git2, a C compiler for every target joins the build.

**TypeScript + Bun.** `bun build --compile` "bundles all imported files and packages into the executable, along with a copy of the Bun runtime". Targets: linux x64 and arm64 (glibc and musl), windows x64 and arm64, darwin x64 and arm64. The docs give no size and say "Bun's binary is still way too big and we need to make it smaller"; an experimental `--trim` flag removes unused parts. macOS signing needs an entitlements file with JIT permissions (all from https://bun.com/docs/compiler/executables). The Bun runtime's own release archives are 39.8–54.4 MB zipped (bun v1.4.5). **Inference:** a compiled capture CLI would be at least about that size before trimming, several times the Go or Rust equivalent.

**TypeScript + Node.** Node's single executable application feature injects a bundled script into a copy of the `node` binary. In the Node 26 docs it is "Stability: 1.1 - Active development". Cross-platform generation works only with `useCodeCache` and `useSnapshot` off, which are the two startup optimisations. By default the bundled script can only load built-in modules, so dependencies must be bundled into one file first (https://nodejs.org/api/single-executable-applications.html). The other route is no binary at all: publish to npm and require Node on the user's machine.

## 6. Release tooling and install paths

- **GoReleaser** builds, archives, checksums and publishes. Its docs list builders for Go, Rust, Zig, Bun, Deno, Node.js and Python, and publishers including Homebrew casks, Scoop, npm and Winget; the Homebrew formula publisher is marked deprecated and the cask publisher is the current one (https://goreleaser.com/intro/, https://goreleaser.com/customization/homebrew_casks/). A Homebrew cask needs a tap repository and a token that can write to it. Entire's config uses GoReleaser Pro (`pro: true`) with `homebrew_casks`, `scoops`, macOS notarisation and a mirror to its own download origin ([cli] `.goreleaser.yaml`, `docs/architecture/release-origins.md`). **Inference:** the open-source edition is enough for archives, checksums and one cask; I did not check which of Entire's settings are Pro-only beyond the versioned cask names the docs flag.
- **Entire's install paths** are a Homebrew cask, `curl … | bash` and PowerShell install scripts, Scoop and `go install` ([cli] `README.md`, "Install").
- **dist** (formerly cargo-dist, v0.34.0, 2026-11-02) is the Rust-side equivalent: "dist distributes your binaries" (https://github.com/axodotdev/cargo-dist). It generates shell, PowerShell, npm, Homebrew and MSI installers (https://axodotdev.github.io/cargo-dist/book/installers/index.html) and the CI to build them. jj does not need it to be installable; `cargo install` is also available to anyone with a Rust toolchain.
- **npm** is the natural path for TypeScript and is also used to deliver native binaries. Claude Code's npm package "installs the same native binary as the standalone installer" through "a per-platform optional dependency such as `@anthropic-ai/claude-code-darwin-arm64`" (https://code.claude.com/docs/en/setup). The same trick is available to Go and Rust binaries through GoReleaser's npm publisher or dist's npm installer.
- **Signing.** macOS binaries downloaded outside Homebrew need signing and notarisation to run without a Gatekeeper prompt in every language. Entire's config comments record that when notarisation was silently skipped, the result was "ad-hoc-signed binaries that Gatekeeper kills on launch" ([cli] `.goreleaser.yaml`). This is a cost of shipping a release, not of any one language.

## 7. Learning curve and learning material

Statements about difficulty here are **Inference** unless quoted; the anchors are what each project says about itself.

- **Go.** The designers "tried to reduce clutter and complexity" and aimed for "the ease of programming of an interpreted, dynamically typed language with the efficiency and safety of a statically typed, compiled language"; memory is handled "through garbage collection, and garbage collection alone"; errors are ordinary return values, not exceptions (https://go.dev/doc/faq). lazygit's author calls Go "the one that's intended to be dead-easy to pick up" (https://jesseduffield.com/Lazygit-5-Years-On/). The official path is short: the Tour, How to Write Go Code, Effective Go (https://go.dev/doc/). What takes getting used to: explicit `if err != nil` everywhere, interfaces satisfied implicitly, and `context.Context` threaded through calls. Formatting, testing and dependency management are built into the `go` command, so there are few tooling decisions.
- **Rust.** "Ownership is Rust's most unique feature and has deep implications for the rest of the language. It enables Rust to make memory safety guarantees without needing a garbage collector" (https://doc.rust-lang.org/book/ch04-00-understanding-ownership.html). That is the learning cost: ownership, borrowing and lifetimes have to be understood before non-trivial programs compile. The official material is the strongest of the three: the Book, Rustlings exercises, Rust by Example, and a book specifically on command-line tools (https://www.rust-lang.org/learn). Cargo covers build, test and dependencies in one tool. A capture CLI is a gentle Rust project (no async needed, mostly files and bytes), but gitoxide's API leans on borrowed, zero-copy types, which is the harder end of the language for a newcomer.
- **TypeScript.** Easiest if JavaScript is already familiar. The cost is choices the language does not make: runtime (Node or Bun), bundler, test runner, module format, and how to become a binary. Bun removes most of them by bundling runtime, bundler and test runner (https://bun.com/docs). The official material is the TypeScript Handbook (https://www.typescriptlang.org/docs/handbook/intro.html).

## 8. Studying Entire's Go code while writing in another language

This section is **Inference** from the shape of Entire's code; the facts it rests on are cited.

- Entire's repository has roughly 370,000 lines of non-test Go and roughly 400,000 lines of Go tests (line count of [cli] at the commit above). The parts we will read most ([how] 3.8): `cmd/entire/cli/strategy/` (hook handlers), `cmd/entire/cli/checkpoint/` (stores, tree building), `cmd/entire/cli/session/`, `cmd/entire/cli/trailers/`, and the architecture documents.
- **Reading Go is required in every option.** The question is only whether we also write it.
- **Writing Go:** code can be compared line for line. go-git calls (`object.Tree`, `Storer.SetEncodedObject`, `plumbing.Hash`) mean the same in ours. Entire's tests are a specification we can run ideas against, and its "guard" tests and safety documents apply directly. The risk is the opposite one for a learning project: it becomes easy to copy instead of understand.
- **Writing Rust:** the architecture documents translate fine, since they describe behaviour, not Go. The code needs two mappings at once: Go idioms to Rust (error returns to `Result`, interfaces to traits, garbage-collected sharing to ownership) and go-git to `gix`, whose API is organised differently. Entire's workarounds for go-git gaps would not carry over; we would have to discover gitoxide's equivalents ourselves. Some gaps coincide (reftable, in both status files).
- **Writing TypeScript:** the idiom gap is smaller in some places (JSON handling) and larger in others (Go's synchronous file and process code becomes `async` throughout; file locking and process-ancestry checks rely on packages or native calls). go-git to isomorphic-git is again a re-mapping.
- A middle path exists in any language: follow Entire's design documents and on-disk formats, and treat its Go as the reference to consult when the documents run out.

## 9. What comparable tools chose, and why, in their own words

| Tool | Language | Git access | Stated reason |
| --- | --- | --- | --- |
| Entire CLI | Go | go-git plus `git` executable | **No public statement found** on why Go. It backs go-git (go-git README) |
| GitHub CLI | Go | `git` executable only | Maintainer mislav, 2021-09-17: the predecessor hub "was also implemented in Go" and "We've reused a bunch of that implementation"; "Go always worked quite well for us when writing CLIs and services at GitHub, so we felt no strong incentive to explore other approaches like Rust (which would also be a viable technology choice today if we were starting from scratch)" (https://github.com/cli/cli/discussions/4340) |
| lazygit | Go | `git` executable only | No reason for Go in the author's five-year retrospective; he notes surprise at "how big of a barrier the language of the project is in deciding whether somebody contributes" (https://jesseduffield.com/Lazygit-5-Years-On/). **Unverified:** a search result attributes to him, in an interview, that he chose Go in order to learn it; I did not read that interview |
| jj | Rust | gitoxide for objects and refs, `git` executable for fetch and push | **No public statement found** on why Rust. The move from libgit2 to a `git` subprocess is explained in its changelog (3.1) |
| gitoxide | Rust | is the library | Describes itself as "lean, fast & safe"; no further rationale looked for |
| Git itself | C, adding Rust | n/a | "Git will require Rust as a mandatory part of the build process" in Git 3.0; optional since 2.49, default-enabled in 2.55 (https://git-scm.com/docs/BreakingChanges). The page says the change may be deferred if the impact on distributions is significant |
| Codex CLI | Rust, rewritten from TypeScript | n/a | OpenAI, 2025-05-30: "Zero-dependency Install — currently Node v22+ is required, which is frustrating or a blocker for some users"; "Optimized Performance — no runtime garbage collection, resulting in lower memory consumption"; plus native sandboxing bindings and a wire protocol for extensions (https://github.com/openai/codex/discussions/1174) |
| Claude Code | TypeScript, compiled with Bun | n/a | Bun's author: "Claude Code ships as a Bun executable to millions of users" (https://bun.com/blog/bun-joins-anthropic, 2025-12-02). Anthropic's docs confirm a native binary that "does not itself invoke Node" but do not name Bun (https://code.claude.com/docs/en/setup) |
| Gemini CLI | TypeScript on Node | n/a | A maintainer, 2025-10-01: "The decision was ultimately made for complex reasons including the Gemini Model just being better at typescript"; the same comment says Go was seriously considered and prototyped (https://github.com/google-gemini/gemini-cli/discussions/2007) |

Go's own use-case page adds Git LFS, Hugo, Stripe CLI and Kubernetes tooling as Go CLIs, quoting Hugo's author: "The single binary takes most of the pain out of installation and upgrades" (https://go.dev/solutions/clis).

Two patterns (**Inference**): tools that sit next to git and mostly orchestrate it chose Go and shell out; tools that reimplement git's internals chose Rust. And the two agent CLIs that started in TypeScript both ended up shipping native binaries, one by rewriting in Rust and one by compiling with Bun, because "install Node first" was a barrier. Our capture CLI is in the first group by function, and it shares the second group's install constraint.

### Python and Zig

- **Python.** A pure-Python git implementation exists (Dulwich 1.2.22, https://github.com/jelmer/dulwich). The problems are the two things this CLI needs most. **Inference, not sourced to a measurement:** CPython has no official single-binary output, so distribution means requiring Python or using a third-party bundler, and interpreter startup is paid on every hook. No comparable tool in the table chose it. No real case.
- **Zig.** The latest release is 0.17.1 (2026-11-02) and there is no 1.0 (https://ziglang.org/download/). I found no maintained git library for it (**Unverified**, not searched exhaustively). A pre-1.0 language with a shell-out-only git story is a harder way to get what Go and Rust already give. No real case.

## 10. Getting started with the front-runner: Go

This section assumes the decision goes to Go. It is a path, not a decision.

### 10.1 Official learning path

In this order, all from https://go.dev/doc/:

1. **A Tour of Go** (https://go.dev/tour/): the whole language in the browser, a few hours.
2. **Tutorial: Getting started** and **Tutorial: Create a module** (https://go.dev/doc/tutorial/getting-started, https://go.dev/doc/tutorial/create-module): install, `go mod init`, `go run`, `go test`.
3. **How to Write Go Code** (https://go.dev/doc/code): modules, packages, the `go` command, a first test.
4. **Effective Go** (https://go.dev/doc/effective_go): idioms. Read once now, again after the first thousand lines.
5. **Tutorial: Getting started with fuzzing** (https://go.dev/doc/tutorial/fuzz): useful later for the trailer and transcript parsers.
6. Reference when needed: the standard library (https://pkg.go.dev/std), the FAQ (https://go.dev/doc/faq), the spec (https://go.dev/ref/spec).

The Go site also recommends Go by Example (https://gobyexample.com/) and the book *The Go Programming Language* (https://www.gopl.io/) on its learning page (https://go.dev/learn/).

Then read real code that does our job: Entire's `cmd/entire/cli/trailers/trailers.go` (small, self-contained) before `cmd/entire/cli/checkpoint/tree_build.go` (go-git plumbing).

### 10.2 Project layout conventions

The official guidance is "Organizing a Go module" (https://go.dev/doc/modules/layout):

- A command is a directory with `package main`. For one binary, that can be the module root.
- "It's recommended to keep packages in `internal` as much as possible", because other modules cannot import them, so "we're free to refactor".
- With more than one command or a mix of commands and importable packages, "A common convention is placing all commands in a repository into a `cmd` directory".
- Tests live beside the code as `name_test.go`.

A layout that follows the guidance and mirrors Entire's package names, so the two can be read side by side (**Inference**, a suggestion):

```
go.mod
cmd/<binary>/main.go        # thin: parse args, call internal packages
internal/hooks/             # agent and git hook handlers
internal/session/           # session state files
internal/transcript/        # reading agent transcripts
internal/checkpoint/        # building and storing checkpoints
internal/trailers/          # the checkpoint trailer
internal/gitx/              # every call to the git executable, in one place
```

Entire puts everything under `cmd/entire/cli/` with a few public packages at the root ([how] 3.8). GitHub CLI documents `cmd/` for binaries, `pkg/cmd/<command>/` for each command, `internal/` for private packages and a `git/` package for git access (https://github.com/cli/cli/blob/trunk/docs/project-layout.md). Keeping all `git` subprocess calls in one package, as gh and lazygit do, is the convention worth copying from the start.

### 10.3 Test tooling

- **`go test` and the `testing` package** are built in (https://pkg.go.dev/testing): unit tests, table-driven tests (which gh's layout document recommends), benchmarks, fuzzing, `t.TempDir()` for throwaway repositories, and the `-race` detector.
- **Integration tests against real temporary repositories** are how Entire tests hooks: tests "simulate hook invocations against temporary repositories" behind an `integration` build tag ([how] 3.8; [cli] `mise.toml`, task `test:integration`).
- **testscript** (https://pkg.go.dev/github.com/rogpeppe/go-internal/testscript) runs a CLI through script files with expected output. GitHub CLI's acceptance tests are "built on top of the go-internal/testscript package" (https://github.com/cli/cli/blob/trunk/acceptance/README.md). It suits "run `git commit`, then assert the checkpoint ref exists".
- **testify** (https://github.com/stretchr/testify) for assertions; Entire depends on it ([cli] `go.mod`). Optional.
- **gotestsum** (https://github.com/gotestyourself/gotestsum) for readable test output; Entire runs its tests through it ([cli] `mise.toml`). Optional.
- **golangci-lint** (https://golangci-lint.run/) aggregates linters; Entire pins it in `mise.toml`. `gofmt` and `go vet` ship with Go.

### 10.4 Key libraries

| Need | Library | Notes |
| --- | --- | --- |
| Commands and flags | `spf13/cobra` (https://github.com/spf13/cobra) | Used by Entire and gh; listed on Go's CLI page. The standard library `flag` package (https://pkg.go.dev/flag) is enough for a first version with a handful of hook subcommands |
| Git objects, trees, refs | `go-git/go-git` (https://github.com/go-git/go-git, API at https://pkg.go.dev/github.com/go-git/go-git/v6) | Choice to make: v5 (stable) or v6 (beta, what Entire uses and what the README documents). Read [cli] `docs/development/git-safety.md` before using it for anything beyond writing objects |
| Calling `git` | `os/exec` (https://pkg.go.dev/os/exec) | For `update-ref`, `push`, repository discovery. Always pass arguments separately and a `context` with a timeout |
| JSON and JSONL | `encoding/json` (https://pkg.go.dev/encoding/json), `bufio` (https://pkg.go.dev/bufio) | Transcripts and session state |
| Logging | `log/slog` (https://pkg.go.dev/log/slog) | Standard library; Entire logs with it ([cli] `docs/security-and-privacy.md` mentions `slog.Warn`) |
| File locks | `gofrs/flock` (https://github.com/gofrs/flock) | Entire uses it for the push queue ([how] 3.4, 3.8) |
| Checkpoint IDs | `oklog/ulid` (https://github.com/oklog/ulid) | Entire's new checkpoint IDs are ULIDs ([how] 3.4) |
| Release | GoReleaser (https://goreleaser.com/quick-start/) | `goreleaser init`, then `goreleaser release --snapshot --clean` to try a release locally without publishing |
| Tool versions | mise (https://mise.jdx.dev/) | Optional; Entire pins Go and linters with it ([cli] `mise.toml`) |

TUI libraries (Charm's bubbletea and friends), keyring, API clients and telemetry are in Entire's `go.mod` but belong to parts of the product outside the capture CLI's first stages ([how] section 4).

### 10.5 A first week, concretely

**Inference**, a suggestion sized for someone new to Go:

1. Tour of Go, then the two tutorials.
2. Write `internal/trailers` with table-driven tests: parse and add a checkpoint trailer. Compare with Entire's.
3. Write a function that, given a temporary repository, writes one blob, one tree, one orphan commit and one ref under `refs/entire/checkpoints/`, first by shelling out to git plumbing, then with go-git. Verify both with `git cat-file -p` and `git for-each-ref`. This is the core of the capture CLI and exercises both git routes.
4. Wire it to a `post-commit` hook in a scratch repository.
5. Run `goreleaser release --snapshot --clean` once to see what a release is made of.

## 11. What could not be verified

- No like-for-like startup measurements for Go, Rust, Bun and Node from a primary source. The Bun and Node figures are Bun's own hello-world benchmark. A measurement on our own machine, with our own hook, is the only way to settle it.
- No public statement from Entire or from jj's maintainers on why they chose Go and Rust.
- lazygit's author's reason for choosing Go rests on an interview I did not read.
- isomorphic-git's lack of SSH is inferred from its documented clients, not from an explicit statement. Its behaviour on reftable, SHA-256 repositories, alternates and concurrent ref updates is unknown to me.
- Whether gitoxide's `gix-object` can already parse trailers despite the unchecked box in its status file. It does not matter for the decision (3.2).
- Uncompressed binary sizes. The figures given are compressed release archives, and Entire's contains two binaries.
- The size of a Bun-compiled capture CLI; only the size of the Bun runtime's own archive is known.
- Which features of Entire's GoReleaser configuration need the paid edition.
- How go-git v5 and v6 differ for our write path. Entire's documents name some bugs as v5-specific, and Entire runs a v6 pre-release, so the stable/beta choice needs a short look when the first code is written.
- The learning-curve comparison is judgement, anchored to what each language says about itself. It was not measured and depends on the developer's background.
