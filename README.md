# renovate-config

Shared Renovate config presets for my repos.

| Preset                               | Extend with                                             | What it does                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| ------------------------------------ | ------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `default.json`                       | `github>cddude229/renovate-config`                      | `base` plus `automerge-non-major`. Most repos start here.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| `base.json`                          | `github>cddude229/renovate-config:base`                 | `config:recommended` plus config migration PRs, abandoned-package reporting and GitHub Action digest pinning with full-version comments, action and reusable workflow updates grouped into one `GitHub Actions` PR (majors in their own PR), OpenSSF Scorecard badges in PRs, conventional commit messages, assignee/reviewer, Pacific time, dependency updates between 5am and 7am on Wednesday and Saturday, 7-day minimum release age, 5 PRs/hour, OSV vulnerability checks with unresolved ones listed on the dashboard, security PRs at any time with a `security` label. |
| `automerge-non-major.json`           | `github>cddude229/renovate-config:automerge-non-major`  | Automerge minor, patch and digest updates, except minor bumps of `0.x` versions (breaking under semver). Opens every update it doesn't automerge (majors, `0.x` minor bumps, pins, replacements, rollbacks) as a draft PR, so CI that skips drafts runs once, when the PR is marked ready, rather than on every rebase. Renovate sets draft only when it creates a PR, so PRs already open stay as they are.                                                                                                                                                                   |
| `lockfile-maintenance.json`          | `github>cddude229/renovate-config:lockfile-maintenance` | Lock file maintenance between 5am and 7am Pacific on Sunday, never automerged and opened as a draft PR. Only npm/pnpm/Yarn lockfiles; Renovate has no lock file maintenance for `go.sum`.                                                                                                                                                                                                                                                                                                                                                                                      |
| `js.json`                            | `github>cddude229/renovate-config:js`                   | Extended by `npm` and `pnpm`, so JS/TS repos don't add it themselves. Groups the Node.js runtime (Docker image, `.nvmrc`, `engines.node`) with `@types/node` into one `Node.js` PR, groups ESLint, its plugins and configs, typescript-eslint and `globals` into one `ESLint` PR, and holds TypeScript below 7 until typescript-eslint supports it ([typescript-eslint#10940](https://github.com/typescript-eslint/typescript-eslint/issues/10940)).                                                                                                                           |
| `npm.json` / `pnpm.json` / `go.json` | `github>cddude229/renovate-config:<name>`               | `npmDedupe` / `pnpmDedupe` / `gomodTidy` after updates. `npm` and `pnpm` also extend `js`, and `pnpm` groups pnpm and turbo into one `pnpm and turbo` PR. `go` also rewrites import paths on major updates, updates indirect dependencies only for security fixes, groups the `golang` Docker image with go.mod's `go`/`toolchain` directives into one `Go toolchain` PR, and groups the golangci-lint version with `golangci-lint-action` into one `golangci-lint` PR.                                                                                                        |
| `scala.json`                         | `github>cddude229/renovate-config:scala`                | Groups Scala, the `org.scala-lang` modules, Maven or sbt, and the Scala Maven plugin into one `Scala build` PR, and looks up the Play sbt plugin through its Maven-style `_2.12_1.0` artifact, since Maven Central rate-limits the `sbt-plugin` datasource's directory listings.                                                                                                                                                                                                                                                                                               |

Presets reference each other with absolute `github>cddude229/renovate-config:<name>` names rather than
relative `./<name>` paths, which only recent Renovate releases understand.

Settings a repo sets itself replace the preset's value, except for `packageRules`, `postUpdateOptions`,
`customManagers`, `ignoreDeps`, `vulnerabilityAlerts` and `lockFileMaintenance`, which merge with it.
Rules a repo adds therefore run after the preset's rules and win any conflict.

`automerge-non-major` makes each update either automerge or open as a draft, with one gap: a group PR
automerges only if every update in it does, but takes `draftPR` from whichever update sorts first. A
non-major group that mixes an automerged update with a manual one, such as a `0.x` minor bump among
patches in the `ESLint` group, can therefore open as neither, and CI that skips drafts runs on every
rebase. Majors are unaffected, since Renovate gives them their own group PR. Mark such a PR as a draft
by hand if it matters.

Changes here apply to every repo on its next Renovate run. Validate before merging:

```
npx --yes --package renovate -- renovate-config-validator --strict --no-global *.json
```

## Commit messages

This repo uses [Conventional Commits](https://www.conventionalcommits.org/) from now on: start each
commit message with a type such as `feat:`, `fix:`, `docs:` or `chore:`. Renovate's own commits
already follow this via `semanticCommits` in `base.json`.
