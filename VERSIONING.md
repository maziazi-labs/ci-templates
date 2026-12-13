# Versioning standard

Applies to humans and AI coding agents. Versions, changelogs and releases are produced
automatically by [release-please](https://github.com/googleapis/release-please-action)
(`cd-versioning.yml`) from Conventional Commits.

## Required format for PR titles and commits

```
<type>(<optional-scope>)<!-if-breaking>: <short lowercase description, no trailing period>
```

| Type | Use for | Version bump | In changelog |
|---|---|---|---|
| `feat` | New user-facing feature | MINOR (0.1.0 -> 0.2.0) | yes |
| `fix` | Bug fix in production code | PATCH (0.1.0 -> 0.1.1) | yes |
| `perf` | Performance work, same behavior | PATCH | yes |
| `feat!` / `fix!` | Breaking change | MAJOR (MINOR while on 0.x) | yes |
| `refactor`, `docs`, `test`, `ci`, `build`, `chore` | Internal tidying, tests, docs, pipeline | none | no |

`pr-title.yml` enforces this on every pull request. The description must start with a lowercase
letter and must not contain an issue/PR number such as `(#12)`.

## How a release happens

1. PRs are **squash-merged** into `main` (one PR = one clean commit; the PR title becomes the commit message).
2. release-please collects the new commits into a single Release PR (`chore(main): release 0.2.0`) with a drafted `CHANGELOG.md`.
3. Merging the Release PR bumps the version files, updates `CHANGELOG.md`, creates the tag (`v0.2.0`) and the GitHub Release, and exposes `release_created` / `tag_name` to downstream jobs (for example `cd-backend-docker.yml`).

Start at `0.1.0` while the project is an MVP. Move to `1.0.0` deliberately by adding a
`Release-As: 1.0.0` footer to a commit.

## Config file versus `release-type`

A repository that ships `release-please-config.json` is versioned in **manifest mode**: the
template detects the file and drops `release-type`, because `release-please-action` gives a
non-empty `release-type` precedence and would otherwise ignore the config file entirely
(including `extra-files`, `release-as` and `bump-minor-pre-major`). Repositories without a
config file keep the standalone strategy from `release-type`.

## Known traps

- **Do not put the issue number in the title.** GitHub appends `(#45)` on squash; a title that already contains `(#12)` becomes `... (#12) (#45)` and release-please silently skips it. Write `Closes #12` in the PR body.
- **Never edit version numbers or tags by hand** (`package.json`, `pyproject.toml`, `CHANGELOG.md`, `.release-please-manifest.json`, git tags). It desynchronizes release-please.
- **The Release PR does not trigger other workflows.** PRs and tags created with `GITHUB_TOKEN` do not start CI, so CI will not run on the Release PR itself. Chain release-dependent deploys inside one `pipeline.yml` using `needs.versioning.outputs.release_created == 'true'` rather than `on: release`.
- Compare against the string `'true'`, and use `release_created` (root package) unless the repo uses a manifest config, where the plural `releases_created` applies (the template already normalizes both).

## Rules block for `AGENTS.md` / `CLAUDE.md` in every project

```markdown
## Commits and releases
- Use Conventional Commits for every commit and every pull request title.
- Never write an issue number such as (#12) in a PR title; put `Closes #12` in the PR body.
- Never edit version numbers in package.json, pyproject.toml, CHANGELOG.md or
  .release-please-manifest.json, and never move git tags. release-please owns them.
- Keep feature (feat), bug-fix (fix) and refactor changes in separate PRs when possible.
```
