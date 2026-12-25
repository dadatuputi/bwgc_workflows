# bwgc_workflows

Shared GitHub Actions workflows for the image repositories of the [Bitwarden self-hosted on Google Cloud](https://github.com/dadatuputi/bitwarden_gcloud) project: [bwgc_backup](https://github.com/dadatuputi/bwgc_backup), [bwgc_caddy](https://github.com/dadatuputi/bwgc_caddy), [bwgc_countryblock](https://github.com/dadatuputi/bwgc_countryblock) and [bwgc_vaultwarden](https://github.com/dadatuputi/bwgc_vaultwarden).

Each image repository used to carry its own copy of these files, and the copies drifted. Now each repository keeps a short workflow with its own triggers and inputs, and calls the shared one here. A fix lands once, here, and reaches every image when its reference is bumped.

## Workflows

| Workflow | What it does | Caller must grant |
| --- | --- | --- |
| `build-image.yml` | Builds the image, runs the repository's `tests/run-tests.sh` against it, then (outside pull requests) pushes it to GHCR by digest, checks the pushed layers match the tested image, signs the digest with cosign, and only then moves the tags to it. Trivy scans the published digest and uploads the SARIF last, as a report, not a gate. | `contents: read`, `packages: write`, `id-token: write`, `security-events: write` |
| `check-for-updates.yml` | Reports `needs_build` when the base image's layers have moved or packages inside the published image are behind the index. Builds nothing itself. | `contents: read` |
| `keepalive.yml` | Pushes an empty commit once the repository has been quiet for 50 days, so GitHub does not disable its scheduled workflows. | `contents: write` |
| `tag-release.yml` | Tags the pushed commit as the next `vX.Y.Z` (from the merged pull request's `release:*` label, else patch) and outputs the tag for the caller to build. | `contents: write`, `pull-requests: read` |
| `merge-workflow-bumps.yml` | Merges a Dependabot pull request once its other checks pass, if all it changes is `bwgc_workflows` pins. | `contents: write`, `pull-requests: write`, `checks: read` |
| `check-alpine-support.yml` | Opens or updates an issue when the Alpine branch the Dockerfile pins is within 180 days of end of support, and fails once it has passed. | `contents: read`, `issues: write` |

### `build-image.yml` inputs

| Input | Default | Meaning |
| --- | --- | --- |
| `test-image` | required | Local tag for the image under test, e.g. `bwgc_backup:test` |
| `shellcheck` | `false` | Shellcheck `scripts/*.sh` at warning level first |
| `mailpit` | `false` | Start a mailpit SMTP server and pass `BWGC_SMTP_HOST`, `BWGC_SMTP_PORT` and `BWGC_MAILPIT_API` to the tests |
| `ref` | `''` | A release tag (`vX.Y.Z`) to build instead of the triggering commit. The scheduled rebuild passes the newest release here. |

### `check-for-updates.yml` inputs and outputs

| Name | Kind | Meaning |
| --- | --- | --- |
| `release` | input, default `false` | Check the newest `vX.Y.Z` release, as published under its version tag, instead of `master` |
| `needs_build` | output | `'true'` when a rebuild is due |
| `reason` | output | Why, in a few words |
| `ref` | output | In release mode, the release tag that was checked; empty when the repository has no release |

### Image tags

| Build | Tags published |
| --- | --- |
| Push to master | `master`, `master-YYYYMMDD-HHmmss` |
| Scheduled rebuild of master | `master`, `nightly`, `master-YYYYMMDD-HHmmss` |
| Pushed release tag `v1.4.2`, or a rebuild given `ref: v1.4.2` | `1`, `1.4`, `1.4.2`, `latest`, `1.4.2-YYYYMMDD-HHmmss` |
| Pull request | nothing is pushed |

Deployments follow the major tag (`:1`). It moves only to a compatible release or to a security rebuild of one; a breaking change ships as `v2.0.0` and a deployment moves to `:2` on purpose. The dated tags never move, so any build can be pinned or rolled back to. Only the newest release is rebuilt, so once `v2.0.0` exists the `1` tags stop receiving security rebuilds.

## The contract with an image repository

- A `Dockerfile` at the root, built with the root as context.
- `tests/run-tests.sh`, which tests the image named in `BWGC_IMAGE` and exits non-zero on failure. The tests themselves stay in the image repository, next to what they test.
- The image is published as `ghcr.io/<owner>/<repo>`, lowercased.

## Calling them

```yaml
jobs:
  build:
    uses: dadatuputi/bwgc_workflows/.github/workflows/build-image.yml@<sha> # v1.1.0
    with:
      test-image: bwgc_example:test
    permissions:
      contents: read
      packages: write
      id-token: write
      security-events: write
```

A scheduled rebuild checks master and the newest release separately, and builds each one that is due:

```yaml
jobs:
  check-release:
    uses: dadatuputi/bwgc_workflows/.github/workflows/check-for-updates.yml@<sha> # v1.1.0
    with:
      release: true
  build-release:
    needs: check-release
    if: needs.check-release.outputs.needs_build == 'true'
    uses: ./.github/workflows/build-docker-image.yml
    with:
      ref: ${{ needs.check-release.outputs.ref }}
```

The repository's own `build-docker-image.yml` declares a `ref` input under `workflow_call` and passes it through to `build-image.yml`.

Callers pin a full commit SHA with the release tag as a comment, the same way they pin third-party actions, and Dependabot's `github-actions` updates bump it on each new release. A change here therefore reaches an image only through a reviewed pull request in that image's repository.

## Releasing

Releases are automatic. `release.yml` tags every merged pull request `vMAJOR.MINOR.PATCH` and publishes a GitHub release with generated notes. The pull request's label picks the bump:

| Label | Bump | Use for |
| --- | --- | --- |
| `release:major` | major | A caller has to change: a new required input, a new permission, or a changed contract |
| `release:minor` | minor | A new optional input or capability |
| (none) | patch | Fixes and anything else that changes a workflow |
| `release:none` | no release | README or other changes that no caller runs |

Running the workflow by hand releases whatever is on master that has not been tagged yet.

## Signatures

cosign's keyless certificate names the workflow that signed, which is now `build-image.yml` in this repository rather than a workflow in the image repository. To verify an image:

```sh
cosign verify ghcr.io/dadatuputi/bwgc_backup:master \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --certificate-identity-regexp '^https://github.com/dadatuputi/bwgc_workflows/\.github/workflows/build-image\.yml@' \
  --certificate-github-workflow-repository dadatuputi/bwgc_backup
```

The last flag matters: without it, an image built by any repository that calls this public workflow would pass.
