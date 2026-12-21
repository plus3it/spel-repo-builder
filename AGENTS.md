# Agent Instructions

Before starting any task in this repository:

1. Run `make agents/sync`. It writes the shared Plus3 IT instructions for this repository's tardigrade-ci version to `.agents/plus3it/AGENTS.md`.
2. Read `.agents/plus3it/AGENTS.md` and follow it together with this file. If the sync fails, tell the user, and don't guess the conventions.

These rules always apply, even without the shared instructions:

- Don't push, open pull requests, publish releases, or apply infrastructure changes unless the user asks. List those steps for a person in your final report.
- Don't edit files under `.agents/plus3it/`; they are generated and overwritten by the sync.

@.agents/plus3it/AGENTS.md


## Repository-specific

### Purpose

This repository builds the SPEL package repository: yum repositories for EL8 and EL9. It rebuilds Amazon Linux 2023 source RPMs (`amazon*`, `aws*`, `ec2*`) for EL, adds the `spel-release`, `spel-dod-certs`, and `spel-wcf-certs` packages from templates in `package-templates/`, signs the packages, and syncs the result to an S3 bucket. `.github/workflows/build.yml` does the build and publish.

It is a container build, not a library. There is no application code and no test suite.

### What not to run

The `build` workflow publishes. Outside pull requests it signs the packages with the GPG secrets, runs `aws s3 sync --delete` into the `spel-packages` bucket, and edits release notes. `release.yml` creates GitHub releases. Don't run these steps or `docker build` of `Dockerfile.el8` or `Dockerfile.el9`; the builds are large and need `.repo/el8` or `.repo/el9`, a copy of the published repository. A person starts the workflows, with `workflow_dispatch` or by merging to `main`. List these as steps for a person in your final report.

### Checks you can run

- `make lint`, the tardigrade-ci lint targets. `.github/workflows/lint.yml` runs the same checks, plus `actionlint`, on pull requests.
- `make amazonlinux/version`, `make el8/version`, `make el9/version`, `make golang/version`, `make gomplate/version`, `make release/version`: print the pinned versions read from the Dockerfiles. `build.yml` uses them as build arguments.
- `make release/test`: succeeds when the latest tag differs from the Amazon Linux version in `Dockerfile.amzn2023`. The reusable release workflow makes the same comparison.

### Files

- `Makefile` — adds the version targets above and the `release/*` targets. It sets `TARDIGRADE_CI_DOCKERFILE` to `Dockerfile.tools`.
- `Dockerfile.tools` — has no build steps. Its `FROM` lines hold the pinned versions of AlmaLinux 8 and 9, gomplate, Go, and tardigrade-ci, so Dependabot can update them and the `Makefile` can read them.
- `Dockerfile.amzn2023` — one `FROM amazonlinux:<version>` line. The version is the release version, and a change to this file triggers `release.yml`.
- `Dockerfile.el8`, `Dockerfile.el9` — multi-stage builds. They download the Amazon Linux source RPMs, delete the ones that can't build on EL, patch some spec files, build all of them with `rpmbuild`, and build the `package-templates/` packages. The last stage adds `createrepo` for the workflow.
- `package-templates/` — gomplate templates for the `spel-release`, `spel-dod-certs`, and `spel-wcf-certs` RPMs.
- `.actrc` — settings for running the workflows locally with `act`.

### Testing

There are no tests. The `build` workflow is the test: it builds the repository, then runs `yum install` of every built package inside the container (signed on non-pull-request runs, with `--nogpgcheck` on pull requests). A person runs it. Run `make lint`.

### CI/CD

- `build.yml` (`spel repo builder`): runs for EL 8 and 9 in parallel. It runs on `workflow_dispatch`, on a release of type `released`, and on pull requests to `main` that change `Dockerfile.*`, `package-templates/**`, or `build.yml`. It syncs the existing repository from `https://spel-packages.cloudarmor.io`, builds the new packages in Docker, writes a list of added packages, creates the repodata, and installs every package to test. On pull requests it stops there and uploads the repository as an artifact. Otherwise it also signs the packages and repodata and pushes the repository to S3. The `release-notes` job, which runs only for releases, appends the package changes to the release notes.
- `release.yml` (`Create GitHub Release`): runs on `workflow_dispatch` and on pushes to `main` that change `Dockerfile.amzn2023`. Its `version` job runs `make release/version`, and its `release` job passes that to the reusable `release.yml` from `plus3it/actions-workflows` as `release-version`, with `mockstacktest-enable: false`. The reusable workflow runs the lint checks, then creates a GitHub release and tag with that version when it differs from the latest tag.
- `lint.yml` (`Run lint and static analysis checks`): on pull requests, calls the reusable `lint.yml` from `plus3it/actions-workflows`, which runs `make docker/run target=lint` and `actionlint`. `make docker/run` builds its image from `Dockerfile.tools`, whose last stage is the pinned tardigrade-ci image.
- `.mergify.yml`: approves Dependabot pull requests, waiting for the `build-repo-el8` and `build-repo-el9` checks when the pull request changes `Dockerfile.*`, `build.yml`, or `package-templates/`. It merges them once approved.

### Releases

The repository has no `.bumpversion.cfg` or `CHANGELOG.md`. Skip the version-bump and changelog steps in "Before you finish".

The release version is the Amazon Linux 2023 version in `Dockerfile.amzn2023` (for example `2023.12.20261204.0`), which is also the tag name. Merging a change to that file to `main` runs `release.yml`, which creates the release and tag through the reusable release workflow when the version differs from the latest tag. GitHub generates the release notes, and `build.yml` appends the package changes when the release is published. Dependabot updates the file. Older tags use the scheme `2.0.<date>.<n>`.

### tardigrade-ci version

The repository has no root `Dockerfile`, so the shared text about it doesn't apply. The `Makefile` sets `TARDIGRADE_CI_DOCKERFILE` to `Dockerfile.tools`, and `.tardigrade-ci` reads the `FROM plus3it/tardigrade-ci:<version>` line from that file (currently 0.34.0). `make init` and the auto-init use that version. If the line has no version, `.tardigrade-ci` falls back to the `master` branch. The `Makefile` downloads `.tardigrade-ci` from the tardigrade-ci `master` branch when it is missing.
