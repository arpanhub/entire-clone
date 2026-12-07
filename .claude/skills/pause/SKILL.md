---
name: pause
description: Save all work in this repo to GitHub so it can be continued on another device. Updates the handoff note, commits, and pushes.
disable-model-invocation: true
---

The user is leaving this device. Get everything needed to continue elsewhere into GitHub. Anything not pushed is lost to the other device, including this conversation.

1. Run `git status` and `git diff` to see what changed. Leave out anything that looks like a secret (`.env`, keys, credentials) and tell the user; never commit it.
2. Rewrite `docs/HANDOFF.md` from this session. It replaces the conversation, so write it for a reader with no context:
   - **Where we are**: the current stage and what was just finished.
   - **In progress**: anything half done, with file paths, and the state it is in (tests passing or failing).
   - **Next step**: the single next action, including the exact slash command to type if there is one.
   - **Open questions**: decisions waiting on the user.
   - **Tracker**: the wayfinder map and any claimed or in-progress issues, by title with link.
   Keep it under a page. Decisions belong in issues or ADRs; link to them and do not restate them.
3. Stage the changes and commit with a message that says what was done this session (subject line, then a short body). Do not use a generic message like "pause" or "wip". Follow the Commits rules in `CLAUDE.md`: the owner is the only author, with no AI attribution lines.
4. Push the current branch (`git push -u origin HEAD`). If the push is rejected, run `git pull --rebase` and push again; if that conflicts, stop and show the user. Never force-push.
5. Confirm with `git status -sb` that the branch is not ahead of its remote, then tell the user the branch name, the commit, and that it is safe to leave.
