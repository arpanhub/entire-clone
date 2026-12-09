# Handoff

Updated 2026-12-09.

## Where we are

Planning; no code yet. The goal is to learn how Entire works by cloning its capture CLI, then build something of our own.

The wayfinder map is charted and three research tickets are resolved. The hands-on ticket is under way: Entire's CLI has been installed and tried on a throwaway repo, and two lesson pages were written from what was seen.

- Map, with destination, standing decisions and decisions so far: [Map: capture CLI](https://github.com/arpanhub/entire-clone/issues/1).
- Terms: `GLOSSARY.md`. Commit rules: `CLAUDE.md`.
- Research: `docs/research/how-entire-works.md` on `main`; three more on unmerged branches `research/forge-deep-dive`, `research/language-options`, `research/release-practice` (read with `git show origin/<branch>:docs/research/<name>.md`).
- Lessons: `learn/how-entire-works.html` and `learn/how-sessions-travel.html`. Open them in a browser. Both are also published as private Claude artifacts named "How Entire Works" and "How a Teammate Gets Your Session".

## In progress

[Hands-on with Entire](https://github.com/arpanhub/entire-clone/issues/5) is claimed and open. Its latest comment lists everything observed so far and what is still to try:

- work with no commit, to see what Entire holds in between;
- a commit typed by hand in a terminal, where Entire should ask whether to link the session;
- whether the trailer is only added when committed files overlap the session's files;
- `entire session resume`, `entire checkpoint explain --generate`, and what telemetry sends.

The throwaway repo is the private [arpanhub/entire-playground](https://github.com/arpanhub/entire-playground), with one checkpoint pushed. On another device: install Entire (`brew install --cask entireio/tap/entire`), clone that repo, and run `entire enable` in it to record new sessions. The local stand-in remote and teammate folders from the first device are not needed.

## Next step

Continue the hands-on ticket:

```
/mattpocock-skills:wayfinder https://github.com/arpanhub/entire-clone/issues/5
```

`/wayfinder` and `/teach` can only be started by the user typing them.

## Open questions

- A `/teach` lesson on the forge, built from the deep-dive research, has not been started.
- Which features the user wants to write by hand: to settle in the Lesson plan for stage A ticket.
- All other open decisions are tickets on the map.

## Tracker

Map: [Map: capture CLI](https://github.com/arpanhub/entire-clone/issues/1).

- Claimed: [Hands-on with Entire](https://github.com/arpanhub/entire-clone/issues/5).
- Ready: [Name and command](https://github.com/arpanhub/entire-clone/issues/6), [Lesson plan for stage A](https://github.com/arpanhub/entire-clone/issues/8), [Language choice](https://github.com/arpanhub/entire-clone/issues/9).
- Blocked: [Compatibility with Entire](https://github.com/arpanhub/entire-clone/issues/7) (waits on Hands-on), [Stage A behaviour](https://github.com/arpanhub/entire-clone/issues/10) (waits on Hands-on, Name and command, Compatibility, Language choice).
