# renovate-config

Shared Renovate config presets for my repos. Each preset's `description` says what it does in full;
this page only says which to pick.

Extend `github>cddude229/renovate-config` (`default.json`) in every repo, then add whichever of these
fit, as `github>cddude229/renovate-config:<name>`:

- **Schedule:** `weekly` limits dependency updates to Saturday instead of Wednesday and Saturday. List
  it after the default preset, since the later preset's `schedule` wins.
- **JavaScript/TypeScript:** `npm` or `pnpm`. Both extend `js`, which groups major Node.js and ESLint
  updates, holds TypeScript on 6 and automerges lock file maintenance on Sunday.
- **Go:** `go`.
- **Scala (Maven or sbt):** `scala`.

## How settings combine

Settings a repo sets itself replace the preset's value, except for `packageRules`, `postUpdateOptions`,
`customManagers`, `ignoreDeps`, `vulnerabilityAlerts` and `lockFileMaintenance`, which merge with it.
Rules a repo adds therefore run after the preset's rules and win any conflict.

The default preset puts every update it automerges in one `non-major dependencies` PR, so a repo gets
one automerged PR per run. The other presets' groups cover major updates only; a group that also matched
minor or patch updates would pull them out of that PR. Each update that isn't automerged (majors, `0.x`
minors) opens as a draft.

A repo's own group rules run last, so limit them to `"matchUpdateTypes": ["major"]` too. Otherwise the
repo gets extra PRs, and a group that mixes automerged and manual updates doesn't automerge but can still
open ready for review, because it takes `draftPR` from whichever update sorts first.

If one update breaks the `non-major dependencies` PR, the rest wait with it. Hold that update back with
`allowedVersions` in the repo until it's fixed. There's no limit on open PRs, because
Renovate counts drafts towards one: an unattended draft would block the automerged PR.

Presets reference each other by full name (`github>cddude229/renovate-config:js`), so a preset always
loads the presets it extends from `main`, even when tested from a branch.

## Changing a preset

Changes here apply to every repo on its next Renovate run. Validate before merging:

```
npx --yes --package renovate -- renovate-config-validator --strict --no-global *.json
```

`.githooks/pre-commit` runs the same check before each commit. Enable it once per clone with
`git config core.hooksPath .githooks`. It checks JSON syntax, then runs the validator only from npm's
cache: it skips the validator if Renovate isn't cached and never fetches a newer release. Running the
command above caches Renovate once. CI always validates against the latest release.

Commit messages follow [Conventional Commits](https://www.conventionalcommits.org/): start each with
a type such as `feat:`, `fix:`, `docs:` or `chore:`.
