# Forge deep-dive: how each part of Entire's hosted side works

Date researched: 2026-12-07

## Summary

This file extends `docs/research/how-entire-works.md` (same date). That file covers the capture CLI in depth and the forge in one section; this one goes through the forge part by part. Terms follow `GLOSSARY.md`: forge, capture CLI, checkpoint, session, trail, mirror.

The forge's server code is closed. Everything here comes from four kinds of primary source: Entire's engineering blog, its docs, the client code that talks to the server, and small open-source helper libraries whose comments name server internals. Where a claim is my reading and not a source's statement it is marked **Inference**; where no source settles it, **Unverified**.

The shape of the forge in six sentences:

1. **Two planes.** A control plane called *Core*, one per jurisdiction at `https://{jurisdiction}.auth.entire.io`, holds accounts, organisations, projects, repository placement and plugin installations. A data plane, deployed per region as *cells*, holds repository data and serves the repository APIs at hosts such as `https://aws-us-east-2.api.entire.io`.
2. **Login is OAuth against Core.** The CLI gets a short-lived JWT plus a refresh token and sends the JWT as a bearer to every cell and to the git transport. Machines use service accounts, whose secret or platform OIDC token is exchanged (RFC 8693) for a token that lives minutes.
3. **A cell stores git in two halves.** Refs sit in one PostgreSQL-compatible database, updated by compare-and-swap; objects sit on a set of storage nodes. A push is "objects first, then the ref". A mirror additionally forwards the push to GitHub and moves its own ref only if GitHub accepts.
4. **Everything after a push is event-driven.** A ref change puts an event on a stream. Consumers of that stream index checkpoints for the web viewer, build the search indexes, sync other regions, notify plugins by webhook and start review agents.
5. **Trails are rows plus jobs.** A trail and its changes, reviews, findings, approvals and gate results are records behind a REST API with ETags, idempotency keys and SSE streams. Review agents are jobs that run Claude Code, Codex or Pi in rented sandboxes (Daytona, E2B) or on a customer's own machine, and post structured results back.
6. **Memory is mostly not on the forge.** `entire-graph` and `entire-brain` run locally. The forge's only memory role found is an opt-in per-repository fact store that clones sync against.

The biggest things that stay unknown: the server's schemas, how checkpoint ingest is triggered and stored, how mirror pushes are authenticated to GitHub in detail, how agent jobs are scheduled, and what the hosted brain store is built on. Section 9 lists them all.

## Sources and citation conventions

| Tag | Source | Version |
| --- | --- | --- |
| [cli] | https://github.com/entireio/cli | commit `a1966955aaab` (2026-12-04) |
| [docs] | https://docs.entire.com | fetched 2026-12-07 |
| [site] | https://entire.com pages and blog | fetched 2026-12-07 |
| [blog-center] | https://entire.com/blog/a-git-forge-without-a-center (2026-10-27, by the CTO) | fetched 2026-12-07 |
| [blog-region] | https://entire.com/blog/heres-how-entire-stores-your-code-in-region (2026-11-17) | fetched 2026-12-07 |
| [blog-network] | https://entire.com/blog/an-entirely-new-git-hosting-network (2026-07-08) | fetched 2026-12-07 |
| [blog-search] | https://entire.com/blog/introducing-agentic-search-for-code-and-context (2026-09-03) | fetched 2026-12-07 |
| [blog-forge] | https://entire.com/blog/the-git-forge-for-agent-human-collaboration (2026-10-26) | fetched 2026-12-07 |
| [subproc] | https://entire.com/subprocessors (list effective 2026-11-25) | fetched 2026-12-07 |
| [auth-go] | https://github.com/entireio/auth-go | commit `f3d099d20e7b` |
| [git-sync] | https://github.com/entireio/git-sync | commit `83c2b667c59d` |
| [forgemark] | https://github.com/entireio/forgemark | commit `654e95a18db7` |
| [go-nuts] | https://github.com/entireio/go-nuts | commit `b7ebeaa21ca5` |
| [brain] | https://github.com/entireio/entire-brain | commit `1ecfec71e1c0` |
| [graph] | https://github.com/entireio/entire-graph | commit `5400594834ce` |
| [stream] | https://github.com/entireio/entire-stream | commit `6c65ee17f566` |
| [rsl] | https://github.com/entireio/entire-rsl | commit `6dc36c9b9de1` |
| [setup-entire] | https://github.com/entireio/setup-entire | commit `582928eebdf6` |

Paths after a repo tag are relative to that repository's root. Docs URLs are shortened to the path after `docs.entire.com`. The repos were read from local clones made on 2026-12-07; the hashes are the ones recorded for those clones in `how-entire-works.md`. Nothing from any repo was executed. Satellite-repo findings were gathered partly by delegated readers who returned file, line and quote; lines I re-read myself are the ones quoted directly in the text.

## 0. The map

Names used by Entire's own sources for the pieces:

| Name | What it is | Source |
| --- | --- | --- |
| Core | Control plane. "accounts, organizations, projects, repository discovery and plugin installations". One per jurisdiction | [docs] `/guides/api/regions-and-routing` |
| Region API, "entire-api" | Data plane API that "holds repository data"; deployed per jurisdiction | same; [cli] `docs/development/api-routing.md:110` |
| Cell | "one PostgreSQL database that holds refs and a set of EntireDB nodes which hold loose objects and packfiles". A repository is assigned to one cell | [blog-center] |
| Region | "built from one or more cells"; a data-residency boundary | [blog-region]; [blog-center] |
| EntireDB | The git server, "a Git-compatible server we built using go-git" | [blog-center] |
| Placement | The link between one repository object and one cluster. A repository mirrored in two regions is "one repository object and two mirror placements" | [docs] `/guides/repositories/mirrors` |
| BFF ("entire.io") | The web app's server side, which proxies to cells | [cli] `docs/development/api-routing.md:113, 161` |
| `git-remote-entire` | Client-side git remote helper for `entire://` URLs | [blog-center]; [cli] `cmd/git-remote-entire/` |

A *jurisdiction* is a legal area such as `us` or `eu`; a *cluster* is a concrete deployment such as `aws-us-east-2`. Cores are named by jurisdiction, region APIs by cluster ([docs] `/guides/api/regions-and-routing`).

```mermaid
flowchart LR
  subgraph Client["Developer machine / CI / agent sandbox"]
    CLI["entire CLI"]
    GIT["git + git-remote-entire"]
    WEB["Browser"]
  end

  subgraph CP["Control plane: Core (one per jurisdiction)"]
    AUTH["OAuth + token exchange\n{juri}.auth.entire.io"]
    DIR["Orgs, projects, repo placement,\nservice accounts, plugins"]
  end

  subgraph CELL["Data plane: one cell in one region"]
    NODES["EntireDB nodes\n(git objects)"]
    REFDB[("Ref database\n(PostgreSQL)")]
    BUS(["Event stream"])
    API["Region API (entire-api)\nsessions, trails, search, git reads"]
    IDX["Indexers and other consumers"]
  end

  GH["GitHub"]
  EXT["Sandboxes, CI plugins,\nvector store, model APIs"]
  BFF["Web app server (BFF)"]

  CLI -- login, discovery --> AUTH
  CLI -- bearer JWT --> API
  GIT -- smart-HTTP + bearer --> NODES
  WEB --> BFF --> API
  NODES --- REFDB
  REFDB -. ref changed .-> BUS --> IDX --> API
  NODES <-- write-through / sync --> GH
  IDX --> EXT
  API --> DIR
```

The arrows inside the cell (ref change → event stream → consumers) are the least documented part of the picture. The blog states the event stream exists for search ([blog-search]); that the same stream feeds everything else is **inference** from the names of stream consumers in [go-nuts] (section 5.3).

## 1. Accounts and login

### 1.1 What the user gets

- One Entire account, reachable from the browser and from `entire login` ([docs] `/cli-reference/login`).
- **Organisations**, **projects** and **repositories**, with roles: organisation owner / admin / member; project and repository admin / writer / reader ([docs] `/guides/configuration/members-and-roles`).
- For a GitHub mirror, no Entire-side permission list at all: "Entire uses GitHub collaborator permissions to decide who can use a repository mirror" ([docs] `/guides/repositories/mirror-access-and-permissions`).
- **Service accounts** for scripts, CI and self-hosted review agents, with either a stored secret or a secretless platform OIDC binding ([docs] `/guides/configuration/service-accounts`, `/guides/configuration/oidc`).
- **Plugin credentials** for third-party services (CI vendors, scanners) that act on repositories a customer selected ([docs] `/guides/api/plugins/overview`).

### 1.2 How it is built

**Credential kinds.** The docs list six, each with its own lifetime ([docs] `/guides/api/authentication`):

| Credential | Who holds it | How it is obtained | Lifetime |
| --- | --- | --- | --- |
| User token | A person (CLI, browser) | OAuth login | Sources disagree. The [auth-go] design doc says a login JWT of about 8 hours and a refresh token of about 14 days (`docs/superpowers/specs/2026-05-27-refresh-tier-design.md:12-15`, relayed). The newer CLI comment says "A session is a refresh-token family lasting weeks; the access token it mints lasts about an hour" ([cli] `cmd/entire/cli/auth/session_family.go:17-19`) |
| Service account secret | A script | Created in entire.com or CLI; format `ent_svc_<region>_<account ULID>_<secret ULID>_<random><checksum>` | "expires in at most one year"; never sent as a bearer |
| Service account token | A script | Token exchange of the secret | "at most 10 minutes" |
| Platform OIDC token → service account token | A CI job | Token exchange of the platform's OIDC token | 45 minutes |
| Plugin JWT | A plugin's backend | Signed by the plugin with its own Ed25519 key (`alg: EdDSA`) | 5 minutes recommended, 10 maximum |
| Plugin installation token | A plugin's backend | Minted by Core from a plugin JWT | about 45 minutes |

**Interactive login.** `entire login` defaults to "a browser redirect flow" and falls back to "the device-code flow" when there is no interactive terminal, over SSH, or with no display; the default login server is `https://auth.entire.io` ([docs] `/cli-reference/login`). In the CLI source the two flows are a "loopback authorization-code" flow and a device authorization flow with polling ([cli] `cmd/entire/cli/login.go:42, 138-155, 255-276`).

Two terms, for readers new to OAuth:

- **Authorization code with loopback redirect (RFC 8252) and PKCE**: the CLI opens the browser at the login server and listens on a local port; after the user approves, the browser is redirected to that local port carrying a one-time code, which the CLI exchanges for tokens. *PKCE* is a one-time secret the CLI invents, sends hashed with the first request and in clear with the exchange, so a stolen code is useless to anyone else. Entire's client binds `127.0.0.1` on a random port at `/callback` and uses S256 PKCE plus a `state` value ([auth-go] `authcode/authcode.go:59, 67, 462-467`, relayed).
- **Device authorization (RFC 8628)**: the CLI asks the server for a *device code* and a short *user code*, prints a URL, and polls the token endpoint until the user has typed the user code into a browser on any machine.

The client's fixed parameters are in the CLI source: client ID `entire-cli`, endpoint paths `/device_authorization`, `/authorize` and `/oauth/token`, and scope `cli offline_access` (asking for `offline_access` is what yields a refresh token) ([cli] `cmd/entire/cli/auth/provider.go:23-28`, `auth/client.go:70`, relayed).

The apex server `auth.entire.io` is only a dispatcher. It "redirects /authorize and /device_authorization to the caller's regional login server (e.g. https://us.auth.entire.io) and serves no token endpoint, no discovery document, and no JWKS" ([cli] `cmd/entire/cli/api/base_url.go:22-30`). The CLI learns which regional Core answered (from the redirect in the device flow, from the RFC 9207 `iss` parameter in the browser flow) and pins the rest of the flow to it ([cli] `cmd/entire/cli/login.go:261-273, 441-453`). The apex routes by geography, so the Core that served the login is not always the account's home; the home travels in the token as a `home_jurisdiction` claim ([cli] `cmd/entire/cli/login.go:481-483`; `docs/development/api-routing.md:157-159`).

**What is in the token.** The client reads `iss`, `sub`, `aud`, `exp`, `iat`, `nbf`, `handle` ([auth-go] `tokens/tokens.go:182-188`, relayed), `home_jurisdiction`, and `fid`, the ID of the *refresh-token family*, which is what Entire calls a session ([cli] `cmd/entire/cli/auth/session_family.go:62-72`, relayed). `aud` is the home region's URL, and the data API requires `aud` to equal its own base URL ([cli] `internal/entireclient/clusterdiscovery/api_discovery.go:15-18`, relayed). Neither open client verifies signatures; that is the server's job ([auth-go] `README.md:142`, relayed).

**Refresh.** The CLI posts `grant_type=refresh_token` to `/oauth/token`. Refresh tokens are single-use and rotate: each use returns a new one, and replaying an old one will "trip the server's reuse detection, revoking the whole family" ([cli] `cmd/entire/cli/auth/refresh.go:315-317`, relayed). Because several CLI processes can run at once, the client serialises refreshes with a cross-process file lock (design doc cited in the table above, lines 228-296, relayed).

**The server's OAuth layer.** Comments in both clients name it: "entire-core/zitadel reads client credentials from the Basic header" ([auth-go] `refresh/refresh.go:130`) and "zitadel/oidc's token endpoint reads client…" ([cli] `cmd/entire/cli/auth/provider.go:20`). **Inference:** Core's authorization server is built on the open-source Go library `zitadel/oidc`, not on a hosted identity product.

```mermaid
sequenceDiagram
  participant U as User's browser
  participant C as entire CLI
  participant A as auth.entire.io (apex)
  participant R as us.auth.entire.io (home Core)
  C->>A: start device authorization
  A-->>C: redirect to regional Core
  C->>R: start device authorization
  R-->>C: device_code, user_code, verification URL
  C-->>U: "open URL, enter code"
  U->>R: sign in, approve
  loop until approved
    C->>R: poll token endpoint with device_code
  end
  R-->>C: short-lived access JWT + rotating refresh token
  C->>C: store in OS keyring
```

**Token storage.** "Tokens are stored in your operating system's credential store: macOS Keychain, Linux Secret Service, or Windows Credential Manager"; a file store (`tokens.json`, mode 0600) is opt-in and never chosen automatically ([docs] `/cli-reference/login`). A saved login is a *context*, "a named pairing of login server and identity" (same page).

**Using the token.** "the login JWT is the bearer at every cell" ([cli] `docs/development/api-routing.md:209`), and `git-remote-entire` attaches the same bearer to git transport ([cli] `internal/remotehelper/transport/proxy.go:213`). On a 401 the helper marks the token stale, refreshes once and retries; a 403 does not trigger a refresh ([cli] `internal/remotehelper/transport/proxy.go:58-67, 387-420`, relayed). The git server checks permission on every push, not only at login: "entiredb authorizes each push live on its subject" ([forgemark] `internal/bench/runner.go:363-364`). `entire auth token` prints it for use with `curl` ([docs] `/guides/api/authentication`).

**Machine login by token exchange.** A service account secret is exchanged at the Core of its region. The docs give the exact request ([docs] `/guides/api/authentication`):

```text
POST https://us.auth.entire.io/oauth/token      (HTTP basic auth, client id "entire-cli", empty password)
grant_type=urn:ietf:params:oauth:grant-type:token-exchange
subject_token_type=urn:ietf:params:oauth:token-type:access_token
subject_token=<the ent_svc_… secret>
audience=https://us.auth.entire.io
resource=svc_<ULID>
```

*Token exchange* (RFC 8693) is a standard OAuth grant in which a client hands the server one token and receives a different one. Here it turns a long-lived secret, or a CI platform's OIDC token, into a short-lived Entire token, so the long-lived credential is only ever sent to Core. For GitHub Actions the `entireio/setup-entire` action does the exchange and exports the result as `ENTIRE_TOKEN` ([setup-entire]; [docs] `/guides/ci/github-actions`). A binding pins claims of the platform token, for example `repository=acme/web` and a `workflow_ref`, and the audience the platform must put in its token is `https://us.auth.entire.io/api/authz/sts` ([docs] `/guides/configuration/oidc`).

**Crossing jurisdictions.** Core hosts are discovered, not hard-coded: `GET https://us.auth.entire.io/.well-known/entire-federation` returns `{"peer_auth_hosts": [...]}` ([docs] `/guides/api/regions-and-routing`). A request sent to the wrong jurisdiction gets HTTP 421 with `{home_core_url, jurisdiction}`, and a token from another jurisdiction gets `401 cross_juris_token_required` and is exchanged for a short-lived local one ([auth-go] `crossjuris/`, as recorded in `how-entire-works.md` §3.7).

**Finding where a repository lives.** With a user token, `GET {core}/api/v1/repos` returns each repository's `placements[]` (`clusterSlug`, `apiBaseUrl`, `status`) and `primaries.processing`; the caller matches the two to pick the region API host, and must not guess a host if there is no match ([docs] `/guides/api/regions-and-routing`).

**Authorisation for mirrors.** "GitHub notifies Entire of collaborator, team, and membership changes as they happen, and Entire also re-reads each repository's collaborators at least once a day"; changes "can take up to an hour to appear" ([docs] `/guides/repositories/mirror-access-and-permissions`). `entire login` "connects the user's Entire account to their GitHub identity so Entire can check repository access" (same page). The GitHub App asks for `Administration: read` ("Read repository settings, teams, and collaborators") and organisation `Members: read` for this ([docs] `/guides/repositories/github-app-access`). **Inference:** the `permswebhook` stream consumer named in [go-nuts] `doc.go` is the handler for those GitHub notifications.

**Plugins.** A customer installs a plugin on a project and picks repositories; Entire returns a signed *install receipt* (a JWT) to the plugin. For background work the plugin signs a short JWT (`iss` `urn:entire:plugin:{slug}`, `aud` `https://us.auth.entire.io/api/authz/sts`) and trades it for an installation token narrowed to requested permissions such as `contents:read` or `findings:write` ([docs] `/guides/api/authentication`, `/guides/api/plugins/overview`). This is the same pattern as a GitHub App's installation tokens.

### 1.3 Infrastructure and vendors

- WorkOS: "Single sign-on and directory sync" ([subproc]). Organisations that require SSO take members "through your identity provider" ([docs] `/guides/configuration/members-and-roles`).
- Resend: "Transactional emails" ([subproc]).
- GitHub: identity link for mirror access (above). The quickstart lists "A GitHub account and a repository you can access" as a prerequisite ([docs] `/quickstart`).
- The CLI's OAuth client library is open: [auth-go].

### 1.4 Unknown

- Which sign-in methods the hosted login page offers (GitHub OAuth only, or also email, Google, passkeys). **Unverified**; I did not open the sign-in page. The July post lists "More sign-in options" as future work ([blog-network]).
- What sits upstream of Core's OAuth server to prove who the user is. The open clients contain no GitHub OAuth, WorkOS or email-login code, which is expected, since that happens in the browser. WorkOS is listed only for SSO and directory sync.
- The JWT signing algorithm and exactly how cells verify it. A discovery file `/.well-known/entire-api.json` lists `trusted_issuers`, `audience` and `jwks_uris` ([cli] `internal/entireclient/clusterdiscovery/api_discovery.go:23-29`, relayed), and a cell's "verifier trusts only local JWKS" ([auth-go] `crossjuris/exchange.go:55-57`, relayed), so verification by public keys fetched from the local Core is the likely design (**inference**).
- The real access-token lifetime (one hour or eight; see the table).
- Core's own database. **Unverified.**

## 2. Checkpoint ingest and the web viewer

### 2.1 What the user gets

- A **branch view**: commits grouped by day, each row showing "commit SHA, commit message, agent, code changes, checkpoint count, author" ([docs] `/guides/checkpoints/inspect-in-entire-com`).
- A **checkpoint detail** page with two tabs: *Sessions* (prompts, transcript, tool activity, metadata) and *Changes* (file tree and diff). The header shows "commit SHA, branch, author, agent, file count, AI percentage, and token usage" (same page).
- A **session timeline** with filters for prompts, responses, intermediate steps, checkpoints and tool-call types ([docs] `/guides/sessions/sessions-in-entire-com`).
- **Attribution**: "how much of a checkpoint came from the agent versus a human edit" (same page).
- A commit URL that opens the checkpoint directly: `https://entire.com/gh/<org>/<repo>/commit/<sha>` or `/et/<project>/<repo>/commit/<sha>` ([docs] `/guides/checkpoints/inspect-in-entire-com`).

### 2.2 How it is built

**The input is plain git data.** The capture CLI writes each checkpoint as a small git tree (`metadata.json`, per-session `full.jsonl`, `transcript.jsonl`, `prompt.txt`) on its own ref `refs/entire/checkpoints/<shard>/<id>`, and names it in the commit message with an `Entire-Checkpoint: <id>` trailer (details in `how-entire-works.md` §3.3 and §3.4). The forge receives no special upload: "The GitHub App does not create local checkpoints for you" ([docs] `/guides/repositories/github-app-access`). Ingest therefore means: notice new refs, read their trees, and join them to commits by trailer.

**Two ways the data reaches the forge.**

1. *Push to an `entire://` remote* (native repository or mirror): "When you push that repository to an `entire://` remote, whether a repository hosted on Entire or a mirror, Entire stores the checkpoints with your code and indexes them for search" ([docs] `/security`).
2. *Push to GitHub, read through the GitHub App*: the app exists to "let Entire read repository and checkpoint activity", and if it is removed "Entire cannot sync new checkpoint activity from that repository" ([docs] `/guides/repositories/github-app-access`).

**What the ingester must read.** Readers route by ID format (26-character ULID → per-checkpoint ref; 12-hex → the legacy `entire/checkpoints/v1` branch), and "This holds for the CLI, entire.com, and the Entire API" ([docs] `/guides/checkpoints/checkpoint-storage`). Deletion is also driven by git: "removing indexed rows on entire.io is the backend's job when it observes the ref delete" ([cli] `docs/architecture/sessions-and-checkpoints.md:1200-1201`). The phrase "indexed rows" is the one direct statement that the server keeps a database copy derived from the refs.

**Checkpoints can live in a different repository from the code.** The API docs say reads also require "pull on a separate checkpoint-storage repository when configured; denial on that repository returns 404" ([docs] `/api-reference/sessions/checkpoints/checkpoints-linked-to-a-commit-with-commit-diffstat-and-sessions`). So the join is across repositories: code repo commit → trailer → checkpoint ID → checkpoint ref in the storage repo.

**The read API** (region API, under `/api/v1`; [docs] `/guides/api/apis`, "Sessions and checkpoints"):

| Endpoint | Returns |
| --- | --- |
| `GET /repos/{repo_id}/checkpoints` | Checkpoints on a branch, "with commit, diffstat, and sessions" |
| `GET /repos/{repo_id}/commits/{sha}/checkpoints` | Checkpoints linked to one commit |
| `GET /repos/{repo_id}/checkpoints/{checkpoint_id}` | One checkpoint "with its branch membership" |
| `GET /repos/{repo_id}/checkpoints/{checkpoint_id}/transcript` | "A checkpoint's sessions as message trees" |
| `GET /repos/{repo_id}/checkpoints/{checkpoint_id}/transcript/raw` | A stream of the raw transcript |
| `GET /repos/{repo_id}/sessions`, `/sessions/{session_id}`, `/sessions/{session_id}/transcript` | Sessions in a repository; one session; its transcript as a message tree |
| `GET /me/sessions` | "Your sessions across all repositories" |
| `POST /repos/{repo_id}/experts` | "Rank the agents that worked on a repository's files or paths" |

Three things these shapes tell us about the stored model. First, "branch membership" and "checkpoints on a branch" mean the server computes which branches contain the commit that names each checkpoint; that is a commit-graph question, answered from the git data, not from the checkpoint. Second, "message tree" means the server parses transcripts into a tree (subagent turns nest under their parent), not a flat list. Third, `/me/sessions` exists per user across repositories, and the client routing rules say a user's `/me/*` data lives on their home cell while a repository's data lives on its processing cell ([cli] `docs/development/api-routing.md:157-164`). There is no server-side aggregator across cells; the web app's server and the CLI both fan out and merge (same file, lines 174-193).

**The web app** is a browser front end plus a server side the CLI docs call the "BFF" (backend-for-frontend: a thin server that exists to serve one UI). It serves `/me/*` "by proxying to the" home cell and routes repository requests by the placement catalogue ([cli] `docs/development/api-routing.md:113-133, 161`). Diffs, file trees and raw files on the *Changes* tab have matching REST endpoints on the region API: `/git/repos/{repoId}/diff`, `/tree`, `/raw/{path...}`, `/compare`, `/commits` ([docs] `/guides/api/apis`, "Git").

**Attribution.** The docs say "Entire also calculates how much of a checkpoint came from the agent versus a human edit" ([docs] `/guides/sessions/sessions-in-entire-com`). In the current CLI the attribution fields in checkpoint metadata are marked legacy: "LegacyInitialAttribution and LegacyPromptAttributions carry the line attribution older CLIs wrote", "Never computed, read or set here" ([cli] `api/checkpoint/metadata.go:517-518, 629`). **Inference:** attribution is now computed on the server from the commit diff and the transcript, not shipped inside the checkpoint. No source says where.

**Live sessions (preview path).** The `entire-stream` plugin wraps the agent, tails its transcript, redacts each line locally with the checkpoint rules, and POSTs sequenced event batches to `…/stream/sessions/{sessionId}/streams/{streamId}/events` on the repository's cell ([stream] `internal/livestream/stream.go:580-581`). This corrects the path in `how-entire-works.md` §3.7, which lacks the `/streams/{streamId}` segment. Event kinds are `session.open`, `records`, `subagent.spawned`, `config`, `files.edited` and `session.close`; batches are at most 500 events and 3 MiB; the server answers `200 {ack}`, or `409` with a code such as `wrong_cell`, `seq_gap` or `session_closed`, or `413` at a 32 MiB per-session cap ([stream] `docs/specs/claude-stream.md:237-262, 524-594`, relayed). A sequence number per event plus a `seq_gap` rejection is how the server keeps an ordered, gap-free log from an unreliable client. The plugin's notes say "production has no live view yet" ([stream] `docs/stream-followups.md:238`), so this is an ingest path without a public screen. The CLI's transcript library is written so that the server can replay the same append-only records: "The fold is meant to be shared with a backend that folds the same records to show a live session, so that a live view and a checkpoint's `transcript.jsonl` match byte for byte" ([cli] `transcript/README.md:288-291`). "live-streamed sessions" is still listed as upcoming ([site] https://entire.com/news/entire-launches-an-independent-git-forge-for-agent-human-collaboration).

```mermaid
flowchart TD
  P["git push\n(branch + checkpoint refs)"] --> R{"Remote"}
  R -- "entire:// (native or mirror)" --> E["Cell stores objects,\nmoves refs"]
  R -- "github.com" --> G["GitHub"] -- "GitHub App: notification,\nthen Entire fetches (inference)" --> E
  E -- "ref created / updated / deleted" --> S(["Event stream"])
  S --> I["Checkpoint ingester (closed)"]
  I -- "read tree of refs/entire/checkpoints/…\nparse metadata.json, transcript.jsonl" --> DB[("Indexed rows:\ncheckpoints, sessions,\nlinks to commits")]
  DB --> API["Region API\n/repos/{id}/checkpoints …"]
  API --> BFF["Web app server"] --> UI["Commit page, checkpoint page,\nsession timeline"]
```

### 2.3 Infrastructure and vendors

- The same cell infrastructure as git hosting (section 5): AWS, Cockroach Labs ([subproc]).
- PostHog for product analytics, Datadog for observability ([subproc]). Docs screenshots and videos are served from Mintlify's CDN and Cloudflare Stream (URLs in the docs pages), which says nothing about the app itself.

### 2.4 Unknown

- The trigger. That ingest hangs off the same "event stream" as search is **inference**. [go-nuts] names an "entire-api ingest" consumer with retry settings "1s doubling capped at 300s, MaxDeliver 8" (`backoff/backoff_test.go:421-422`) but does not say what it ingests. [forgemark] says pushes outside `refs/heads/` are not seen by "the forge's post-receive pipeline (search ingestion, CI, webhooks)" (`README.md:283`), yet checkpoint refs live outside `refs/heads/`, so either checkpoints are picked up when the branch commit that names them arrives, or a separate path watches `refs/entire/`. No source says which.
- For GitHub-only repositories (app installed, no mirror): whether Entire keeps a full copy of the repository or fetches only checkpoint refs. **Unverified.**
- Whether transcripts are copied into a database or object store, or read from git objects on demand. Only "indexed rows" is stated.
- The schema, and the web framework and hosting of the web app. **Unverified.**

## 3. Search

### 3.1 What the user gets

Two engines behind one command and one web page ([docs] `/guides/search/overview`):

- **Semantic search** over commits and sessions. Answers "why is the code like this". Web tabs *Commits* and *Sessions*; CLI `entire search "query"`.
- **Code Search**: literal text across indexed repositories, with definitions and references in the web code viewer. Web tab *Code*; CLI `entire search --code "text"`.

It is also packaged as an agent Skill (`entire enable --search-skill`), so an agent calls the CLI itself ([blog-search]). Scope is the current repository by default in the CLI and every accessible indexed repository in the browser ([docs] `/guides/search/what-is-indexed`).

### 3.2 How it is built

**Terms.** *BM25* is the standard keyword-ranking formula: it scores a document by how often the query words occur in it, discounted for common words and long documents. *Vector* (or *semantic*) search turns text into a list of numbers (an *embedding*) with a model, so that texts with similar meaning are close together; a query is embedded the same way and the nearest stored vectors are returned (*approximate nearest neighbour*, ANN). *Hybrid* search runs both and merges. A *reranker* (here a *cross-encoder*) is a second model that reads the query and each candidate together and gives a better relevance score than either first-stage method; it is too slow to run on everything, so it runs on the top candidates only.

**Indexing pipeline for semantic search** ([blog-search]):

1. "When the work is done and a commit is pushed to Entire, our pipeline posts an event with the current and previous head commit into an event stream."
2. "Consumers pick up the event and diff the two commits to create chunks of the session log and commit messages."
3. "These chunks are then stored in turbopuffer", chosen because it can "execute BM25 (exact word) and Approximate Nearest Neighbor (semantic) search in the same query" and has deployments in each Entire region, so data is "indexed and stored in-region".

What goes in: "Semantic search indexes user prompts and assistant prose. It leaves out tool-only turns and the code inside a transcript, and folds checkpoint matches into their owning sessions" ([docs] `/guides/search/what-is-indexed`). The blog's pipeline animation labels a "strip" step over prompt, tool_call, tool_result, thinking and prose blocks, then "chunk", then "embed"; a "retry lane" with backoff "1s 2s 4s"; a "dead-letter queue" captioned "nothing silently lost"; and timings "commit in seconds", "transcript ~1 min" ([blog-search], animation text). The docs tell users to "Give it a couple of minutes" ([docs] `/guides/search/what-is-indexed`).

A *dead-letter queue* is where a message goes after its retries are used up, so a failing message stops blocking the stream without being lost. The animation also uses the word "nak", the NATS term for a consumer rejecting a message so that it is redelivered.

Entire's open NATS helper library names the real pieces. Its retry documentation uses as its example "The first adopter, entire-search's search-indexer-refs on repo_refs_v1", a durable consumer with `MaxDeliver: 6` whose exhausted messages go to subject `repo.refs.dlq`, "captured into repo_refs_dlq_v1" ([go-nuts] `jsconsumer/retry.go:480-507`). So there is a service called `entire-search`, a stream of ref events called `repo_refs_v1`, and an indexer consuming it. This is a code comment in a helper library, not a published architecture description, and it does not say which service publishes the ref events.

**Indexing pipeline for code search** ([blog-search]): "When a developer pushes to main, an event again hits our event stream, and our indexing pipeline fetches a shallow version of the repository. Where we can, we update the code index incrementally rather than rebuilding it from scratch. Once we've built the index, we store it in S3 for persistence while keeping a local version in cache for fast reads." Only one branch is indexed: Code Search does not find "branches other than the one Entire indexes" ([docs] `/guides/search/what-is-indexed`). "Median query latency is around 100 milliseconds across thousands of indexed repos" ([blog-search]).

**Query path, from the client code.**

- Semantic search calls `POST`/`GET` on `/api/v1/semantic-search/search/v1/search` at each cell ([cli] `cmd/entire/cli/search/search.go:27`). The server component is called "query-serve" in comments ([cli] `cmd/entire/cli/search_v4.go:33-34`).
- Code search calls `GET /api/v1/search/api/search?q=…&max_results=…&repo=…` "via the cell's entire-api gateway" ([cli] `cmd/entire/cli/codesearch/codesearch.go:18, 71`). **Inference:** the doubled path (`/api/v1/search` + `/api/search`) means the region API is a gateway that forwards to separate search services with their own routes.
- Results carry a reranker score: "query-serve's cross-encoder relevance score, or 0 when the row was not reranked (its cell fell back)" ([cli] `cmd/entire/cli/search_v4.go:367-369`). Final order is in bands: repository-name matches first, then "tier 0", then "tier 1 by rerank desc with retrieval Score tiebreak" (same file, lines 455-462, 646-653).
- There is no global index. The CLI resolves which repositories are in scope, groups them by hosting cell, sends "one query-serve call per cell", and merges the answers itself; the web app's server does the same ([cli] `cmd/entire/cli/search_v4.go:79-97, 173-191`). Each cell authorises the caller for the repositories it hosts (same file, lines 174-182).

```mermaid
flowchart LR
  subgraph Write["Indexing (per cell)"]
    PUSH["ref moved"] --> EV(["event: old head, new head"])
    EV --> C1["consumer: diff commits,\nstrip tool output + thinking,\nchunk prompts, prose, commit messages"]
    C1 --> EMB["embed"] --> TP[("turbopuffer:\nBM25 + vectors")]
    EV --> C2["consumer (default branch only):\nshallow fetch, incremental code index"] --> S3[("S3 + local cache")]
    C1 -. "fail: retry 1s, 2s, 4s" .-> DLQ(["dead-letter queue"])
  end
  subgraph Read["Query"]
    Q["entire search / web Search"] --> CORE["Core: which repos, which cells"]
    Q --> QS["query-serve in each cell:\nhybrid retrieve, cross-encoder rerank"]
    QS --> TP
    Q --> CS["code search service in each cell"] --> S3
    QS --> M["client-side merge across cells"]
    CS --> M
  end
```

### 3.3 Infrastructure and vendors

- Turbopuffer: "Semantic search", processed in "Customer-selected region(s)" ([subproc]; [blog-search]).
- Cohere: "Semantic search", processed in the US ([subproc]). **Inference:** Cohere supplies the embedding model, the reranker, or both; no source says which. Note the location: a non-US customer's chunks or queries would be processed in the US for this step if that inference holds.
- AWS S3 for the code index ([blog-search]).
- Benchmark harness: `entireio/searchmark` (commit `3d747e385bfd`, not read for this file). Entire's result, 81 of 90 correct with search versus 70 of 90 without, is on its own repositories and it says so: "task-selection bias applies" ([blog-search]).

### 3.4 Unknown

- Chunk size and overlap, the embedding model, the reranker model. **Unverified.**
- The code search engine (in-house or an existing trigram indexer) and how "definitions and references" are extracted. **Unverified.**
- What "tier 0" and "tier 1" mean on the server. The client only sorts by them.
- How deleting a checkpoint ref removes chunks from the index.

## 4. Trails, gates and review agents

### 4.1 What the user gets

- A **trail**: "our replacement for the pull request for agentic coding", a project-level record of intent (title, description, type, priority, assignees) that "can span multiple repositories" ([docs] `/guides/trails/overview`). It can exist before any code: "an open trail in the **Planning** phase"; lifecycle states are only `open` and `closed` (same page).
- **Changes**: each linked repository branch is a change, with its own diff, findings, sessions and timeline; "Each change is reviewed and merged separately" (same page).
- **Agents** ("evals", "monitors"): review jobs that run on each push and report a score plus findings. Presets are Code review, Security review and Slop ([docs] `/guides/trails/agents`). "Each eval shows the current run alongside the last five runs" ([docs] `/guides/trails/overview`).
- **Findings**: comments tied to a line, range, file or whole change, with severity `high` / `medium` / `low`, that a person or agent resolves or dismisses ([docs] `/guides/trails/gates`, `/guides/api/plugins/trail-findings`).
- **Gates**: per-repository merge requirements: Up to Date, Human Review, Findings, Checks, and one gate per installed CI plugin ([docs] `/guides/trails/gates`, `/guides/ci/checks`).
- **Merge** from the web or `entire trail merge`, performed by the server.

### 4.2 How it is built

**Records.** From the public endpoint list ([docs] `/guides/api/apis`, "Trails") the stored objects are:

```
Project
└── Trail            number (per project) + ULID, intent/body, open|closed, assignees, attachments
    ├── Discussion → Message            (for people)
    └── Change       one per (repository, branch); number per repository
        ├── Review   pinned to head_sha / base_sha ("code_version_id")
        │   └── Finding (review comment): path, line/range, severity, confidence, status, source
        ├── Approval decision
        ├── Gate evaluation, mergeability
        ├── Agent reading: value + summary/rationale, per agent, per run
        └── Event    (append-only activity, also streamed)
```

Every endpoint exists twice, once under `/repos/{repo_id}/trails/{number}` and once under `/repos/{repo_id}/changes/{number}`, which reflects the migration from repository-scoped trails to project trails with changes ([cli] `docs/architecture/project-trails-cli.md`, "Selector migration").

**Write safety.** Two HTTP mechanisms are used throughout ([cli] `docs/architecture/project-trails-cli.md`, "API and safety"; [docs] `/guides/trails/agents`):

- **ETag with `If-Match`** (optimistic concurrency): a read returns a version tag; a write must send it back and is refused with 412 if the record changed meanwhile. "Updates and linking require the resource's ETag; a 412 never triggers an unconditional retry."
- **`Idempotency-Key`**: the client sends a unique key with a create request; a retry with the same key and same body returns the first result and creates nothing new. "The server replays that review for 24 hours"; "A changed payload with the same key conflicts." Creating an agent without the header returns `422 validation failed`.

**Live updates.** `entire trail watch` opens `GET /api/v1/repos/<repo_id>/changes/<number>/events` with `Accept: text/event-stream` and reconnects with `Last-Event-ID` ([cli] `cmd/entire/cli/trail_watch_cmd.go:67, 304-307`). *Server-Sent Events* (SSE) is one long-lived HTTP response on which the server writes one text frame per event; the ID header lets a client resume after a dropped connection. Control frames are `ready`, `reconnect`, `forbidden`, `error` (same file, lines 24-27).

**Agent configuration** is a record with: preset or (`name`, `harness` = `claude` | `codex` | `pi`, `model`, `instructions`, `timeout_ms`, `signal` = `{value_type, polarity}`), `repository_ids`, `triggers[]` (`kind: push`, `when: ready`, `branches`, `paths`; also manual and recurring schedule), `environment_id`, and `runs_on` ([docs] `/guides/trails/agents`). Routes are `/api/v1/{project}/agents`, `/environments`, `/runs`, and `/api/v1/agents/presets`, `/agents/models`, described as "internal and may change without notice" (same page).

**When an agent runs.** "An enabled push trigger runs when its readiness condition and branch or path filters match an open change"; path filters are evaluated over "the whole change, from its merge base to its head, rather than only the latest push"; "Manual runs ignore branch and path filters" ([docs] `/guides/trails/agents`).

**Where an agent runs.** "Each agent runs independently in a cloud sandbox and submits a score and a rationale" ([docs] `/guides/trails/overview`). "Under the hood, Entire utilizes Claude Code and Codex with the latest models, running on isolated cloud sandboxes provided by Daytona and E2B" ([blog-forge]). A project gets a "Repository sandbox" environment once agents are enabled ([docs] `/guides/trails/agents`).

**The job protocol, visible through the self-hosted worker.** The same scheduler serves a worker the customer runs, and the CLI's design note documents it ([cli] `docs/architecture/self-hosted-project-agents.md`). "The backend continues to schedule Agents and validate results." The worker:

1. Authenticates as a service account bound to the project's self-hosted environment.
2. Polls the job list (default every five seconds), filters by project and harness, and **claims** a job by run ID. A 404 or 409 means someone else has it.
3. Clones "the claim's credential-free `entire://` URL" and checks out "the full pinned head commit, not a mutable branch".
4. Writes the pinned base/head diff outside the checkout and runs Claude Code with only Read/Grep/Glob tools, no MCP, no hooks, no settings. "Prompt text is stdin; schema/model come from the claim."
5. Stops 30 seconds before "the server deadline" and submits a structured completion or failure. "The server validates the returned result against its schema and review-domain rules."

So a run is a row with a claim owner, a deadline, a pinned commit pair, a prompt and an output schema, and the result is JSON checked by the server. Delivery is at-least-once: "the protocol does not promise exactly-once model execution". **Inference:** the cloud-sandbox path uses the same claim/complete contract with Entire's own worker inside a Daytona or E2B sandbox; no source describes the hosted worker.

```mermaid
sequenceDiagram
  participant Dev as Developer / coding agent
  participant Cell as Cell (git + API)
  participant Sched as Agent scheduler (closed)
  participant W as Worker (sandbox or self-hosted)
  participant LLM as Model provider
  Dev->>Cell: git push to a branch linked to a trail
  Cell->>Sched: ref updated (event)
  Sched->>Sched: match triggers: change open and ready?, branch + path filters
  Sched->>Cell: create run (pinned base/head, prompt, schema, deadline)
  W->>Cell: poll jobs, claim run
  W->>Cell: clone, checkout pinned head
  W->>LLM: harness (Claude Code / Codex / Pi), read-only review
  LLM-->>W: structured result
  W->>Cell: complete run: reading + findings
  Cell->>Cell: validate; store reading and findings; re-evaluate gates
  Cell-->>Dev: SSE event; trail page shows score, findings, gate status
```

**Gates** are evaluated on the server from the stored evidence ([docs] `/guides/trails/gates`):

| Gate | Evidence | Settings |
| --- | --- | --- |
| Up to Date | Branch versus base branch | Whether a clean merge is allowed when behind |
| Human Review | Approval decisions | Minimum count; whether the author's counts; whether pushes reset approvals |
| Findings | "unresolved findings on the latest push, from your project's Agents, repository runners, and human reviewers" | Severity threshold, default `high`; "a finding with no severity always blocks" |
| Checks | "CI checks that GitHub reports on the Trail's head commit", mirrors only | Named checks, or all reported |
| Plugin gate | Check suites and runs a CI plugin reports | Required check names |

A bypass is limited to configured people and "Every bypass is recorded on the Trail". After a push, older findings "may become stale", and "a stale finding is not automatically marked resolved or dismissed" ([docs] `/guides/trails/overview`).

**Merging.** For native repositories the merge is done by the forge: a branch rule of "Block direct pushes" (CLI name `server-side merge only`) "Allows updates through merges performed by Entire, such as Trail merges" ([docs] `/guides/repositories/branch-rules`). For mirrors: "Changes in mirrored GitHub repositories use a linked GitHub pull request for CI and merging. Entire reviews and GitHub reviews are separate" and "GitHub branch rules can still block merging after Entire's gates pass" ([docs] `/guides/trails/overview`). That is why the GitHub App asks for `Pull requests: read/write` and `Checks: read` ([docs] `/guides/repositories/github-app-access`), and why the CLI has a `ci-pr` trail subcommand ([cli] `docs/architecture/project-trails-cli.md:32`).

**CI and third-party reviewers are plugins.** The loop is: Entire sends a signed webhook (event groups `ref`, `trail_change`, `trail_change_gates`) to the plugin's URL; the plugin mints an installation token, clones through `git-remote-entire`, does its work, and reports back check suites, findings or deployments over the region API ([docs] `/guides/api/plugins/webhooks`, `/report-checks`, `/trail-findings`, `/guides/ci/overview`). A finding is always attached to a *review* started for a specific `head_sha`, "so your findings attach to that code, even if someone pushes while you work" ([docs] `/guides/api/plugins/trail-findings`). Launch CI partners are Depot, Buildkite, Dagger and RWX ([docs] `/guides/ci/overview`).

**Billing.** Only agents cost money: "the cost of their model tokens and web searches is deducted from your credit balance"; at zero balance "Agents stop until you add more credit" ([docs] `/billing`).

### 4.3 Infrastructure and vendors

- Sandboxes: Daytona and E2B, "EU for the EU region; US for all other regions" ([subproc]).
- Models: Anthropic and OpenAI ("AI services", US) ([subproc]); Sarvam was announced as a model provider for India ([site] blog listing, 2026-11-25).
- Billing: Stripe (payments) and Metronome ("Usage-based billing and metering") ([subproc]).
- CI: vendor plugins; GitHub Actions continues to run for mirrors through GitHub.

### 4.4 Unknown

- The scheduler: queue technology, how runs are leased to Entire's own sandboxes, concurrency limits. **Unverified.**
- How repository contents and model credentials get into a hosted sandbox.
- Merge strategy options for native repositories (merge commit, squash, rebase). **Unverified**; I did not find them in the pages read.
- How the linked GitHub pull request is created and kept in step for mirrors.
- Whether the legacy `.entire/runners/` runners share this scheduler. The docs say project agents "are configured independently of file-based repository Runners". Runner files checked into Entire's own plugin repos show what the older form looked like: a prompt run on Claude in a sandbox described as `{"base_template":"claude","repo_token":"read","auto_stop_minutes":20}`, triggered by `push` or `api`, producing `code_review_comments`, `trail_summary` or `trail_monitor` metrics (confidence, drift, risk, security), with findings shaped `{"severity", "confidence": 0-1, "body", "location": {"file_path", "start_line"}}` ([stream] `.entire/runners/trail-*.json`, relayed). That read-only repository token and auto-stop timer are the only direct evidence of how a hosted sandbox is provisioned.
- Preset names disagree between the CLI README and the docs (noted in `how-entire-works.md` §1.3).

## 5. Git hosting and mirrors

### 5.1 What the user gets

- **Native repositories** at `entire://<cluster>.entire.io/et/<project>/<repo>`, with a primary region and optional regional mirrors in other Entire regions ([docs] `/guides/repositories/repository`).
- **GitHub mirrors** at `entire://<cluster>.entire.io/gh/<owner>/<repo>`: "A mirror is a synchronized copy of your repository. The origin remains on GitHub" ([docs] `/guides/repositories/mirrors`).
- **Entire-native branches** on a mirror: any branch under `entire/unmirrored/` "skips the sync with GitHub and stays on Entire" ([docs] `/guides/repositories/entire-native-branches`).
- **Branch rules** on native repositories: block force pushes, or block direct pushes; up to 64 rules per repository ([docs] `/guides/repositories/branch-rules`).
- A **Reference State Log**: a signed, append-only record of every ref update, verifiable with the `entire-rsl` plugin ([docs] `/guides/repositories/reference-state-log`).
- Regions: US, EU, UK, India, Singapore, Australia, Brazil (same docs page as native repositories).
- Not supported on mirrors: Git LFS ([docs] `/guides/repositories/mirrors`).

### 5.2 Background: what a git push is

A git server does two jobs. It stores **objects** (commits, trees, blobs), which are immutable and named by the hash of their content. And it stores **refs** (branches, tags, and here checkpoint refs), which are mutable names pointing at a commit hash. A push sends a **packfile** (a compressed bundle of new objects) and a list of ref updates of the form "move `refs/heads/main` from old hash A to new hash B". The transport is usually *smart HTTP*: `GET …/info/refs?service=git-receive-pack` to list the server's refs, then `POST …/git-receive-pack` with the updates and the pack.

*Compare-and-swap* (CAS) on a ref means "set it to B only if it is still A". If two pushes race, the second one's "still A" check fails and it is rejected instead of silently overwriting.

### 5.3 How it is built

**Inside a cell** ([blog-center]):

- "A cell consists of one PostgreSQL database that holds refs and a set of EntireDB nodes which hold loose objects and packfiles."
- "storing each ref in its own row lets us update references independently", and "Every ref update is a compare-and-swap against the expected previous state."
- "EntireDB places objects by repository ID, so all objects for a repository are assigned the same set of nodes, the repository's providers."

**A push, in the order the blog gives it** ([blog-center], "A Push: First the Objects, Then the Branch"):

1. The node the client reached is the coordinator. "It streams the packfile concurrently to other providers while it stages its own copy."
2. Staged objects are "invisible to readers". "At least two providers in distinct availability zones must confirm that they received the staged pack. Otherwise, the push aborts."
3. One provider "checks all objects within the pack and confirms that every object the proposed refs reach is present."
4. The coordinator asks each provider to *promote* the pack into the durable object store, then "confirms that at least two providers in separate availability zones completed the promotion."
5. "Only if this check passes, it sends the compare-and-swap ref update to PostgreSQL. The push becomes visible once this update succeeds."

```mermaid
sequenceDiagram
  participant C as git + git-remote-entire
  participant A as Node A (coordinator, AZ 1)
  participant B as Node B (AZ 2)
  participant D as Node C (AZ 3)
  participant PG as Ref database
  C->>A: receive-pack: packfile + "main: old -> new"
  par fan out
    A->>A: stage pack (hidden)
    A->>B: stream pack, stage
    A->>D: stream pack, stage
  end
  B-->>A: staged
  Note over A: need 2 providers in distinct AZs staged
  A->>A: validate: all objects reachable from new refs present
  A->>B: promote
  A->>A: promote
  B-->>A: promoted
  Note over A: need 2 providers in distinct AZs promoted
  A->>PG: CAS main: old -> new
  PG-->>A: ok
  A-->>C: push accepted
  D-->>A: (catches up asynchronously)
```

**A fetch** uses one node: it "reads the repository's refs from PostgreSQL, generates the requested packfile using objects stored on its local disk, and streams it directly to the client. If a required object is missing, the node retrieves it from another assigned node" ([blog-center]).

**Consistency.** Within a cell refs are strongly consistent, objects replicate asynchronously beyond the two-zone quorum, and a node may "advertise" a ref "even before the corresponding objects are stored locally", fetching them from a peer on demand. Between cells replication is asynchronous and there is exactly one writable cell per repository: "Supporting more than one writable cell would require a conflict-resolution model, which we do not currently provide" ([blog-center]).

**How the client finds a node.** `entire://` is not a network protocol. Git runs the helper program `git-remote-entire` for such URLs ([blog-network]). The helper requests `/info/refs?service=…` at the cluster's entry domain; the answer is a `307` redirect carrying an `X-Entire-Replicas` header that lists the repository's nodes; the helper picks one, talks smart HTTP to it directly, fails over between replicas, and caches the list ([cli] `internal/remotehelper/transport/inforefs.go:19-47, 89-116`; `proxy.go:4, 86`). The blog says it "caches the provider list for a day" ([blog-center]). Because the replica list arrives from the network, the helper filters it before sending a credential to any listed host ([cli] `internal/remotehelper/transport/proxy.go:213, 257`). The entry domain is a load balancer that does not carry git data at all: Entire's "load balancer only forwards info/refs, not git-receive-pack" ([forgemark] `internal/bench/endpoint.go:28-29`), so pack traffic always goes straight to a storage node. Failover rules: start at a random node and stick to it; connection errors and 5xx mark a node failed; a 507, the server's free-disk-space gate, moves on without marking it failed; 4xx is not retried ([cli] `internal/remotehelper/transport/proxy.go:521-537`, relayed).

**Server-side limits and behaviour seen by clients.** 25,000 ref updates per push ("server/githttp.maxRefUpdateCommands"), incoming packs quarantined, refs applied by compare-and-swap ([git-sync] `internal/gitproto/push.go:170-176, 433-434`, relayed). A push is one POST to `/git-receive-pack` carrying an `X-Entire-Push-Size` header, and an oversized one is refused with 413 ([cli] `internal/remotehelper/githelper/push.go:266-273`; `transport/inforefs.go:205-208`, relayed). Repositories are SHA-1 ("entiredb repos today are sha1", [forgemark] `internal/bench/endpoint.go:66-67`, relayed).

**Regions and replication** ([blog-center]; [blog-region]):

- Placement is "registered in our global control plane".
- A native repository has "one primary cell that acts as the upstream for every cell that mirrors it. While other regional placements can receive pushes, they forward them entirely to the home cell and only update their local refs if the home cell accepts the operation."
- "A ref change in the home cell triggers the synchronization of the complete ref state to every mirror placement via the git protocol", using the open-source `git-sync`.
- "Nothing here is a cache": each region "holds every byte of your repository", so reads survive loss of the home region or of GitHub.

**GitHub mirrors** ([blog-center] unless noted):

- "A push to a mirror stores the objects in the cell, forwards the push to GitHub, and updates the local refs only if GitHub accepts the push." So GitHub's ref is the commit point; Entire's ref never gets ahead of it.
- "Pushes through a mirror are still authenticated with GitHub" ([docs] `/guides/repositories/troubleshooting`), and they do not "bypass GitHub authentication or repository rules for pushes" ([docs] `/guides/repositories/mirrors`). "Entire also blocks direct pushes to the mirror's existing default branch" ([docs] `/guides/repositories/branch-rules`).
- `refs/heads/entire/unmirrored/*` "skip the forward entirely, and a GitHub sync does not affect them in either direction". They live in one region only and "Entire does not currently back up Entire-native branches" ([docs] `/guides/repositories/entire-native-branches`). This is the path behind Entire's headline benchmark: "That direct path is what powers the ForgeMark numbers" ([blog-network]).
- The other direction, GitHub → Entire, uses the same sync pipeline, "in production for months for GitHub mirrors". If GitHub blocks Entire's addresses, "existing mirrors stop syncing new pushes" ([docs] `/guides/repositories/troubleshooting`).
- A mirror can be *detached* to become a native repository, keeping "identity, branches, tags, and existing trails and discussions" ([docs] `/guides/repositories/repository`).

```mermaid
sequenceDiagram
  participant C as Client
  participant M as Mirror cell (EntireDB)
  participant GH as GitHub
  C->>M: push main + refs/entire/checkpoints/…
  M->>M: store objects (staged, promoted)
  M->>GH: forward the push
  alt GitHub accepts
    GH-->>M: ok
    M->>M: CAS local refs
    M-->>C: accepted
  else GitHub rejects (rules, auth, non-fast-forward)
    GH-->>M: rejected
    M-->>C: rejected, local refs unchanged
  end
  Note over GH,M: A push made straight to GitHub reaches the mirror later through sync (notification, then fetch)
```

**After the ref moves.** Three public surfaces show that a ref change is published as an event:

- `GET /repos/{repo_id}/refs/events` "Streams live ref (branch/tag/HEAD) changes as they happen — a push, not a poll — with rapid updates to the same ref coalesced to at most one event roughly every 200ms", with a snapshot on connect and no replay ([docs] `/api-reference/git/refs/stream-live-ref-branchtaghead-change-events-for-a-repository`).
- Plugin webhooks `ref.created`, `ref.updated`, `ref.deleted` ([docs] `/guides/api/plugins/webhooks`; API reference "Webhooks").
- The search pipeline's "event stream" ([blog-search]).

The open helper library [go-nuts] describes itself as "A small, dependency-light toolkit over nats.go for building NATS and JetStream services" (`README.md:7-12`, relayed). *NATS JetStream* is a message broker with durable streams: publishers append messages, and each named consumer tracks its own position and acknowledges or rejects ("naks") each message. The library's comments tie it to the forge's services:

| Service named | Consumer or stream named | Retry settings pinned in tests | Source in [go-nuts] |
| --- | --- | --- | --- |
| "entiredb" | `repoops` (subjects such as `repo.ops.v1.teardown`) | "5s doubling capped at 30s, MaxDeliver -1 (unlimited)" | `backoff/backoff_test.go:379-380, 464` |
| "entiredb" | `permswebhook` | "5s doubling capped by the consumer's configured ceiling" | `backoff/backoff_test.go:396` |
| "entire-api" | `ingest` | "1s doubling capped at 300s, MaxDeliver 8" | `backoff/backoff_test.go:421-422` |
| "entire-search" | `search-indexer-refs` on stream `repo_refs_v1`, dead letters to `repo_refs_dlq_v1` | `MaxDeliver: 6` | `jsconsumer/retry.go:480-507` |
| "mirror-pipeline" | `fanoutengine` | (source of the backoff fix) | `backoff/backoff.go:29-30`, relayed |

The consumer code was "Lifted from entire-api's internal/jsconsumer" (`jsconsumer/jsconsumer.go:43`). Publishers set a `Nats-Msg-Id` header, "the broker-side dedup key within the stream's duplicate window" (`natsmsg/publish.go:77-78`, relayed), which is how a retried publish avoids creating a duplicate event. The same comments mention Kubernetes pods with KEDA autoscaling, declaratively provisioned streams, and mutual TLS between every service and NATS (`README.md:43, 165-166`; `connect.go:32-37`, relayed).

So the use of NATS JetStream by these services is stated in Entire's own open code, though not in any blog post or docs page. What remains **inference** is the wiring: that the git server publishes one ref event per accepted ref update to `repo_refs_v1`, and that checkpoint ingest, trail triggers and plugin webhooks all consume that stream.

**The sync worker.** The service that keeps mirrors current is called "mirror-pipeline" in [git-sync]'s notes. Its worker runs with a "replicate, prune, tags" policy and gets its credentials as "installation / repo-scoped tokens at the transport layer" ([git-sync] `internal/syncer/git_http_backend_test.go:1111-1112`; `CHANGELOG.md:157`, relayed). `git-sync` itself "mirrors refs from a source remote to a target remote without creating a local checkout", streaming the source's pack straight into the target's receive-pack ([git-sync] `README.md:5, 135`, relayed). Creating a mirror "waits for the initial GitHub→EntireDB clone" ([forgemark] `scripts/compare-local.sh:237-238`, relayed), and large sources are bootstrapped in batches with a 512 MiB default pack size ([git-sync] `internal/strategy/bootstrap/bootstrap.go:29`, relayed).

**Tamper evidence.** Native repositories carry a gittuf *Reference State Log*: "a cryptographically verifiable, append-only ledger" stored "in the repository itself", showing "the recorded push actor, time, signer, and history for branches, tags, and checkpoints" ([docs] `/guides/repositories/reference-state-log`). The verifier reads `refs/gittuf/reference-state-log` and checks hard-coded Entire root-of-trust and per-cluster signer fingerprints ([rsl], as recorded in `how-entire-works.md` §3.7). **Inference:** the cell signs and appends one RSL entry per accepted ref update.

**Git reads over REST.** The web UI, agents and plugins do not need to clone to read: the region API serves branches, tags, refs, commits, compare, unified diff, merge base, tree and raw file ([docs] `/guides/api/apis`, "Git").

**Testing.** "We test every change to EntireDB using Antithesis' deterministic simulation testing platform", which found "a case where a fetch could return a half-written packfile" ([blog-center]).

### 5.4 Infrastructure and vendors

- AWS: "Cloud infrastructure", in customer-selected regions; cluster names are AWS regions (`aws-us-east-2`, `aws-eu-central-1`) ([subproc]; [blog-network]). The entry load balancer is called "the ALB" in [forgemark] (`internal/bench/endpoint.go:98-99`, relayed).
- NATS JetStream, Kubernetes and KEDA, self-run as far as the sources show ([go-nuts], above). No NATS vendor appears in [subproc].
- Cockroach Labs: "Cloud infrastructure", in customer-selected regions ([subproc]). The blog says the ref database is "PostgreSQL". **Inference:** the ref database is CockroachDB, which speaks the PostgreSQL protocol; Cockroach Labs is the only database vendor listed and is listed per customer region. No source says so.
- Cloudflare: "Cloud infrastructure", global ([subproc]). Its role (DNS, proxy, object storage) is **unverified**.
- go-git as the git implementation; Antithesis for testing ([blog-center]).
- Datadog and incident.io for operations ([subproc]).

### 5.5 Unknown

- Node storage: local disks or network volumes, pack maintenance and garbage collection, how repair and catch-up work.
- Which credential the mirror uses to forward a push to GitHub: the GitHub App's installation token, or a token belonging to the pushing user. The docs say only that pushes are "authenticated with GitHub" and that a user who lost GitHub access "can no longer push mirrored branches". The sync worker (GitHub → Entire) uses "installation / repo-scoped tokens", but that is the read direction. **Unverified.**
- How the cell learns of a push made directly to GitHub (the GitHub App's webhook is the obvious route; **inference**).
- The ForgeMark figures (418 pushes per second, "up to 89x faster than GitHub") are Entire's own, measured on the unmirrored path. Not reproduced here.
- Whether SSH transport exists. Only `entire://` over HTTPS appears in the sources read.
- EntireDB is announced for open-sourcing "in the coming months" ([blog-center]); until then all of the above is the vendor's description.

## 6. Memory

### 6.1 What the user gets

Entire calls this "Continuous Memory": "CI brings code together. CD ships it. Continuous Memory carries the understanding forward" ([blog-forge]). It is two CLI plugins, "open source and local first" (same post):

- `entire-graph`: "a precomputed map of your Git repository: ranked code search plus definitions, callers, types, routes, and change impact".
- `entire-brain`: "indexes your agent sessions and attaches them to the graph to create durable memories".

A team can share brain memories through the forge: `entire brain connect` "sends repository memory records across branches and receives the team's shared memories" ([docs] `/guides/brain/storage-and-sync`).

### 6.2 How it is built

The local mechanics are in `how-entire-works.md` §3.7b and are not repeated: tree-sitter parsing into SQLite for the graph; facts distilled from checkpoints by running the user's own agent CLI headless; BM25 retrieval through SQLite FTS5; no embeddings; delivery into the agent by hooks and managed blocks in `AGENTS.md` / `CLAUDE.md`.

**The forge's part is small.**

- One store per repository. Connecting "records the target and attempts a sync immediately"; afterwards "Brain can sync when memory extraction finishes, when you commit or push, and during background maintenance" ([docs] `/guides/brain/storage-and-sync`).
- What crosses the wire: "repository memory records across branches". Not the local Brain directory and not the separate global store (same page).
- Protocol: NDJSON upload and paged download at `{cell}/api/v1/brain/repos/{id}/facts`, with a token minted per sync through `entire auth token`; there is no conflict resolution, and conflicting facts sit side by side ([brain] `internal/factsync/perfact.go`, `internal/cli/hosted_sync.go`, as recorded in `how-entire-works.md` §3.7b). *NDJSON* is one JSON object per line.
- Merging is by identity: a fact's ID is a hash of its normalised text plus paths ([brain] `factmerge/record.go`), so two clones that distil the same fact upload the same ID. "Migration combines records with the same memory ID and keeps their source references and status. Memories with different IDs remain separate, even when their text is similar" ([docs] `/guides/brain/storage-and-sync`).

So the server is a per-repository set of content-addressed records with union-merge semantics. All intelligence (distilling, deduplication, ranking) stays on the client.

**The other memory on the forge is search.** The blog describes Continuous Memory as syncing "sessions and prompts into the Git repository" and making them "constantly available and searchable to coding agents" ([blog-forge]). Checkpoint refs (section 2) plus semantic search (section 3) are that path; the brain store is an addition to it, not a replacement.

```
 clone A                         forge cell                        clone B
┌───────────────┐   NDJSON     ┌────────────────────┐   pages    ┌───────────────┐
│ checkpoints → │ ───upload──▶ │ facts for repo R   │ ─download▶ │ local brain   │
│ distill (own  │              │ keyed by fact ID   │            │ store (SQLite │
│ agent CLI) →  │ ◀─download── │ (union, no         │ ◀─upload── │ FTS5) → hooks │
│ local facts   │              │ conflict handling) │            │ → agent       │
└───────────────┘              └────────────────────┘            └───────────────┘
```

### 6.3 Infrastructure and vendors

- None specific to memory in the sources. The hosted store sits behind the region API of the repository's cell.
- Distilling uses whatever agent CLI and model account the user already has; Entire's model vendors are not involved ([brain] `internal/cli/internal/base/agent_args.go`).

### 6.4 Unknown

- What the hosted store ("brainstore") is built on, its limits, retention and access rules beyond repository access. **Unverified**; closed.
- Whether hosted review agents or hosted search read the brain store. No source says they do.
- The "up to 71% on tokens" figure for `entire-graph` is Entire's own claim with no data in the repository (`how-entire-works.md` §3.7b).

## 7. End to end: one push through the whole system

Setup for the example: a GitHub repository `acme/api` mirrored into `aws-us-east-2`; the developer's `origin` is the `entire://` mirror; the capture CLI is enabled; the branch `add-rate-limiting` is linked to an open trail; the project has the Code review preset agent with a push trigger; the repository has the Findings and Human Review gates on. Steps 1 to 3 are the capture CLI (see `how-entire-works.md`); the rest is the forge. Each step is marked **S** (stated by a source cited earlier) or **I** (inference).

| # | Where | What happens | Basis |
| --- | --- | --- | --- |
| 1 | Laptop | The agent edits files; the developer commits. `prepare-commit-msg` adds `Entire-Checkpoint: 01K…`; `post-commit` writes the checkpoint tree to `refs/entire/checkpoints/<shard>/01K…` and queues it | S ([cli]) |
| 2 | Laptop | `git push origin add-rate-limiting`. The `pre-push` hook pushes the queued checkpoint refs to the same remote | S ([cli]) |
| 3 | Laptop | Git starts `git-remote-entire`. It loads the login JWT from the keyring (refreshing it if needed), asks the cluster entry domain for `info/refs`, gets `307` + `X-Entire-Replicas`, and picks a node | S (§1.2, §5.3) |
| 4 | Cell | The node checks the bearer and that the user has write access (for a mirror: copied GitHub collaborator permission) | S for the rule (§1.2); I for where it is checked |
| 5 | Cell | Pack is staged on at least two nodes in different availability zones, validated, promoted | S (§5.3) |
| 6 | Cell → GitHub | Because this is a mirror and the branch is not under `entire/unmirrored/`, the push, including the checkpoint refs, is forwarded to GitHub | S (§5.3; `how-entire-works.md` §3.7) |
| 7 | Cell | GitHub accepts; the cell compare-and-swaps the refs in its ref database. The push returns to the developer | S |
| 8 | Cell | Ref-change events are published: one for the branch, one per checkpoint ref | S that events exist (§5.3); I that all consumers share one stream |
| 9 | Cell | A Reference State Log entry would be signed here on a native repository. The docs describe the RSL for "repositories hosted on Entire", so not for this mirror | S |
| 10 | Other regions | If the repository has placements elsewhere, `git-sync` copies the new ref state to them | S |
| 11 | Cell | Checkpoint ingest reads the new checkpoint tree, parses `metadata.json` and the transcript, stores rows, and links them to the commit that carries the trailer | I for the mechanism; S that rows exist and what the API returns (§2.2) |
| 12 | Cell → turbopuffer | A search consumer diffs old head and new head, strips tool output and thinking, chunks prompts, assistant prose and commit messages, embeds them and writes them to the region's index. Commit text is searchable "in seconds", transcript text in about a minute | S (§3.2) |
| 13 | Cell | Code search is **not** updated: the push was not to the indexed branch | S (§3.2) |
| 14 | Cell | The trail's change now has a new head. Approvals may reset (gate setting). Findings on older code may be marked stale | S (§4.2) |
| 15 | Cell → sandbox | The agent scheduler matches the push trigger (change open and ready, filters pass), creates a run pinned to base and head SHAs, and a worker in a Daytona or E2B sandbox claims it, checks out the head, and runs the harness | S for triggers and sandboxes; I for hosted claim mechanics (§4.2) |
| 16 | Cell → plugins, GitHub | Subscribed plugins get a signed `ref.updated` webhook and start CI. GitHub Actions also runs, because GitHub received the push in step 6 | S |
| 17 | Sandbox → cell | The agent returns a reading (score and rationale) and findings. The server validates them against the schema and stores them. Tokens used are metered against the owner's credit | S (§4.2) |
| 18 | Cell | Gates are re-evaluated: Findings blocks if any unresolved finding is at or above the threshold; Human Review waits for approvals; Checks reads GitHub's check results | S |
| 19 | Browser / CLI | The trail page and `entire trail watch` receive events over SSE and show the new score, findings and gate states. The commit page shows the checkpoint, its sessions and the diff. `entire search` finds the session | S |
| 20 | Laptop, later | If `entire brain` is connected, a later distill and sync uploads new facts for this repository | S (§6.2) |
| 21 | Browser | When gates pass, someone selects Merge. For this mirror the merge goes through the linked GitHub pull request, and the result reaches Entire by sync. For a native repository the cell performs the merge itself and moves the base branch | S (§4.2) for both statements; the mechanics are closed |

```mermaid
flowchart TD
  A["1-2. commit + git push\n(branch ref + checkpoint refs)"] --> B["3-4. remote helper: discover node, bearer JWT"]
  B --> C["5. objects staged + promoted on 2 AZs"]
  C --> D{"6. mirror branch?"}
  D -- yes --> E["forward to GitHub"] --> F{"accepted?"}
  F -- no --> X["push rejected"]
  F -- yes --> G
  D -- "no (native or entire/unmirrored/)" --> G["7. CAS refs in ref database"]
  G --> H(["8. ref-change events"])
  H --> I["10. sync to other regions (git-sync)"]
  H --> J["11. checkpoint ingest -> viewer rows"]
  H --> K["12. semantic index (turbopuffer)"]
  H --> L["13. code index (default branch only)"]
  H --> M["14-15. trail: new head, start review agents"]
  H --> N["16. webhooks to CI plugins"]
  M --> O["17. readings + findings"]
  N --> P["check results"]
  O --> Q["18. gates"]
  P --> Q
  Q --> R["19. SSE to browser and CLI"]
  Q --> S["21. merge when gates pass"]
```

## 8. What a minimal version of each part requires

These are requirements that follow from what each part does, stated as facts. They are not a design for this project and choose nothing.

**Accounts and login**

- A user store and a way to prove identity. Delegating sign-in to an existing identity provider (for example GitHub OAuth) removes the need to store passwords.
- A token issuer: something that signs short-lived access tokens and stores refresh tokens so they can be revoked.
- For a CLI: either the device authorization flow (needs a device-code table and a polling endpoint) or the loopback redirect flow (needs PKCE). A headless machine can only use the first.
- A secure place for the token on the client (OS keyring; a 0600 file as fallback).
- Every API and the git endpoint must verify the same token and map it to a user.
- A permission check per repository. If repositories are GitHub repositories, the permission source can be GitHub's collaborator API, which then needs a GitHub App or OAuth scope that can read it and a cache with a refresh rule.
- Not required at small scale: multiple jurisdictions, federation, token exchange, service accounts, plugin credentials.

**Checkpoint ingest and web viewer**

- A way to learn that checkpoint refs changed: a hook in one's own git server, or a webhook from the host (GitHub's push webhook fires for any ref, including refs outside `refs/heads/`; whether it fires for every custom ref in bulk pushes should be confirmed before relying on it).
- Read access to the git objects: a clone or fetch of `refs/entire/checkpoints/*` (GitHub does not show these refs in its UI, and a default `git clone` does not fetch them, but they can be fetched by explicit refspec).
- A parser for the checkpoint tree: `metadata.json`, `transcript.jsonl` (the compact format documented in [cli] `transcript/README.md`), `full.jsonl`, `prompt.txt`.
- A store for the parsed rows, with ingest that is idempotent (the same ref and commit hash processed twice must not duplicate) and that handles ref deletion.
- The join from commit to checkpoint: parse the `Entire-Checkpoint` trailer out of commit messages on each branch.
- A diff source for the *Changes* tab: the code repository's own objects.
- A web UI that renders a transcript as a tree with collapsible tool calls. Transcripts are large; pagination or streaming is needed.
- Access control identical to the repository's, because transcripts can contain anything the agent saw.

**Search**

- An index of text chunks with at least keyword (BM25) ranking. PostgreSQL full-text search or SQLite FTS5 provide this without another service. Entire's own memory plugin dropped embeddings after finding BM25 "matched or beat" them on its eval ([brain] `README.md:307-312`), which shows keyword-only is a defensible starting point for this kind of text.
- A chunker that keeps user prompts and assistant prose and drops tool output, thinking and code blocks (Entire's stated rule).
- An index update on each ingest and a delete path.
- Per-result metadata to filter by repository, branch, author and date, and to enforce access.
- For semantic search in addition: an embedding model (an API or a local model), a vector column or vector store, and a merge rule for the two result lists. A reranker is optional.
- For code search: a text index over one branch's tracked files. At small scale `git grep` on a server-side clone answers literal queries with no index.

**Trails, gates and review agents**

- Tables for trail, change, review, finding, approval, event; a number sequence per project or repository.
- Optimistic concurrency (a version column surfaced as an ETag) and idempotency keys on creates, because both humans and agents retry.
- A trigger on push that finds the open change for the branch.
- A job runner for review agents: a queue with claim, deadline and at-least-once completion; a clean checkout of a pinned commit; an agent harness run with read-only tools; a JSON schema for the result; validation before storing.
- Isolation for that job. Entire uses rented sandboxes; its self-hosted worker instead relies on the harness's restricted mode and says so ("Isolation relies on Claude's restricted-mode enforcement, not an OS sandbox"). Running an agent on untrusted repository content with shell access needs a real sandbox.
- A model account to pay for the reviews, and a spending limit.
- Gate evaluation as a pure function of stored evidence (head commit, approvals, unresolved findings, check results) recomputed on every change.
- A merge executor. If the code lives on GitHub, merging can be delegated to GitHub's pull request API, as Entire does for mirrors. Otherwise the server must create the merge commit and move the branch with a compare-and-swap.
- A way to push updates to the page (SSE, or polling at small scale).

**Git hosting and mirrors**

- The smallest working git host is stock git: `git http-backend` behind a web server that authenticates requests, or SSH with one bare repository per project. That gives smart HTTP, packs and atomic ref updates on one disk.
- Durability then depends on that disk: backups or replication are a separate requirement.
- Hooks (`pre-receive`, `post-receive`) are the standard place to enforce branch rules and to emit the ref-change event that the other parts need.
- A custom `entire://`-style remote helper is only needed for node discovery and failover; with one server, plain `https://` remotes and a git credential helper carry the token.
- A mirror of a GitHub repository needs: an app or token that can fetch it; a webhook or poll to learn of upstream pushes; a bare repository kept current with `git fetch --prune` using a mirror refspec; and, to accept pushes, forwarding to GitHub before moving the local ref.
- Not needed to make the other five parts work: a custom git server, a separate ref database, multi-node quorum writes, multiple regions, a signed ref log. `how-entire-works.md` already notes this is "by far the largest item and is not needed for any earlier stage". The checkpoint refs can live on GitHub and be read from there.

**Memory**

- Locally: read access to checkpoints, a model to distil facts (Entire uses the user's own agent CLI), and a keyword index (SQLite FTS5).
- A delivery mechanism into the agent's context: a hook that injects text, or a managed block in the agent's instruction file. Entire found that agents "rarely query it unprompted" (`how-entire-works.md` §3.7b), so a pull-only tool is not enough.
- For team sharing: one authenticated endpoint per repository that accepts and returns records keyed by a content hash. No merge logic is required on the server if IDs are content-addressed.
- The code graph (`entire-graph`) is independent of the forge and of the brain.

## 9. What could not be verified

**Closed server, no primary source**

- All database schemas; the storage engine of EntireDB nodes; Core's database.
- Whether the "PostgreSQL" ref database is CockroachDB (blog says PostgreSQL; subprocessor list names Cockroach Labs and no other database vendor).
- Which service publishes ref events and which consumers do what. NATS JetStream, the stream `repo_refs_v1` and the consumer names come from comments in [go-nuts]; the wiring between them is inferred.
- Which upstream identity provider Core uses for interactive sign-in, and the access-token lifetime (sources give one hour and eight hours).
- How checkpoint ingest is triggered, what it stores, and whether GitHub-only repositories are copied in full.
- Where attribution percentages are computed.
- The embedding model, reranker model, chunking parameters, and code search engine; what Cohere does.
- How review-agent runs are queued and leased to hosted sandboxes; how code and model credentials enter a sandbox.
- Merge strategies for native repositories; how the linked GitHub pull request is managed for mirrors.
- Which GitHub credential forwards a mirror push.
- What the hosted brain store is built on.
- The web app's stack and hosting; Cloudflare's exact role.

**Not checked by me**

- The web app itself. I did not sign in; every screen described comes from docs and marketing pages.
- The hosted login page's sign-in options.
- Performance figures: 418 pushes per second, "up to 89x faster", "around 100 milliseconds" median code search, 81/90 versus 70/90 on Searchmark, "up to 71%" token savings. All are Entire's own numbers. The benchmark tools are open; I did not run them.
- Citations marked "relayed" were read by a delegated reader who returned path, line and quote; I spot-checked about a dozen of the delegated findings by searching the files (those are cited without the word "relayed") and all matched; the ones still marked "relayed" I did not re-read. Facts cited "as recorded in `how-entire-works.md`" come from that earlier pass.
- `entire-judge` (`21e90075f88c`), `entire-run` (`2558ec09d74b`), `entire-investigate` and `pgr` (`2e702e6521ef`) were read and contain nothing about the forge: they are local tools. `pgr` is a ripgrep-based code search experiment, not a PostgreSQL component.
- `entireio/searchmark` was not read.

**Disagreements between sources**

- Regions: [blog-center] (October) lists US, Europe, India, Australia; [blog-region] and the docs (November) add Singapore, Brazil and the UK. The later list is current.
- Hostnames: docs and CLI use `entire.io` hosts (`auth.entire.io`, `api.entire.io`) while the site is `entire.com`; the docs say a move "from `entire.io` to `entire.com`" is planned ([docs] `/guides/api/regions-and-routing`).
- Marketing says "Sensitive data never leaves your machine" ([site] https://entire.com/features/sessions); the security page says "Treat redaction as a safety net rather than a guarantee" ([docs] `/security`).
- The docs security page lists shadow branches holding "raw, unredacted snapshots of your working tree" as local working storage and says it was verified against CLI 0.10.2; the current CLI source says shadow branches are no longer written (`how-entire-works.md`, summary table). The docs page is older than the code read.
