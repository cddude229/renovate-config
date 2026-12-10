# renovate-config

Shared Renovate config presets for my repos. Each preset's `description` says what it does in full;
this page only says which to pick.

Extend `github>cddude229/renovate-config` (`default.json`) in every repo, then add whichever of these
fit, as `github>cddude229/renovate-config:<name>`:

- **Schedule:** `weekly` limits dependency updates to Saturday instead of Wednesday and Saturday. List
  it after the default preset, since the later preset's `schedule` wins.
- **JavaScript/TypeScript:** `npm` or `pnpm`. Both extend `js`, which groups Node.js and ESLint updates,
  holds TypeScript on 6 and runs lock file maintenance on Sunday.
- **Go:** `go`.
- **Scala (Maven or sbt):** `scala`.

## How settings combine

Settings a repo sets itself replace the preset's value, except for `packageRules`, `postUpdateOptions`,
`customManagers`, `ignoreDeps`, `vulnerabilityAlerts` and `lockFileMaintenance`, which merge with it.
Rules a repo adds therefore run after the preset's rules and win any conflict.

The default preset automerges an update or opens it as a draft, with one gap: a group PR automerges
only if every update in it does, but takes `draftPR` from whichever update sorts first. A non-major
group that mixes an automerged update with a manual one, such as a `0.x` minor bump among patches in
the `ESLint` group, can therefore open as neither, and CI that skips drafts runs on every rebase. Mark
such a PR as a draft by hand if it matters.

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
