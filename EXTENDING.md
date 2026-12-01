# Extending the org pipeline per repository

The org provides a small global baseline. Each repository adds what it needs on top, in its own
workflow files, without forking or editing this repo.

## Three layers

| Layer | What it is | Where it lives | Who changes it |
|---|---|---|---|
| 1. Baseline | Secret scan and PR title lint on every repo | `secret-scan.yml`, `pr-title.yml` (or the composite `secret-scan`) | org, via a new `vX.Y.Z` tag |
| 2. Blocks and profiles | Reusable pieces: `ci-universal.yml`, `cd-*.yml` (whole jobs) and the composite actions `secret-scan`, `ci-gate`, `docker-publish` (steps) | this repo | org |
| 3. Repo-local | Extra CI jobs, extra CD jobs, approvals, deploy targets | the repository's own `.github/workflows/` | the repo |

Rule of thumb: **the org owns how to do a thing; the repo owns whether, when and under what name.**

## Pick the right tool

| Need | Use | Why |
|---|---|---|
| A turnkey job, any name is fine | reusable workflow (`uses: .../ci-universal.yml@v1`) | one line, runner routing and kill switch included |
| The check name must stay exactly as it is (branch protection already requires it) | composite action as a step in a job you name | a reusable workflow always renders as `<your job> / <template job>`; a composite step keeps your job name |
| Deploy behind an approval (`environment:`), or with your own deploy steps | composite `docker-publish`, or `cd-backend-docker.yml` with `environment:` | the approval stays in your job |
| Several independent CI jobs, one required check | composite `ci-gate` in a final job | add or remove jobs without touching branch protection |

## Recipes

### Add your own CI job next to the baseline

```yaml
jobs:
  secrets:
    uses: maziazi-labs/ci-templates/.github/workflows/secret-scan.yml@v1

  lint:                                # your job, your tools
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v4
      - run: make lint
```

### One required check for many jobs

```yaml
  ci-gate:
    name: ci gate
    if: always()                       # run even when an upstream job failed
    needs: [secrets, lint, test]
    runs-on: ubuntu-24.04
    steps:
      - uses: maziazi-labs/ci-templates/.github/actions/ci-gate@v1
        with:
          needs-json: ${{ toJSON(needs) }}
```

Require only `ci gate` in branch protection. Skipped jobs count as passing by default
(`allow-skipped: "false"` to change that). `if: always()` is essential: without it a failed
upstream job makes the gate skip, and a skipped required check can let a merge through.

### Keep an existing check name (the case of `solv`)

Replace only the body of the job, not its `name:`:

```yaml
  secret-scan:
    name: secret scan                  # unchanged, so branch protection keeps matching
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - uses: maziazi-labs/ci-templates/.github/actions/secret-scan@v1
```

### Deploy behind a manual approval

```yaml
  image:
    runs-on: ubuntu-latest
    environment: production            # required reviewer is configured on this environment
    permissions:
      contents: read
      packages: write
    steps:
      - uses: actions/checkout@v4
      - id: publish
        uses: maziazi-labs/ci-templates/.github/actions/docker-publish@v1
        with:
          image-name: my-image         # empty = repository name
          version-tag: ${{ github.ref_name }}
      # your own deploy steps can use ${{ steps.publish.outputs.image-ref }}
```

## Release channels and pinning

| Ref | Moves? | Who should use it |
|---|---|---|
| `@v1-next` | on every release, first | canary consumers only (the test repos' `canary.yml`) |
| `@v1` | only after the canaries are green | low-risk repos |
| `@vX.Y.Z` or a full commit SHA | never | repos where a bad template release would hurt (for example `solv`) |

Release with `scripts/release-templates.sh vX.Y.Z` (in the `setup-runner` folder): it tags the version, moves `v1-next`, runs `canary.yml` in the test repos, and moves `v1` only if both are green. A failed canary leaves `v1` where it was.

For a critical repo, pin the full commit SHA and note the version in a comment, then bump it deliberately:

```yaml
      - uses: maziazi-labs/ci-templates/.github/actions/secret-scan@<40-char-sha> # v1.4.0
```

## Where repo code runs

A job that runs directly on the self-hosted runner runs as root and can read the runner's GitHub App key (verified: the key file is `root:root 600` and a host-level job reads it; a container job does not see it). Therefore `ci-universal` uses `mirror.gcr.io/library/node:22-bookworm-slim` when it routes to the self-hosted runner and no `container-image` is given. Pass your own Debian-based image for other toolchains. GitHub-hosted runners keep the old behavior (no container unless you ask).

Composite actions and inline jobs you write yourself run where you put them: keep repo code in container jobs on the self-hosted runner.

## Dos and don'ts

- Pin `@v1` (floating major) or an exact `@vX.Y.Z`. Never `@main`.
- Never fork a template to change one line. Open a PR here with a new optional input instead, and keep the default behavior unchanged.
- Never use `secrets: inherit`. List the secrets a module needs.
- Keep deploys out of `pull_request` runs and give every deploy job its own `concurrency` group with `cancel-in-progress: false`.
- Use Debian-based images in `container-image` (not Alpine; JavaScript actions fail on ARM64 runners).
- The composites call `curl`, `tar` and `sha256sum` (secret scan) or `python3` (gate). Plain `node:slim` images lack some of them, so run those steps on the runner, not in such a container.

## Limits to know

- A reusable workflow cannot add jobs dynamically. Extra jobs belong in the calling repo.
- Branch protection matches exact check names. Moving a job from inline to a reusable workflow renames its check; switch to the `ci-gate` pattern, or keep the name with a composite step.
- Org-level required workflows are not used: they need a GitHub plan this org does not have (unverified) and an org admin token.
