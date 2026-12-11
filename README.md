# docker-multiarch-template

Reusable GitHub Actions workflow that builds a Dockerfile **once per target
platform on native runners**, then assembles a single multi-arch manifest list
and publishes it to a container registry (GitHub Packages / GHCR by default).

Single source of truth for "build a multi-arch image and publish it" across
projects: every repository calls the same workflow, so caching, tagging, SBOM,
provenance and verification behave identically everywhere.

- Reusable workflow: [`.github/workflows/docker-publish.yml`](.github/workflows/docker-publish.yml)
- Live example: [`.github/workflows/ci.yml`](.github/workflows/ci.yml) (this repo publishes its own example image)

## Quick start

Add one file, `.github/workflows/docker-publish.yml` in **your** repository:

```yaml
name: docker-publish

on:
  workflow_dispatch:
  pull_request:
  push:
    branches: [main]
    tags: ['v*']

concurrency:
  group: docker-publish-${{ github.ref }}
  cancel-in-progress: true

jobs:
  publish:
    uses: NextGenContributions/docker-multiarch-template/.github/workflows/docker-publish.yml@v1
    permissions:
      contents: read
      packages: write
    with:
      push: ${{ github.event_name != 'pull_request' }}
```

That publishes `ghcr.io/<your-owner>/<your-repo>` for `linux/amd64` and
`linux/arm64`. Everything else has a sane default; override only what you need.

> The `permissions:` block at the caller is mandatory. A reusable workflow can
> only ever *narrow* the token it receives, never widen it, so `packages: write`
> must be granted by the caller or the push step fails with `denied`.

## How it works

```
prepare (ubuntu-latest)
  ├─ lowercase image name
  ├─ docker/metadata-action  → tags, labels, version
  └─ platforms "linux/amd64,linux/arm64" → build matrix
        │
        ├──────────────┬───────────────────────────┐
        ▼              ▼                           ▼
   build linux/amd64   build linux/arm64        (build linux/arm/v7 …)
   ubuntu-24.04        ubuntu-24.04-arm
   push-by-digest      push-by-digest
        │              │
        └──────┬───────┘
               ▼
   merge (ubuntu-latest)
     ├─ download digests (artifacts)
     ├─ buildx imagetools create -t <tags> img@sha256:… img@sha256:…
     ├─ assert every requested platform is present
     └─ job summary: digest + tags
```

Each platform is built on a runner of its own CPU architecture, pushed as an
untagged digest, and the manifest list is assembled from those digests. Nothing
is rebuilt at merge time.

### Why not one job with `platforms: linux/amd64,linux/arm64`?

That is the two-line version from the
[Docker docs](https://docs.docker.com/build/ci/github-actions/multi-platform/#with-qemu),
and it is fine for a toy image. For real images it means:

| | single job + QEMU | this workflow (native runners) |
| --- | --- | --- |
| arm64 execution | emulated on x86, 2-20x slower | native |
| parallelism | platforms built sequentially in one job | one job per platform, in parallel |
| failure blast radius | one flaky platform kills the whole build | `fail-fast: false`, only that platform |
| build cache | shared but contended | `type=gha` cache scoped per platform |
| wall clock | sum of all platforms | max of all platforms |

GitHub-hosted arm64 runners are free for public repositories
([changelog](https://github.blog/changelog/2025-08-07-arm64-hosted-runners-for-public-repositories-are-now-generally-available/)).
For **private** repos, `ubuntu-24.04-arm` needs a paid arm64 larger runner -
override `runner-arm64` in that case (or set it to `ubuntu-24.04` to fall back
to QEMU, which the workflow handles automatically via `setup-qemu-action`).

## Inputs

| Input | Default | Notes |
| --- | --- | --- |
| `image` | `ghcr.io/<calling repo>` | Lowercase-normalised for you. Do not include a tag. |
| `dockerfile` | `Dockerfile` | Path relative to the repo root. |
| `context` | `.` | Build context. |
| `ref` | triggering commit | Git ref or SHA to build from the calling repository. |
| `platforms` | `linux/amd64,linux/arm64` | `arm64` → arm runner, everything else → amd64 runner. Non-native platforms get QEMU automatically. |
| `registry` | `ghcr.io` | Registry for `docker/login-action`. Empty string skips login. |
| `push` | `true` | `false` builds and loads locally only (use on PRs). |
| `tags` | branch / PR / semver / `sha-` / `latest` on default branch | Any [metadata-action tag rule](https://github.com/docker/metadata-action#tags-input). |
| `labels` | `''` | Extra OCI labels, merged with the metadata defaults. |
| `build-args` | `''` | **Never put secrets here** - build args are recorded in provenance. |
| `target` | `''` | Dockerfile stage. |
| `test-command` | `''` | Shell run once per platform against the freshly built image. `$IMAGE`, `$PLATFORM`, `$EXPECTED_ARCH` (`amd64`, `arm64`, …) and `$EXPECTED_MACHINE` (`uname -m`) are exported. |
| `runner-amd64` | `ubuntu-24.04` | |
| `runner-arm64` | `ubuntu-24.04-arm` | |
| `cache-scope` | calling repository | Bump to force a cold build. |
| `provenance` | `mode=max` | Pushed to the registry as an attestation. |
| `sbom` | `true` | BuildKit SBOM attestation. |

Outputs: `image`, `tags`, `version` (metadata JSON), `digest` (merged manifest
list digest).

## Reusable image security scan

Call the scan after publishing, using the immutable manifest digest:

```yaml
  security:
    needs: publish
    if: ${{ github.event_name != 'pull_request' && github.event_name != 'merge_group' }}
    uses: NextGenContributions/docker-multiarch-template/.github/workflows/security-scan.yml@v1
    permissions:
      contents: read
      packages: read
      security-events: write
    with:
      image-ref: ${{ format('{0}@{1}', needs.publish.outputs.image, needs.publish.outputs.digest) }}
      exit-code: '0' # report only; omit to enforce the default policy
    secrets:
      slack_webhook_url: ${{ secrets.SLACK_WEBHOOK_URL }}
```

| Input | Default | Description |
| --- | --- | --- |
| `image-ref` | required | Image tag or digest, including registry. |
| `severity` | `CRITICAL,HIGH` | Trivy severity filter. |
| `exit-code` | `1` | Fail on any selected finding, **including unfixed**; `0` reports without failing. |
| `slack-enabled` | `true` | Set `false` to disable alerts. |
| `sbom-name` | `sbom` | Prefix for the BOM artifact names. |

SARIF goes to GitHub code scanning; the JSON report and the CycloneDX 1.6,
SPDX JSON and CBOM artifacts are retained for 90 days. The job summary lists
severity counts and up to ten findings. Slack alerts contain only CRITICAL and
HIGH findings, even when the policy fails the scan job. Webhook delivery
failures are warnings. The mapped `slack_webhook_url` secret takes precedence
over the caller repository's `SLACK_WEBHOOK_URL` Actions variable; if neither
is set, delivery is skipped and a payload preview is logged. Set
`slack-enabled: false` to disable delivery even when a webhook is configured.
The notification job summary records the step conclusion and delivery result.
Actions variables are not encrypted secrets; use a secret if webhook
confidentiality is required. No webhook is configured by this template.

The CBOM uses Trivy's crypto scanner for detected certificates and keys, and
adds recognized crypto library packages and versions from the software BOM.
Those library entries remain software components: package names alone do not
prove which algorithms are present or in use. Trivy does not exhaustively
detect cryptography, and an image without detected crypto assets may have no
`cryptoProperties` entries. Trivy's CycloneDX 1.7 output is converted to 1.6;
fields without a 1.6 representation are lost. BOMs are validated before upload. The scanner
examines the runner's default architecture of a multi-platform manifest, not
every architecture. Pull request and merge-group events fail closed; do not
grant secrets or write permissions to untrusted pull request code.

## Reusable SemVer release

```yaml
name: release
on:
  workflow_dispatch:
    inputs:
      bump:
        type: choice
        options: [patch, minor, major]
        default: patch
      prerelease:
        type: boolean
        default: false
jobs:
  release:
    uses: NextGenContributions/docker-multiarch-template/.github/workflows/release.yml@v1
    permissions:
      contents: write
      packages: write
      security-events: write
    with:
      bump: ${{ inputs.bump }}
      prerelease: ${{ inputs.prerelease }}
    secrets:
      slack_webhook_url: ${{ secrets.SLACK_WEBHOOK_URL }}
```

| Input | Default | Description |
| --- | --- | --- |
| `bump` | `patch` | `patch`, `minor`, or `major`. |
| `prerelease` | `false` | Create the next `-rc.N` for the bumped version. |
| `commit-message` | `chore(release): v{version}` | Single-line message; `{version}` is replaced. |
| `scan-exit-code` | `1` | Use `0` for report-only vulnerability scanning after publish. |

The workflow also supports direct `workflow_dispatch` in this template. It
selects the highest existing stable `vMAJOR.MINOR.PATCH` tag numerically,
starting at `0.0.0` if none exists. It commits `VERSION` and a Keep-a-Changelog
entry listing commit subjects since that tag, creates an annotated tag, and
atomically pushes both branch and tag. Outputs are `version` (without `v`),
`tag`, and release commit `sha`. A prerelease advances `rc.N` against the same
stable base; the eventual stable release uses that base and bump. The branch
must still be at the triggering SHA. A pre-existing `CHANGELOG.md` must begin
with `# Changelog`.

Policy: `patch` is a routine security update, `minor` a component upgrade, and
`major` a rare breaking change. The release commit is built by SHA, published
under its version, and scanned in the **same run**. GitHub does not start
tag-triggered workflows for tags pushed with `GITHUB_TOKEN`, so no second run
is needed. Optionally map both `release_app_id` and `release_app_private_key`
to an installed GitHub App with contents write permission; its token is used
for the push and can trigger tag workflows too. Such tag workflows may publish
again, so configure them to avoid duplicate work. The workflow requires a
trusted branch event, not a pull request or merge group. The caller must grant
the permissions shown above, and can pass `slack_webhook_url` as for scanning.

### Testing before publishing

`test-command` runs against a locally loaded copy of the image, on that
platform's native runner, before anything is merged. It is a separate
cache-warm build (same `type=gha` scope), so it costs a manifest write, not a
rebuild:

```yaml
    with:
      test-command: |
        set -euo pipefail
        # Fail if the image does not run natively on this runner.
        docker run --rm "$IMAGE" /usr/local/bin/my-healthcheck
```

For heavyweight integration tests, prefer a separate job that pulls the merged
manifest after `publish` finishes, and keep `test-command` as a smoke test.

## Tags

Defaults follow the
[metadata-action conventions](https://github.com/docker/metadata-action#tags-input):
`main` → `main`, `v1.2.3` → `1.2.3`, `1.2`, `latest`, PRs → `pr-42`, plus
`sha-<short>` on every build. `flavor: latest=false` is set so that `latest` is
only applied by the explicit `type=raw,value=latest,enable={{is_default_branch}}`
rule rather than automatically on every semver build.

Pinning consumers to a digest is still the only safe way to consume images:

```bash
docker buildx imagetools inspect ghcr.io/org/repo:latest
docker pull ghcr.io/org/repo@sha256:<manifest-list-digest>
```

## Reading and verifying what was published

```bash
# Platforms present in the manifest list
docker buildx imagetools inspect ghcr.io/org/repo:latest

# SBOM + provenance attestations attached to the image
docker buildx imagetools inspect ghcr.io/org/repo:latest --format '{{json .Manifest}}' | jq

# BuildKit attestation details
docker buildx imagetools inspect ghcr.io/org/repo:latest \
  --format '{{ range .Manifest.Manifests }}{{ .Platform.Architecture }} {{ end }}'
```

The `merge` job hard-fails if any requested platform is missing from the merged
manifest, so a "successful" run always means a genuinely multi-arch image.

## Pitfalls this template already handles

- **Registry paths must be lowercase.** Organisations like
  `NextGenContributions` produce `invalid reference format` otherwise; the
  `prepare` job lowercases the name once and every later stage uses it.
- **`push-by-digest` needs a non-default Buildx driver.** `setup-buildx-action`
  is required in both the build and merge jobs.
- **Artifact names must be unique per matrix leg.** Each platform uploads
  `digest-<os>-<arch>`, and the merge job downloads them with
  `pattern: digest-*` + `merge-multiple: true`.
- **`--provenance=mode=max` on a public repo records build args.** Use
  `RUN --mount=type=secret` for credentials, never `build-args`.
- **`load: true` cannot be combined with multi-platform or attestations.** That
  is why PR builds (single platform, `push: false`) load locally and published
  builds push by digest.
- **`fail-fast: false`** so one broken architecture does not cancel the other.
- **A tag rule set can match nothing.** A non-semver tag (`v1`) matches no
  `type=semver` rule, and `imagetools create` refuses to push untagged. The
  `prepare` job falls back to `sha-<short>` and warns instead of failing in
  `merge`.
- **Provenance and SBOM survive the digest merge.** Verified on this repo:
  `imagetools create` keeps one `attestation-manifest` per platform in the final
  index, so pull-time attestation inspection works for both architectures.

## Alternatives worth knowing

- [`docker/github-builder`](https://github.com/docker/github-builder) - official
  Docker-maintained reusable workflow that does the same distribute-then-merge
  dance, plus signed SLSA provenance and signed GHA cache. If you are happy
  delegating build logic to the `docker` org, it is the lowest-maintenance
  option and a drop-in replacement for the job in this template. This template
  exists because we want to own the workflow, keep it dependency-free, and pin
  every action ourselves.
- [Bake](https://docs.docker.com/build/building/multi-platform/#bake) - worth
  adopting when you have several images, matrix builds, or want the build
  definition in version-controlled HCL/JSON instead of workflow YAML.
- [Multi-platform build docs](https://docs.docker.com/build/ci/github-actions/multi-platform/)
  and [attestations docs](https://docs.docker.com/build/ci/github-actions/attestations/).

## Repository as a template

This repository is marked as a GitHub template repository:

```bash
gh repo create <owner>/<new-repo> \
  --template NextGenContributions/docker-multiarch-template \
  --public --clone
```

Delete `Dockerfile`, `hello.sh` and `.github/workflows/ci.yml` from the copy,
then wire up your own caller workflow.

## Versioning

Every third-party action is pinned to a commit SHA with the release tag in a
trailing comment, matching the convention in
[`python-dev-image`](https://github.com/NextGenContributions/python-dev-image/blob/latest/.github/workflows/publish.yaml).
Bump them with Renovate or `pinact`; do not hand-edit to floating major tags.

Reference the workflow by a moving major tag (`@v1`) for convenience, or by a
full commit SHA when you need an immutable pin:

```yaml
uses: NextGenContributions/docker-multiarch-template/.github/workflows/docker-publish.yml@<sha>
```

## License

[MIT](LICENSE)
