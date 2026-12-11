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
- HighBar 16 (since 2026-12-11) has two review gates that no script finds. TELL-95: no look that reviewers date more
  than 5 years back, unless `DESIGN.md` records a period purpose that the owner agreed to. TELL-96: before each major
  release and for each new screen type, a blind comparison of each key screen with 4 current top-quality references;
  5–10 people judge, a model only pre-checks; score with `node highbar/checks/cj-score.mjs`.
- To move to a newer HighBar version, read `highbar/CHANGELOG.md` first, check out the new version in `highbar/`, and
  bump the app version.

### How to audit (the owner says "audit", "audit against HighBar" or "release audit")

Always use the HighBar audit pack. Do not read the rule files (`highbar/rules/`, `highbar/agent/rules-compact/`)
to do an audit: the pack holds the rules that apply, as yes/no questions. Read a rule file only when one finding is
not clear.

1. Check that `highbar/VERSION` exists. If it does not, run `git submodule update --init highbar`. If that fails (in a
   cloud session, the private HighBar repository is not attached), stop and tell the owner. Do not audit without the
   pack.
2. Make the pack and log it:
   - a change: `node highbar/checks/highbar-audit-pack.mjs --since main --out audit-pack.md --log highbar-audits/packs.jsonl`
   - a release audit: the same command with `--all` in place of `--since main`
   - after a fix in the same session: `--after audit-pack.md` (about 2,000 tokens)
3. Follow `highbar/ADOPT.md`, step 6:
   - The auditor writes one worksheet line for every rule of sections 1 and 2 (`<ID> yes|no|n/a <evidence>`), then the
     table `| Rule ID | where | problem | fix |` from the "no" lines. At most 2 changes for each auditor.
   - When the pack splits (`audit-pack-areas/`), give each area file to one subagent on a medium model; the tells area
     and the joined table go to the large model.
   - Then one subagent on a small model reads only the joined table and the rules it cites, and removes each row that
     the code or the screen does not support.
4. Save the final table as `highbar-audits/<date>-<short name>.md` and commit it with `highbar-audits/packs.jsonl`.
   Each quarter, run `node highbar/checks/rule-stats.mjs --log highbar-audits/packs.jsonl --results highbar-audits`
   and give the result to the owner.
