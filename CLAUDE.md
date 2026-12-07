## Agent skills

### Issue tracker

Issues, specs and wayfinder maps live in this repo's GitHub Issues, via the `gh` CLI. See `docs/agents/issue-tracker.md`.

### Triage labels

The five default triage labels are used unchanged (`needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`). See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: one `GLOSSARY.md` and `docs/adr/` at the repo root. See `docs/agents/domain.md`.

## Commits

- Every commit is authored by the repo owner's GitHub account. Never add `Co-Authored-By` lines, "Generated with Claude" lines, or any other AI attribution to commit messages, pull requests or issues.
- Before the first commit on a new clone, check `git config user.email` is the owner's GitHub address (the `users.noreply.github.com` form works). If it is unset or a machine-local address, set it for this repo first, from `gh api user`.
- Push with the `gh`-authenticated account.
