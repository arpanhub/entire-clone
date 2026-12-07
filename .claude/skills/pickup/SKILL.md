---
name: pickup
description: Continue work in this repo after a /pause, usually on another device. Fetches the latest commits and reports where things were left.
---

The user is picking up work that was paused, possibly on another device. This session has none of the earlier conversation.

1. Run `git status -sb`. If there are uncommitted local changes, stop and ask the user before pulling.
2. Run `git fetch --all --prune`, then `git pull --rebase` on the current branch. If other remote branches have newer commits than this one, say so.
3. Read `docs/HANDOFF.md`, then `CLAUDE.md` and the files it points to under `docs/agents/`.
4. Show `git log --oneline -10`, and list open issues with `gh issue list --state open`, noting the wayfinder map (label `wayfinder:map`) and anything assigned.
5. Check the device is ready: `gh auth status` works, and the `mattpocock-skills` plugin is installed. If not, tell the user what to run.
6. Tell the user in a few lines where things stand and the next step from the handoff note. Do not start the work until they say so.
