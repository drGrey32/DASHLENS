# DASHLENS

## Commits

- Make every commit with this author and committer:
  `drGrey32 <74193751+drGrey32@users.noreply.github.com>`
  Before the first commit in a session, run:
  `git config user.name "drGrey32"` and
  `git config user.email "74193751+drGrey32@users.noreply.github.com"`
- Use only the GitHub noreply email above. Do not put a private email address in commits.

## Versions and branch

- Bump `VERSION` in `index.html` (semantic version: major.minor.patch) with every change that is pushed.
- Work on `main` only. Commit and push to `main`. Do not make other branches.
- After every push, tell the user which version was pushed.

## Design standard (HighBar)

The interface follows HighBar (in `highbar/`, a git submodule pinned to one version; the version is in
`highbar/VERSION`) and the app's own `DESIGN.md`. Read them before you change the interface.

@highbar/AGENT-RULES.md
@DESIGN.md

- Get the submodule after a clone: `git submodule update --init highbar`. In a Claude Code cloud session, the HighBar
  repository must be attached to the session too (it is private).
- Turn on the pre-commit check once for each clone: `git config core.hooksPath .githooks`.
- `.claude/settings.json` runs the HighBar check after each edit (`highbar/checks/hooks/post-edit.mjs`).
- `highbar.baseline.json` lists the findings that were known when the app adopted HighBar 13.4.1. They are not fixed
  yet (owner decision 2026-12-09). Do not add a new finding to it to make a change pass.
- To audit a change: `node highbar/checks/highbar-audit-pack.mjs --since main --out audit-pack.md`, then follow
  `highbar/ADOPT.md`, step 6 (the worksheet for every rule, at most 2 changes for each auditor).
- To move to a newer HighBar version, read `highbar/CHANGELOG.md` first, check out the new version in `highbar/`, and
  bump the app version.
