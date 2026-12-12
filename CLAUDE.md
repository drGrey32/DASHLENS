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
- HighBar 16 and later (since 2026-12-11) have two review gates that no script finds. TELL-95: no look that reviewers date more
  than 5 years back, unless `DESIGN.md` records a period purpose that the owner agreed to. TELL-96: before each major
  release and for each new screen type, a blind comparison of each key screen with 4 current top-quality references;
  5–10 people judge, a model only pre-checks; score with `node highbar/checks/cj-score.mjs`.
- Each audit request moves the app to the newest HighBar first (step 1 of "How to audit"). To move at another time,
  run the same step 1, or read `highbar/CHANGELOG.md` first, check out the new version in `highbar/`, and
  bump the app version.

### How to audit (the owner says "audit", "audit UI/UX as per HighBar", "release audit" or a similar request)

Use the HighBar audit pack only. Do not read `highbar/rules/` or `highbar/agent/rules-compact/` for an audit; open
one rule only when a finding is not clear.

1. Take the newest HighBar first:
   `git submodule update --init highbar && git -C highbar fetch -q origin main && git -C highbar checkout -q FETCH_HEAD && node highbar/checks/highbar-update.mjs`.
   Do what its last line says. `STATUS same`: audit. `STATUS ready`: bump the app version, run the app tests, commit
   the moved `highbar` pin as "Move to HighBar X", push, tell the owner both versions, then audit. `STATUS blocked`:
   the pinned version is back in `highbar/`; audit with it and give the owner the errors (never add them to the
   baseline). If the submodule cannot be fetched (in a cloud session, the private HighBar repository is not
   attached), stop and tell the owner; if only the update fails, audit with the pinned version and say so.
2. Make the pack and log it. Each audit request, except "release audit" or "full audit", audits only what changed
   since the last audit, and the rules that HighBar changed since then:
   - `node highbar/checks/highbar-audit-pack.mjs --since last --out audit-pack.md --log highbar-audits/packs.jsonl`
   - "release audit" or "full audit": the same command with `--all` in place of `--since last`.
   - after a fix in the same session: add `--after audit-pack.md` and write to `audit-pack-2.md`.
3. Audit as `highbar/ADOPT.md` step 6 says: a worksheet line for every rule of sections 1 and 2, then the table of
   the "no" lines. Give each file of `audit-pack-areas/` to one subagent: the tells file and the joined table to the
   large model, the other batches to a medium model. Read the lines that "Where" names first. Then one small-model
   subagent removes each row that the code or the screen does not support.
4. Save the table as `highbar-audits/<date>-<short name>.md` and commit it with `highbar-audits/packs.jsonl`: the
   next audit starts from this one. Each quarter, run
   `node highbar/checks/rule-stats.mjs --log highbar-audits/packs.jsonl --results highbar-audits` and give the result
   to the owner.
