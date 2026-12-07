# Release practice

Date researched: 2026-12-07

## Summary

This document answers one question: how do well-run open-source CLIs handle releases and project hygiene, and what does a brand-new project need before its first release? It reads the actual repository files of Entire's CLI and of GitHub CLI, jj and ripgrep (with gum and uv as shorter side cases), plus the official docs of the tools they use.

The short answer:

- All four projects use three-number versions, cut a release from a git tag, and build the binaries on GitHub Actions rather than on a maintainer's laptop. Beyond that they differ a lot, and the differences track team size and budget, not quality.
- Three of the four write the changelog by hand. Only GitHub CLI generates release notes from merged pull requests. None of the four uses Conventional Commits or release-please for the main changelog.
- Every project publishes SHA-256 checksums. GitHub CLI and ripgrep add GitHub build-provenance attestations (one extra workflow step). Entire and GitHub CLI pay for Apple and Microsoft code signing. Only the Charm tooling behind gum signs with cosign and ships SBOMs.
- Homebrew is the main install path on macOS everywhere. Established tools are in Homebrew's core repository, which a new project cannot enter (it needs 225 stars when the author submits it). Entire uses its own tap, which is the route open to us.
- For a first release the minimum is small: a licence, a README, a version scheme, a hand-written changelog, CI on every pull request, one tag-triggered release workflow that produces archives and checksums, a security contact, and branch protection. Code signing, an install script, a nightly channel, SBOMs and Homebrew core can all wait.
- The language choice mostly changes which release tool is used (GoReleaser for Go, cargo-dist or a hand-written matrix for Rust, npm publishing for TypeScript) and one tag rule: Go requires tags to start with `v`.

The first-release checklist is in [section 9](#9-first-release-checklist).

### Sources and citation conventions

Each repository was shallow-cloned on 2026-12-07 and only read. Paths after a tag are relative to that repository's root at the commit below.

| Tag | Repository | Language, licence | Commit read |
| --- | --- | --- | --- |
| [entire] | https://github.com/entireio/cli | Go, MIT | `a1966955aaab05af2df4869d429de28570b76038` |
| [gh] | https://github.com/cli/cli | Go, MIT | `a62be38a08cb820b6d771839521e00dc97753706` |
| [jj] | https://github.com/jj-vcs/jj | Rust, Apache-2.0 | `d089f6580d827c3f2196c245194b1432078d873b` |
| [rg] | https://github.com/BurntSushi/ripgrep | Rust, Unlicense or MIT | `3e85c6c148fdce38a99ceeb9d2780dc7b03b4a4f` |
| [gum] | https://github.com/charmbracelet/gum | Go, MIT | `b4a8eceee6552a61d683934ff736b998e3d4c80b` |
| [charm-meta] | https://github.com/charmbracelet/meta (shared release config that gum includes) | n/a | `28b2b9903a309c7119db063328f8d1c46f3e064c` |
| [uv] | https://github.com/astral-sh/uv | Rust, MIT or Apache-2.0 | `ca7d3f4d74efde743035ee05581b0f099d83d1b9` |

To turn a citation into a permalink: `https://github.com/<owner>/<repo>/blob/<commit>/<path>`.

Official tool docs are cited by URL, all fetched 2026-12-07.

Claims are marked **Inference** where they are my reading and not stated by a source, **Recommendation** where they are my advice for this project, and **Unverified** where I could not confirm them. Section 10 lists everything unverified in one place.

In this document "release" means a published, installable version of the CLI, as in `GLOSSARY.md`. GitHub CLI calls its release workflow "Deployment"; that is their word, not ours.

## 1. The four case studies at a glance

| | Entire | GitHub CLI | jj | ripgrep |
| --- | --- | --- | --- | --- |
| Latest version seen | 0.13.6 | 2.x | 0.48.0 | 16.0.0 |
| Tag format | `v0.13.6` | `v2.100.0` | `v0.48.0` | `16.0.0` (no `v`) |
| Changelog | Hand-written `CHANGELOG.md` | None in repo; notes generated from merged pull requests | Hand-written, one small file per change, compiled at release | Hand-written `CHANGELOG.md` |
| What starts a release | Pushing a `v*` tag | A maintainer runs a script that starts a workflow | A maintainer publishes a GitHub Release in the web UI | Pushing an `x.y.z` tag |
| Build tool | GoReleaser Pro | GoReleaser (build only) plus shell scripts | Plain `cargo build` in a matrix | Plain `cargo build` in a matrix |
| Checksums | `checksums.txt` | `gh_<version>_checksums.txt` | None in the workflow | One `.sha256` file per archive |
| Provenance attestation | No | Yes | No | Yes |
| OS code signing | macOS signed and notarized | macOS and Windows signed, Linux packages GPG-signed | No | No |
| Homebrew | Own tap (cask) | Homebrew core | Homebrew core | Homebrew core |

Sources for each cell are given in the sections below.

## 2. Versioning and changelogs

### 2.1 Semantic versioning in plain terms

Semantic Versioning ("semver") is a convention for version numbers of the form MAJOR.MINOR.PATCH. The spec says a version "MUST take the form X.Y.Z where X, Y, and Z are non-negative integers" (https://semver.org/, item 2). After 1.0.0 the rules are: bump PATCH for backward-compatible bug fixes, MINOR for backward-compatible new features, MAJOR for breaking changes (items 6 to 8). The problem it solves: a user can tell from the number alone whether an upgrade might break them.

Three details matter for a new project:

- **Before 1.0 the rules are loose.** "Major version zero (0.y.z) is for initial development. Anything MAY change at any time" (item 4). The FAQ advises: "start your initial development release at 0.1.0 and then increment the minor version" for each later release.
- **Pre-releases use a hyphen.** "A pre-release version MAY be denoted by appending a hyphen and a series of dot separated identifiers" (item 9), for example `1.2.3-rc.1`. Tools rely on this: both Entire and GitHub CLI decide "is this a pre-release?" by looking for a hyphen in the tag ([entire] `.github/workflows/release.yml` lines 65-73; [gh] `.github/workflows/deployment.yml` lines 441-443).
- **The `v` is not part of the version.** The semver FAQ says `v1.2.3` "is not a semantic version"; the `v` is a common tag-name prefix. A git **tag** is a permanent name for one commit, and release tools read the version from it.

### 2.2 What the projects do

- **Entire** is pre-1.0 and says it follows semver ([entire] `CHANGELOG.md` lines 5-6). Tags are `v` plus the version; the release workflow triggers on `v*` ([entire] `.github/workflows/release.yml` lines 10-12). Its changelog has 53 release entries from 0.4.2 (2026-02-10) to 0.13.6 (2026-12-02), and the six most recent are 1 to 14 days apart ([entire] `CHANGELOG.md` headings). **Inference**: they release roughly weekly and use the minor number for larger steps and the patch number for everything else.
- **GitHub CLI** is post-1.0. Its rule is short: "Feature releases should bump up the minor version number. Breaking releases should bump up the major version number. These should generally be rare" ([gh] `docs/releasing.md`). The workflow rejects any tag that is not `vX.Y.Z` or `vX.Y.Z-suffix` before building anything ([gh] `.github/workflows/deployment.yml` lines 38-49).
- **jj** is pre-1.0 at 0.48.0, releases monthly, and handles the "anything may change" freedom with an explicit promise: a removed command or option first gets a deprecation warning and is removed six releases later, and the on-disk format stays backward compatible for at least a year ([jj] `docs/contributing.md`, "Deprecations and Removals"). This is a useful pattern: semver permits breaking changes before 1.0, but a written deprecation period is what users actually need.
- **ripgrep** tags without a `v` (`16.0.0`); its workflow only triggers on tags matching `[0-9]+.[0-9]+.[0-9]+` and fails if the tag does not equal the version in `Cargo.toml` ([rg] `.github/workflows/release.yml` lines 4-7 and 36-43). That equality check is worth copying in any language: it stops a release whose binary reports a different version from its tag.

**Language note (Go).** Go's module system requires the `v`: "Each version starts with the letter `v`, followed by a semantic version", and from major version 2 the module path must end in `/v2` (https://go.dev/ref/mod). So a Go project should tag `vX.Y.Z`. Rust and npm take the version from `Cargo.toml` or `package.json`; the tag format is free, and `v`-prefixed is the more common choice among the projects read here (jj uses it, ripgrep does not).

### 2.3 Changelog approaches

A **changelog** is "a file which contains a curated, chronologically ordered list of notable changes for each version of a project" (https://keepachangelog.com/en/1.1.0/). The Keep a Changelog convention adds: newest version first, a date per version, changes grouped under `Added`, `Changed`, `Deprecated`, `Removed`, `Fixed`, `Security`, and "Keep an `Unreleased` section at the top to track upcoming changes". It also warns: "Using commit log diffs as changelogs is a bad idea: they're full of noise."

There are four approaches in use. The first three appear in the case studies.

1. **Hand-written file, edited in the same pull request as the change.** Entire does this. Its `CHANGELOG.md` cites Keep a Changelog and semver, uses `Added` / `Changed` / `Fixed` plus its own `Housekeeping` and `Thanks` sections, and each entry is a full sentence written for users with a link to the pull request ([entire] `CHANGELOG.md` lines 1-40). The release workflow then cuts the section for the tagged version out of the file with `awk` and uses it as the GitHub Release notes; if the section is missing the release fails ([entire] `.github/workflows/release.yml` lines 75-83). That failure is the useful part: nobody can release without writing the notes. ripgrep also hand-writes its changelog and copies the section into the release by hand ([rg] `RELEASE-CHECKLIST.md` lines 10 and 38).
2. **Changelog fragments.** jj asks each contributor to add one small Markdown file under `changelog/feature/`, `changelog/fix/`, `changelog/breaking/` and so on, instead of editing `CHANGELOG.md`. At release time a script compiles the fragments into a new section and deletes them, and a maintainer copy-edits the result ([jj] `changelog/README.md`; [jj] `docs/releasing.md`, "Update changelog"). The problem it solves is merge conflicts: when many pull requests all edit the top of one file, they collide. CI checks the fragments ([jj] `.github/workflows/ci.yml`, job `check-changelog`). This is worth it for a busy project and overkill for one maintainer.
3. **Generated from merged pull requests.** GitHub CLI keeps no changelog file. Its release command passes `--generate-notes` ([gh] `.github/workflows/deployment.yml` lines 435-440), which uses GitHub's feature that lists merged pull requests, contributors and a full-diff link, optionally grouped by label through a `.github/release.yml` file (https://docs.github.com/en/repositories/releasing-projects-on-github/automatically-generated-release-notes). It costs nothing, but the notes are only as good as the pull request titles. Charm's shared GoReleaser config does a similar thing from commit messages, grouping by `feat` and `fix` prefixes ([charm-meta] `goreleaser-full.yaml`, `changelog:` section).
4. **Conventional Commits plus release-please.** Conventional Commits is a commit-message format (`<type>[optional scope]: <description>`) in which `fix` means a patch release, `feat` a minor release, and `!` or `BREAKING CHANGE` a major one (https://www.conventionalcommits.org/en/v1.0.0/). release-please is a bot that reads those messages and "automates CHANGELOG generation, the creation of GitHub releases, and version bumps"; it keeps an always-open "release PR", and merging that pull request tags the release (https://github.com/googleapis/release-please). It "does not handle publication to package managers", so it would still hand over to GoReleaser or similar. **None of the projects read here uses it**, and jj says outright "We don't use Conventional Commits" ([jj] `docs/contributing.md` line 62).

**Recommendation**: start with approach 1 (hand-written, Keep a Changelog format, an `Unreleased` section at the top, release workflow fails if the version's section is missing). It teaches the most, needs no tooling, and is what Entire itself does.

## 3. The release pipeline, step by step

A **release pipeline** is the automated sequence that turns a commit into downloadable files. A **workflow** is a YAML file under `.github/workflows/` that GitHub Actions runs on an event such as a tag push. An **artifact** is any file the pipeline produces for users: an archive, a checksum file, an installer.

Why automate at all: a release built on a laptop depends on what happens to be installed there and cannot be repeated or audited. A workflow is the written, reviewable definition of "how a release is made".

### 3.1 Entire: tag push, GoReleaser does almost everything

**GoReleaser** is a release tool for Go: one config file (`.goreleaser.yaml`) describes what to build and where to publish. Entire uses the paid Pro edition ([entire] `.goreleaser.yaml` lines 1-3). The steps:

1. A maintainer pushes a tag `vX.Y.Z` (or starts the workflow by hand with a version) ([entire] `.github/workflows/release.yml` lines 3-12).
2. The job checks out the full history at that tag (`fetch-depth: 0`) and installs Go at the version named in `go.mod` (lines 41-52). GoReleaser's docs say the full history "is required for GoReleaser to work properly" (https://goreleaser.com/ci/actions/).
3. It mints a short-lived token for a GitHub App so it can write to two other repositories, `homebrew-tap` and `scoop-bucket` (lines 54-63). The built-in `GITHUB_TOKEN` cannot do that: it "is limited to the repository containing your workflow" (https://goreleaser.com/ci/actions/).
4. It decides stable or pre-release from the hyphen (lines 65-73), then extracts the release notes from `CHANGELOG.md`, failing if absent (lines 75-83).
5. GoReleaser runs ([entire] `.github/workflows/release.yml` lines 124-145), following `.goreleaser.yaml`:
   - builds for macOS, Linux and Windows on amd64 and arm64, six targets, with the version and commit stamped into the binary through `-ldflags -X` ([entire] `.goreleaser.yaml` lines 11-36);
   - signs and notarizes the macOS binaries (lines 66-84);
   - packs each target as `entire_<os>_<arch>.tar.gz` (`.zip` on Windows) with shell completions, `LICENSE` and `README.md` (lines 86-113);
   - writes `checksums.txt` (lines 137-138);
   - creates the GitHub Release and uploads everything (lines 182-183);
   - commits an updated Homebrew cask to the tap repository and a Scoop manifest to the bucket repository (lines 185-291);
   - posts to Discord for stable releases (lines 293-297).
6. A separate step checks that the macOS binaries really were signed, because GoReleaser only warns when signing is skipped (workflow lines 147-173). **Inference**: this step exists because that failure happened to them once; the config comment at `.goreleaser.yaml` lines 68-72 describes the exact misconfiguration.
7. If any job fails, a Slack message is sent (lines 251-281).

Entire also runs a **nightly channel**: a scheduled workflow at 06:00 UTC creates a tag like `v0.13.7-nightly.202612070600.abc1234` if there are new commits, and that tag push runs the same release workflow as a pre-release ([entire] `.github/workflows/nightly.yml`; [entire] `scripts/create-nightly-tag.sh` lines 4-8). One pipeline, two channels.

Two details show the kind of care a mature pipeline accumulates. Builds are made byte-for-byte repeatable by pinning file timestamps to the commit time, so that re-running a release cannot produce archives whose checksums differ from already-published ones ([entire] `.goreleaser.yaml` lines 24-30). And all third-party actions are pinned to a full commit hash with the version as a comment (for example `actions/checkout@3d3c42e... # v7.0.1`), which GitHub's hardening guide recommends: "Pin references to actions to a commit SHA" (https://docs.github.com/en/actions/reference/security/secure-use).

### 3.2 GitHub CLI: a manually started, approval-gated workflow

1. A maintainer runs `script/release vX.Y.Z` locally, which starts the `Deployment` workflow; "Deployment workflow requires maintainer approval to run" ([gh] `docs/releasing.md`). The workflow has no tag trigger, only `workflow_dispatch` (a manual start) with inputs for tag name, environment, and a `dry_run` flag that defaults to true ([gh] `.github/workflows/deployment.yml` lines 13-35).
2. The tag name is validated (lines 38-49).
3. Three jobs build in parallel on Linux, macOS and Windows runners, because signing needs each vendor's own tools: Apple `codesign` and notarization on macOS (lines 108-189), Azure code signing on Windows (lines 220-309). Each job creates the tag only locally so the version is embedded, without pushing it (lines 70-75). GoReleaser is used just to build and archive, pinned to an exact version (lines 63-69).
4. A final `release` job gathers the three sets of files, GPG-signs the RPM packages (lines 372-389), creates a build-provenance attestation (lines 390-395), builds the apt and yum package repositories (lines 396-422), writes the checksum file and runs `gh release create ... --generate-notes`, which creates the tag on GitHub at that moment (lines 423-446), then publishes the package repositories and manual pages to the project website (lines 447-465).

The idea worth taking from this is the **dry run**: the whole pipeline can be exercised without publishing. GoReleaser offers a local version of that, `goreleaser release --snapshot --clean`, which builds everything "without publishing" (https://goreleaser.com/quick-start/).

### 3.3 jj: release created by hand, binaries attached by a workflow

1. A release pull request updates `CHANGELOG.md` and the version in `Cargo.toml` and is reviewed and merged like any other ([jj] `docs/releasing.md`).
2. A maintainer drafts a GitHub Release in the web UI, types the new tag `v0.<n>.0`, picks the merged commit, pastes the changelog section and clicks "Publish release" (same file).
3. Publishing triggers the workflow (`on: release: types: [published]`), which builds six targets in a matrix, each on a runner of its own OS and CPU: Linux x86-64 and ARM64 (statically linked with musl), macOS x86-64 and ARM64, Windows x86-64 and ARM64. Each job packs `jj-<tag>-<target>.tar.gz` or `.zip` with `README.md` and `LICENSE` and uploads it to the release with `gh release upload` ([jj] `.github/workflows/release.yml` lines 3-84).
4. Two more jobs build and publish the documentation for that version (lines 86-156).
5. The maintainer runs `cargo publish --workspace` from a fresh clone to publish to crates.io, then announces on Discord ([jj] `docs/releasing.md`).

This is the simplest pipeline of the four: no release tool, about 85 lines of workflow for the binaries. Its weakness is that the release is public for some minutes before its binaries arrive. A **matrix** is the Actions feature that runs one job definition once per entry in a list, here once per target platform.

### 3.4 ripgrep: tag push, draft release, written checklist

1. The maintainer follows `RELEASE-CHECKLIST.md`: update dependencies, update the changelog, set the version, create a signed tag, push the commit, wait for CI on `master` to pass, and only then push the tag ([rg] `RELEASE-CHECKLIST.md` lines 3-35).
2. The tag push starts the workflow. A first job checks tag against `Cargo.toml` and creates a **draft** release ([rg] `.github/workflows/release.yml` lines 25-53). A draft is invisible to the public until someone publishes it.
3. A matrix of 16 targets builds the binary, generates the man page and shell completions, packs an archive, writes `<archive>.sha256`, creates a provenance attestation and uploads to the draft (lines 57-303). A further job builds a Debian package (lines 305-392).
4. The maintainer copies the changelog section into the draft's notes and publishes it, runs `cargo publish`, and updates the checksums in the project's own Homebrew formula file ([rg] `RELEASE-CHECKLIST.md` lines 36-47).

The draft-then-publish order fixes jj's weakness, and GitHub now recommends it: create the release as a draft, attach all assets, then publish (https://docs.github.com/en/code-security/supply-chain-security/understanding-your-software-supply-chain/immutable-releases). The checklist also covers failure: "If the release build fails, then delete the tag from GitHub, make fixes, re-tag, delete the release and push" (line 36-37).

### 3.5 Side cases: gum and uv

- **gum** shows GoReleaser at its most turnkey. Its entire release setup is a 20-line `.goreleaser.yml` that includes a shared config from another repository, and a workflow that calls a shared workflow on `v*.*.*` tags ([gum] `.goreleaser.yml`; [gum] `.github/workflows/goreleaser.yml`). The shared config adds Linux packages, Homebrew, Scoop, AUR, Nix, winget, SBOMs and cosign signing ([charm-meta] `goreleaser-full.yaml`).
- **uv** shows the Rust equivalent, **cargo-dist** (now called `dist`), a tool that generates the release workflow for you: it plans, builds per platform, and creates the GitHub Release with installers (https://axodotdev.github.io/cargo-dist/book/introduction.html). uv's config asks for shell and PowerShell installers, 18 targets and GitHub attestations ([uv] `dist-workspace.toml`). Note the first line of uv's workflow: "Originally generated by `cargo-dist`. This workflow is now maintained manually" ([uv] `.github/workflows/release.yml` line 1). Their release also needs a second team member's approval through a protected environment (lines 38-51).

### 3.6 What the pipelines share

1. A version decided by a human and written down (tag, and for Rust also `Cargo.toml`).
2. A check that the pieces agree before anything is built (tag format, tag equals manifest version, changelog section exists).
3. Builds on clean CI machines, one per target platform or cross-compiled from one.
4. One archive per platform containing the binary, the licence and usually the README, completions and man page.
5. Checksums.
6. A GitHub Release holding the files and the notes.
7. Updates pushed to package managers.
8. A written description of the process for the humans involved ([gh] `docs/releasing.md`; [jj] `docs/releasing.md`; [rg] `RELEASE-CHECKLIST.md`). **Unverified**: I found no equivalent release document in Entire's repository.

## 4. Checksums, signing, provenance and SBOMs

These four things answer different questions, and they are often confused.

### 4.1 Checksums: "did I download the file intact?"

A **checksum** is a short fingerprint (here SHA-256) computed from a file. If one byte changes, the fingerprint changes. The project publishes the fingerprints; the user or an install script recomputes them after download.

- Entire: one `checksums.txt` for all archives ([entire] `.goreleaser.yaml` lines 137-138). Its install script downloads the archive and `checksums.txt`, compares, and aborts on mismatch ([entire] `scripts/install.sh` lines 306-322).
- GitHub CLI: `gh_<version>_checksums.txt` made with `shasum -a 256` ([gh] `.github/workflows/deployment.yml` lines 430-433).
- ripgrep: one `.sha256` file next to each archive ([rg] `.github/workflows/release.yml` lines 279 and 288).
- jj: the release workflow produces none ([jj] `.github/workflows/release.yml`).

A checksum alone does not prove who made the file: an attacker who can replace the archive on the download server can usually replace the checksum file too. It protects against corruption and against mirrors that differ from the origin. Entire's script notes this boundary when it insists the archive and checksums come from the same origin ([entire] `scripts/install.sh` lines 328-330).

### 4.2 Provenance attestations: "was this file built by that repository's workflow?"

An **attestation** is a signed statement about a file. A **build provenance** attestation says: this exact file (by its hash) was built by this workflow, in this repository, from this commit. GitHub offers this as a built-in action. It needs three permissions in the workflow (`id-token: write`, `contents: read`, `attestations: write`) and one step; users verify with `gh attestation verify <file> -R <owner>/<repo>` (https://docs.github.com/en/actions/security-for-github-actions/using-artifact-attestations/using-artifact-attestations-to-establish-provenance-for-builds). GitHub is clear about the limit: "artifact attestations are not a guarantee that an artifact is secure"; they link a file to its source and build instructions, at "SLSA v1.0 Build Level 2" (https://docs.github.com/en/actions/concepts/security/artifact-attestations). SLSA is an industry framework that grades how trustworthy a build process is.

- GitHub CLI attests all release files and documents both verification commands in its README ([gh] `.github/workflows/deployment.yml` lines 390-395; [gh] `README.md` lines 81-110). It also publishes "immutable releases" (the README says since v2.93.0): GitHub then refuses any later change to the tag or the attached files (https://docs.github.com/en/code-security/supply-chain-security/understanding-your-software-supply-chain/immutable-releases).
- ripgrep attests each archive ([rg] `.github/workflows/release.yml` lines 16-19 and 292-295).
- uv enables it through cargo-dist with `github-attestations = true` ([uv] `dist-workspace.toml`).
- Entire and jj: no attestation step in their release workflows ([entire] `.github/workflows/release.yml`, and a search of `.github/` and `.goreleaser.yaml` for `attest`, `cosign`, `sbom` found nothing; [jj] `.github/workflows/release.yml`).

This is the best value item in this section: no keys to manage, no cost, one step.

### 4.3 Cosign signatures: the same idea, independent of GitHub

**Sigstore** is a free public service for signing software, and **cosign** is its command-line tool. Its "keyless" mode means there is no long-lived private key to guard: the workflow proves its identity with a short-lived token from GitHub (OIDC, OpenID Connect), Sigstore's certificate authority issues "short-lived certificates binding an ephemeral key to an OpenID Connect identity", and the signing event is recorded in a public "signature transparency log" (https://docs.sigstore.dev/cosign/signing/overview/). GitHub's attestations are built on the same Sigstore service for public repositories (https://docs.github.com/en/actions/concepts/security/artifact-attestations).

The usual pattern signs only the checksum file, since that file already vouches for every archive. GoReleaser's docs give this config and a two-step verification: verify `checksums.txt` with `cosign verify-blob`, then check the archives against it (https://goreleaser.com/customization/sign/). Charm's shared config uses exactly that block, and its workflow installs cosign and grants `id-token: write` ([charm-meta] `goreleaser-full.yaml`, `signs:` section; [charm-meta] `.github/workflows/goreleaser.yml` lines 79-98). None of the four main case studies uses cosign directly.

### 4.4 Operating-system code signing: "will macOS or Windows run it without a warning?"

This is a different thing from the above. Apple and Microsoft each run their own signing schemes, and their operating systems warn about or block unsigned programs that were downloaded through a browser or certain installers.

- Entire signs and notarizes macOS binaries inside GoReleaser, using a paid Apple Developer certificate stored as repository secrets ([entire] `.goreleaser.yaml` lines 66-84). The config comment explains the stakes: unsigned ("ad-hoc-signed") binaries are ones "that Gatekeeper kills on launch" (lines 68-72). Gatekeeper is the macOS component that enforces this.
- GitHub CLI signs on macOS and Windows and GPG-signs its Linux packages ([gh] `.github/workflows/deployment.yml` lines 108-189, 220-309, 372-389).
- jj and ripgrep do neither ([jj] and [rg] release workflows contain no signing steps).

GoReleaser's docs state the trade-off for Homebrew casks: "Casks are supposed to be signed, even if they are coming from a tap", Apple charges a yearly fee, and the workaround is a post-install hook that removes the quarantine flag with `xattr`, which "circumvents macOS security protections" (https://goreleaser.com/customization/homebrew_casks/). **Inference**: jj and ripgrep avoid the problem because their Homebrew packages are in Homebrew core, where Homebrew builds the software itself (core formulae "must either build from source or install portable, platform-independent output", https://docs.brew.sh/Acceptable-Formulae), and their other paths compile locally (`cargo install`).

### 4.5 SBOMs: "what is inside this binary?"

A **Software Bill of Materials (SBOM)** is "a description of the components that make up a software artifact" (https://goreleaser.com/customization/sbom/): a machine-readable list of every dependency and version, used by companies to check whether they are exposed when a vulnerability is announced. GoReleaser can produce one per archive using the Syft tool (same page). Only Charm's shared config does so among the projects read ([charm-meta] `goreleaser-full.yaml`, `sboms:` section). **Recommendation**: skip SBOMs until a user asks.

### 4.6 Summary table

| Practice | Question it answers | Cost | Who does it |
| --- | --- | --- | --- |
| SHA-256 checksums | Is the download intact? | None | Entire, gh, ripgrep, gum |
| GitHub provenance attestation | Was it built by that repo's workflow from that commit? | One workflow step | gh, ripgrep, uv |
| Cosign signature on checksums | Same, verifiable without GitHub's tooling | A few config lines | gum (via Charm config) |
| macOS signing and notarization | Will macOS run it without blocking? | Paid Apple developer account | Entire, gh, gum |
| Windows signing | Will Windows run it without a warning? | Paid signing service | gh |
| SBOM | What dependencies are inside? | A few config lines | gum (via Charm config) |

## 5. Install methods and how updates reach users

### 5.1 The options

- **GitHub Release download.** The baseline every project has: the user downloads an archive and puts the binary on their `PATH`. No updates; the user must come back.
- **Homebrew tap.** Homebrew is a package manager for macOS and Linux, and it is the first macOS install method each of these projects documents. A **tap** is a third-party repository of package definitions; on GitHub it must be named `homebrew-<something>`, and users install with `brew install <user>/<something>/<name>` (https://docs.brew.sh/Taps). Entire uses a tap: `brew install --cask entireio/tap/entire` ([entire] `README.md` line 31). GoReleaser writes the package definition into the tap repository on each release ([entire] `.goreleaser.yaml` lines 244-267). Updates reach users through `brew update` and `brew upgrade`, since Homebrew refreshes every tapped repository (https://docs.brew.sh/Taps).
  - A **formula** is Homebrew's definition for software built from source or installed as plain files; a **cask** is its definition for pre-built applications. GoReleaser used to generate formulae that installed pre-built binaries and now deprecates that: "Historically, GoReleaser would generate hackyish formulas that would install the pre-compiled binaries ... Casks should be used instead" (https://goreleaser.com/deprecations/, deprecated since v2.10). Entire uses `homebrew_casks`; Charm's shared config still uses the older `brews` ([charm-meta] `goreleaser-full.yaml` lines 122-133).
- **Homebrew core.** The default repository, `brew install <name>` with no prefix. GitHub CLI, ripgrep and uv say they are there, and jj's and gum's docs use the un-prefixed `brew install jj` and `brew install gum` ([gh] `docs/install_macos.md` line 14; [jj] `docs/install-and-setup.md` lines 86-92; [rg] `README.md` lines 243-247; [gum] `README.md` line 66; [uv] `docs/getting-started/installation.md` line 96). Homebrew's maintainers own the definition, and a bot checks for new upstream versions and opens the update itself "every 3 hours" (https://docs.brew.sh/Autobump; [gh] `docs/releasing.md`, "Bumping Homebrew"). Entry is gated: a project needs at least 30 forks, 30 watchers or 75 stars, or 90 / 90 / 225 when the author submits it, and "A code repository less than 30 days old is normally not eligible" (https://docs.brew.sh/Package-Acceptance-Policy). A new project starts with a tap.
- **Install script.** `curl -fsSL https://entire.com/install.sh | bash` ([entire] `README.md` line 32), and uv's `curl -LsSf https://astral.sh/uv/install.sh | sh` ([uv] `README.md` line 50). The script detects OS and CPU, downloads the right archive, verifies the checksum and installs. It serves users without Homebrew, but it is real code to write, test and keep working: Entire tests its installer in CI against fake download servers and has a separate PowerShell script for Windows ([entire] `.github/workflows/ci.yml`, job `test-release-origins`; [entire] `scripts/install.ps1`). cargo-dist generates such scripts automatically ([uv] `dist-workspace.toml`, `installers = ["shell", "powershell"]`). GitHub CLI, jj and ripgrep have no install script.
- **Language package managers.**
  - Go: `go install <module>/cmd/<name>@latest` compiles from source on the user's machine. It needs no release infrastructure at all, only a tag. gum documents it ([gum] `README.md` line 140); Entire's README says `go install` is covered on its docs site ([entire] `README.md` line 44). The drawback is that only people with Go installed can use it. **Inference**: a binary built this way does not get the version stamped in by the release tool's `-ldflags`, so `--version` needs a fallback.
  - Rust: `cargo install --locked <crate>` compiles from crates.io ([jj] `docs/install-and-setup.md` lines 49-50; [rg] `README.md` line 439). `cargo binstall` downloads the pre-built GitHub Release archive instead, guided by a few lines of metadata in `Cargo.toml` ([jj] `cli/Cargo.toml` lines 146-149).
  - TypeScript: `npm install -g <package>`. npm supports "trusted publishing" from GitHub Actions with no stored token, and then attaches provenance automatically for public packages (https://docs.npmjs.com/trusted-publishers). Users need Node.js installed, unless the project compiles to a standalone binary. **Unverified**: no TypeScript CLI was read for this document.
- **OS package managers.** winget and Scoop on Windows, apt and rpm repositories on Linux, plus distribution packages (Arch, Nix, Fedora) that volunteers maintain. GitHub CLI runs its own signed apt and rpm repositories ([gh] `docs/install_linux.md`; [gh] `.github/workflows/deployment.yml` lines 396-422) and separates "Recommended (Official)" from "Community (Unofficial)" methods in its docs ([gh] `docs/install_macos.md`, `docs/install_windows.md`). That labelling is a good habit: it tells users which channels the project itself stands behind.

### 5.2 How updates reach users

- Through the package manager, when the user runs its upgrade command. This is the default everywhere.
- Through an **update check** inside the CLI. Entire's CLI checks for a newer version at most once every 24 hours and prints the right upgrade command for however it was installed (`brew upgrade --yes entire`, the install script, or `scoop update`) ([entire] `cmd/entire/cli/versioncheck/types.go` line 49; `versioncheck_unix.go` lines 10-43). Knowing how the binary was installed is the hard part; Entire has a design note on having each installer record that ([entire] `docs/install-provenance-plan.md`).
- Through a **self-update** command: `uv self update` ([uv] `README.md` line 73).

Two cautionary details from Entire's config. First, package names are sticky. Their Scoop package was accidentally named `cli` (GoReleaser defaulted to the repository name), and renaming it to `entire` required publishing both packages side by side with a migration message, because dropping the old one "orphans those installs silently" ([entire] `.goreleaser.yaml` lines 186-242). Second, they built a second download origin so installs keep working "while GitHub is down" ([entire] `docs/architecture/release-origins.md`), which is far beyond what a new project needs.

**Recommendation**: choose the binary name, package name and tap name before the first release, and set them explicitly in the release config instead of accepting defaults. The glossary already rules out using "entire" for our own project.

## 6. Continuous integration

**Continuous integration (CI)** means every proposed change is automatically built and tested before it is merged. The problem it solves: "it works on my machine" is not evidence. A **lint** step runs static checks for style and likely bugs without executing the program.

### 6.1 What each project runs

| | Entire | GitHub CLI | jj | ripgrep |
| --- | --- | --- | --- | --- |
| Triggers | Pull requests, pushes to `main` | Pull requests, pushes to `trunk` | Pull requests, merge queue | Pull requests, pushes to `master`, nightly schedule |
| Test platforms | Linux; Windows for a subset | Linux, macOS, Windows | Linux x86-64 and ARM64, macOS (two versions), Windows x86-64 and ARM64 | Linux (many targets), macOS, Windows |
| Tests | Unit, integration in 3 shards, end-to-end canary | `go test -race` with integration tag | `cargo nextest`, doc tests | `cargo test` across pinned minimum, stable, beta and nightly Rust |
| Lint and format | golangci-lint, gofmt, shellcheck | golangci-lint, `go mod tidy -diff` | rustfmt, clippy, codespell, Markdown lint | rustfmt, `cargo doc` |
| Security checks | govulncheck daily, CodeQL, licence check | govulncheck daily, CodeQL, licence check | cargo-deny, zizmor, OpenSSF Scorecard | fuzz-test build |
| Dependency updates | Dependabot daily | Dependabot daily, 3-day cooldown | Dependabot | not seen |

Sources: [entire] `.github/workflows/ci.yml`, `lint.yml`, `govulncheck.yml`, `codeql.yml`, `license-check.yml`, `.github/dependabot.yml`; [gh] `.github/workflows/go.yml`, `lint.yml`, `govulncheck.yml`, `codeql.yml`, `.github/dependabot.yml`; [jj] `.github/workflows/ci.yml`, `zizmor.yml`, `scorecards.yml`, `.github/dependabot.yml`; [rg] `.github/workflows/ci.yml`.

Terms: **govulncheck** reports known vulnerabilities in Go dependencies that the code actually reaches. **CodeQL** is GitHub's static security scanner. **Dependabot** is GitHub's bot that opens pull requests to update dependencies, including the actions used in workflows. **cargo-deny** checks Rust dependencies for vulnerabilities and disallowed licences. **zizmor** lints GitHub Actions workflows for security mistakes.

Patterns worth copying:

- **Least privilege.** Workflows start with `permissions: contents: read` or `permissions: {}` and grant more only to the job that needs it ([entire] `.github/workflows/ci.yml` lines 9-12; [jj] `.github/workflows/ci.yml` line 15; [gh] `.github/workflows/go.yml`). GitHub's guidance: the token should have "the minimum required permissions" (https://docs.github.com/en/actions/reference/security/secure-use).
- **One version source.** The Go version comes from `go.mod` (`go-version-file: go.mod`) so CI and the release build cannot drift from the project ([entire] `.github/workflows/lint.yml` lines 20-24; [gh] `.github/workflows/lint.yml`).
- **Test on the platforms you ship.** GitHub CLI and jj test on all three operating systems because they release for all three.
- **A single gate job.** Entire's `test` job and jj's `required-checks` job do nothing except depend on all other jobs and fail if any failed ([entire] `.github/workflows/ci.yml`, job `test`; [jj] `.github/workflows/ci.yml`, job `required-checks`). The reason is branch protection, next.

### 6.2 Required checks and branch protection

**Branch protection** is a GitHub repository setting that restricts what can happen to an important branch. The relevant options: require a pull request before merging, optionally with approving reviews; "Require status checks before merging", where named CI jobs must pass; require linear history; and a merge queue. Protected branches block force pushes and deletion by default (https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches). A **required check** is a CI job that branch protection names as mandatory.

Naming a single gate job as the required check means the list of real jobs can change in the workflow file without anyone editing repository settings. **Inference**: that is why Entire and jj have gate jobs; the settings themselves are not visible in a repository's files.

A **merge queue** tests each pull request on top of the latest target branch plus everything queued ahead of it before merging. jj uses one: its workflow triggers on `merge_group`, and it carries a small "hack" workflow so that the required check does not block ordinary pull request runs ([jj] `.github/workflows/ci.yml` lines 3-5; [jj] `.github/workflows/required-checks-hack.yml`). This matters at high merge volume and not before.

**CODEOWNERS** is a file that names who must review changes to which paths. Entire and GitHub CLI each assign everything to a maintainer team ([entire] `.github/CODEOWNERS`; [gh] `.github/CODEOWNERS`).

Releases themselves can be gated. GitHub CLI and uv run release jobs in a protected **environment**, a GitHub feature that can require a named person's approval before a job receives its secrets ([gh] `.github/workflows/deployment.yml` lines 20-23 and 53; [uv] `.github/workflows/release.yml` lines 38-51).

**Unverified**: the actual branch protection rules of all four projects. They live in repository settings, which outsiders cannot read.

## 7. Repository hygiene

GitHub calls these "community health files" and shows a checklist of them on each public repository's community profile: README, code of conduct, licence, contributing guide, issue templates, security policy (https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/about-community-profiles-for-public-repositories).

| File | What it is for | Entire | GitHub CLI | jj | ripgrep |
| --- | --- | --- | --- | --- | --- |
| `LICENSE` | States the legal terms. Without it nobody may legally use the code. | MIT | MIT | Apache-2.0 | `UNLICENSE`, `LICENSE-MIT`, `COPYING` |
| `README.md` | First page a visitor reads | yes | yes | yes | yes |
| `CONTRIBUTING.md` | How to propose a change and what will be accepted | root | `.github/` | `docs/contributing.md` | root (AI policy only) |
| Code of conduct | Expected behaviour and how to report problems | `CODE_OF_CONDUCT.md` | `.github/CODE-OF-CONDUCT.md` | Links to Google's community guidelines | not seen |
| `SECURITY.md` | How to report a vulnerability privately | root | `.github/` | root | Section in README |
| Issue templates | Forms that collect the facts a maintainer needs | Bug, feature (YAML forms) | Bug, request, design proposal | Bug, feature | Bug, feature |
| Pull request template | Prompts the author for context and testing | none | yes | yes (checklist) | none |
| `CODEOWNERS` | Who reviews what | yes | yes | yes | no |
| `CHANGELOG.md` | See section 2 | yes | no | yes | yes |
| Release process doc | See section 3 | not found | `docs/releasing.md` | `docs/releasing.md` | `RELEASE-CHECKLIST.md` |

Sources: the root and `.github/` directory listings of each repository at the commits above, and the files named.

Notes on each, with what the examples teach:

- **README structure.** Entire's goes: what it is, contents, Install, Quick Start, feature sections, Security & Privacy, Troubleshooting, Documentation, License ([entire] `README.md` headings). Install sits within the first 50 lines in Entire's, and GitHub CLI's README links per-OS install pages near the top ([gh] `README.md` lines 35-57). GitHub CLI's also has a "Verification of binaries" section (lines 81-110).
- **CONTRIBUTING.** The most useful content is the policy on what gets accepted. Entire: "Before You Code: Discuss First", and a pull request must reference an issue where a maintainer has approved the approach ([entire] `CONTRIBUTING.md` lines 11 and 279-287). GitHub CLI: external pull requests only for issues labelled `help wanted` with acceptance criteria ([gh] `.github/CONTRIBUTING.md`). Stating this up front saves both sides wasted work. The rest is setup, test and lint commands.
- **SECURITY policy.** The essentials are a private channel and what to expect. Entire: an email address, acknowledgement within 48 hours, critical issues resolved within 90 days, and an explicit "do not report through public issues" ([entire] `SECURITY.md`). jj: GitHub's "Report a vulnerability" button, response within 3 working days, 90-day disclosure ([jj] `SECURITY.md`). That button is GitHub's **private vulnerability reporting**, which a repository admin enables in settings and which gives reporters a private form (https://docs.github.com/en/code-security/security-advisories/working-with-repository-security-advisories/configuring-private-vulnerability-reporting-for-a-repository). For a solo maintainer it is the simplest option: no mailbox to run.
- **Issue templates.** Entire uses YAML issue forms with required fields, disables blank issues, and sends questions to Discord through `config.yml` ([entire] `.github/ISSUE_TEMPLATE/bug_report.yml`, `config.yml`). GitHub CLI's `config.yml` routes security reports and questions away from the issue tracker ([gh] `.github/ISSUE_TEMPLATE/config.yml`).
- **Pull request template.** jj's is a short checklist: changelog note added, docs updated, tests added ([jj] `.github/PULL_REQUEST_TEMPLATE.md`). GitHub CLI's asks for a description, "How did you test this change?", and who wrote and will answer for the change ([gh] `.github/PULL_REQUEST_TEMPLATE.md`).
- **AI contribution policy.** jj and ripgrep each have an `AI_POLICY.md`, and GitHub CLI's and jj's pull request templates ask about AI authorship ([jj] `AI_POLICY.md`; [rg] `AI_POLICY.md`, `CONTRIBUTING.md`). This is a recent addition to the standard set and relevant to a project about AI agent sessions.
- **Labels.** Labels are tags on issues and pull requests used to sort them. The evidence in repository files is indirect: Entire's bug form applies `bug` automatically ([entire] `.github/ISSUE_TEMPLATE/bug_report.yml` line 3) and its contributing guide mentions `good-first-issue` ([entire] `CONTRIBUTING.md` line 281); GitHub CLI documents a triage flow using `needs-triage`, `bug`, `enhancement`, `priority-1` to `priority-3`, `help wanted`, `good first issue` and `invalid` ([gh] `docs/triage.md`). **Unverified**: the full label sets, which live in repository settings. This project already has its five triage labels (`CLAUDE.md`), which is enough.
- **Release notes.** Covered in section 2.3. The consistent pattern in the three hand-written projects is that the GitHub Release body is the changelog section for that version ([entire] `.github/workflows/release.yml` lines 75-83; [jj] `docs/releasing.md` step 6; [rg] `RELEASE-CHECKLIST.md` line 38).
- **Dependency updates.** A `dependabot.yml` covering both the language's packages and `github-actions` ([entire] `.github/dependabot.yml`; [gh] `.github/dependabot.yml`). The actions entry is what keeps hash-pinned actions from going stale.

## 8. How the language choice changes things

| Topic | Go | Rust | TypeScript |
| --- | --- | --- | --- |
| Release tool | GoReleaser (Entire, gh, gum) | cargo-dist (uv) or a hand-written matrix (jj, ripgrep) | `npm publish` from a workflow |
| Cross-platform builds | Cross-compiles all targets from one Linux runner; Entire sets `CGO_ENABLED=0` and builds six targets in one job ([entire] `.goreleaser.yaml` lines 15-23) | One runner per OS, or the `cross` tool for other CPUs ([jj] `.github/workflows/release.yml` lines 17-40; [rg] `.github/workflows/release.yml` lines 62-72) | No compile step per platform if users run it with Node.js |
| Where the version lives | The git tag only; stamped into the binary with `-ldflags -X` ([entire] `.goreleaser.yaml` lines 31-34) | `Cargo.toml`, must match the tag ([rg] `.github/workflows/release.yml` lines 36-43) | `package.json` |
| Tag format | Must be `vX.Y.Z` (https://go.dev/ref/mod) | Free | Free |
| Install from source | `go install ...@latest` works from any tag, nothing to publish | `cargo install` needs a crates.io publish, an extra release step ([jj] `docs/releasing.md`) | The npm publish is the release |
| Registry step | None | crates.io; ripgrep publishes from a workflow using short-lived credentials ([rg] `.github/workflows/publish.yml`) | npm, with trusted publishing (https://docs.npmjs.com/trusted-publishers) |
| Lint | golangci-lint, gofmt | clippy, rustfmt | **Unverified** (no case study read) |
| Vulnerability scan | govulncheck | cargo-deny | **Unverified** |

**Inference**: Go has the least release friction of the three. One Linux job builds every target, there is no registry to publish to, and GoReleaser covers archives, checksums, the GitHub Release and the Homebrew tap from one file. GitHub CLI does its building with the free edition ([gh] `.github/workflows/deployment.yml` lines 63-69 install plain GoReleaser). Entire's and Charm's configs declare the paid Pro edition ([entire] `.goreleaser.yaml` lines 1-3; [gum] `.goreleaser.yml` line 1). **Unverified**: exactly which features in Entire's config require Pro, and therefore whether the free edition covers everything in the checklist below; the GoReleaser pages read for this document (signing, SBOMs, Homebrew casks, GitHub Actions) did not mark those features as Pro-only.

## 9. First-release checklist

**Recommendation** throughout; this is my synthesis of the sections above, ordered so each step builds on the previous. "First release" here means `v0.1.0`.

### Needed for the first release, in order

1. **`LICENSE` file (MIT).** This repository does not have one yet. Nothing else matters legally without it.
2. **Fix the names.** Decide the binary name, the repository and package names, and (for Go) the module path. Do not use "entire". Names are painful to change after release (section 5.2).
3. **README.** One paragraph on what the tool is and its status ("early, pre-1.0, a learning project"), an Install section, a Quick Start, a License line. Write the Install section last, once step 9 works.
4. **Versioning decision, written in the README or CONTRIBUTING.** Semver, starting at `0.1.0`, tags named `vX.Y.Z`. *Language*: the `v` is mandatory for Go; for Rust and TypeScript the same number must also be in `Cargo.toml` or `package.json`.
5. **`CHANGELOG.md`.** Keep a Changelog format, an `Unreleased` section, hand-written entries added in the same pull request as each change.
6. **A `--version` output** that prints the release version (and ideally the commit). *Language*: Go uses `-ldflags -X` at build time, as Entire does; Rust and TypeScript read the version from `Cargo.toml` and `package.json` (general knowledge, not checked against a source here).
7. **CI workflow** on every pull request and on pushes to `main`: build, test, lint. Start with `permissions: contents: read`. Run tests on Linux and macOS at least; add Windows if Windows binaries will be released. *Language*: Go uses `go test`, golangci-lint; Rust uses `cargo test`, clippy, rustfmt.
8. **Branch protection on `main`:** require a pull request, require the CI check to pass, keep force pushes blocked. Use one gate job as the required check.
9. **Release workflow** triggered by a `v*` tag, with `contents: write` on the release job only, which:
   - checks that the tag is valid and that the changelog has a section for it;
   - builds archives for macOS and Linux on amd64 and arm64 (Windows optional), each containing the binary, `LICENSE` and `README.md`;
   - writes `checksums.txt`;
   - creates the GitHub Release with the changelog section as its notes.
   *Language*: Go uses GoReleaser (`goreleaser init`, then `goreleaser check`); Rust uses `dist init` or a matrix like jj's; TypeScript replaces this with an npm publish job.
10. **Provenance attestation.** Add the three permissions and the one `actions/attest` step, and a README line showing `gh attestation verify`. It is nearly free on day one and awkward to explain adding later. (This is the one item here that jj and Entire do not do; it is optional if it causes trouble.)
11. **`SECURITY.md` plus private vulnerability reporting enabled** in repository settings. Three sentences are enough: use the "Report a vulnerability" button, do not open public issues, when to expect a reply.
12. **Dry run.** Run the release tool locally in no-publish mode (`goreleaser release --snapshot --clean` for Go), unpack an archive, run the binary. Then, optionally, push a pre-release tag such as `v0.1.0-rc.1` to exercise the real workflow end to end.
13. **A short `RELEASING.md`** listing the steps a human performs: update the changelog, merge, wait for CI on `main`, tag, push the tag, check the release page, install it fresh and run it. Include what to do if it goes wrong: publish a new patch version; do not move or reuse a tag.
14. **Tag `v0.1.0` and release.** Install it the way a user would and confirm `--version`.

### Worth doing soon after (first few releases)

15. **Homebrew tap.** A second repository named `homebrew-tap` and a token that lets the release workflow write to it. *Language*: GoReleaser's `homebrew_casks` does this for Go; cargo-dist has a Homebrew installer for Rust. On macOS an unsigned binary in a cask needs the quarantine workaround described in section 4.4, so test on a clean Mac first. *Go only*: `go install` already works from the first tag and can be the documented install method until the tap exists.
16. **`CONTRIBUTING.md`, code of conduct, issue templates, pull request template.** Cheap to add; they matter once strangers arrive. State clearly what kinds of contributions are wanted.
17. **`dependabot.yml`** for the language's packages and for `github-actions`, and pin actions to commit hashes.
18. **A vulnerability scan in CI.** *Language*: govulncheck for Go, cargo-deny for Rust.
19. **Registry publishing.** *Rust only*: crates.io, so `cargo install` works. *TypeScript*: already done in step 9.

### Can wait until there is a reason

- macOS signing and notarization (needs a paid Apple developer account) and Windows signing.
- An install script (`curl | sh`), with its own tests.
- Scoop, winget, apt and rpm repositories.
- Homebrew core (needs 225 stars for an author submission and a repository older than 30 days).
- A nightly or pre-release channel.
- An in-CLI update check or self-update command.
- Cosign signatures and SBOMs.
- Changelog fragments, release-please, Conventional Commits.
- Merge queue, CODEOWNERS, protected release environments (these solve multi-maintainer problems).
- CodeQL, OpenSSF Scorecard, licence checks of dependencies.
- A second download origin, release announcements to chat.
- Immutable releases: worth switching on once the pipeline is stable, since it forbids fixing a release in place.

## 10. What could not be verified

- **Branch protection, rulesets, required checks and label sets** of every project. They are repository settings, not files. Statements about them are inferred from workflow structure and docs.
- **Tap and bucket repositories** (`entireio/homebrew-tap`, `entireio/scoop-bucket`, Charm's tap) were not read; their contents are inferred from the GoReleaser configs that write to them.
- **Entire's hosted install docs** (docs.entire.com) and whether Entire has an internal release runbook. No release process document was found in the repository.
- **Which GoReleaser features in Entire's config need the paid Pro edition.**
- **GitHub plan requirements for artifact attestations** on public repositories: the docs pages read did not state them. GitHub CLI, ripgrep and uv using them on public repositories is the evidence that it works.
- **crates.io trusted publishing docs**: the page did not render when fetched. The claim that ripgrep publishes with short-lived credentials rests on its workflow using `rust-lang/crates-io-auth-action` with `id-token: write` ([rg] `.github/workflows/publish.yml`). Its checklist still says "Run `cargo publish`" by hand, so which path is current is unclear.
- **ripgrep's `cliff.toml`** (a config for git-cliff, a changelog generator) exists at the repository root, but the release checklist does not mention it; how it is used was not established.
- **cargo-dist details** come from its introduction page and uv's config only. Whether it enforces tag-equals-`Cargo.toml` was not confirmed. uv's workflow is no longer the generated one.
- **Go details not confirmed from the page read**: how `@latest` treats pre-release versions, and what the Go module proxy and checksum database do when a published tag is moved. The advice "never move a tag" rests on the case studies' practice and GitHub's immutable-release docs.
- **macOS Gatekeeper behaviour** for unsigned binaries is taken from Entire's config comments and GoReleaser's docs; it was not tested.
- **TypeScript**: no TypeScript CLI was studied. Only npm's trusted-publishing page was read.
- **Semver quotations** are short excerpts as returned by the fetch tool; the rules for items 5 to 8 are paraphrased.
- **Release cadence** for Entire is inferred from changelog dates. jj's "monthly" is stated in its contributing guide.
- All repositories were read at one commit each on 2026-12-07; line numbers refer to those commits only.
