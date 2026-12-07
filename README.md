# github-workflows

[![CI](https://github.com/psychodracon/github-workflows/actions/workflows/ci.yaml/badge.svg)](https://github.com/psychodracon/github-workflows/actions/workflows/ci.yaml)

Reusable [GitHub Actions](https://docs.github.com/actions) workflows and composite actions that build,
test, version and release every psychodracon repository. A repository calls one workflow from a small
`ci.yaml`; everything else (version bump, release commit and tag, Docker image or npm package) happens
here.

Use them through a moving major tag (`v1` today), which CI moves on every release of that major. A
new major gets its own tag (`v2`), and repositories on the older one keep working until they move.

## Requirements

What the calling repository needs depends on the workflow (see [Workflows](#workflows)):

- **Node.js workflows:** `package.json` with a `version`, a committed `package-lock.json`, and `.nvmrc`.
  The `lint`, `build` and `test` scripts run when they exist.
- **.NET:** a version in an MSBuild file, `Directory.Build.props` by default.
- **Images:** a `Dockerfile`. A build that installs `@psychodracon` packages reads the token from the
  BuildKit secret `npmrc` (`RUN --mount=type=secret,id=npmrc,target=/root/.npmrc npm ci`).

## Installation

Add `.github/workflows/ci.yaml`:

```yaml
name: CI

on:
  pull_request:
    paths-ignore: ["**.md", renovate.json, LICENSE]
  push:
    branches: [main]
    paths-ignore: [.github/**, "**.md", renovate.json, LICENSE, .nvmrc]
  workflow_dispatch:
    inputs:
      version_bump:
        description: Version part to bump
        type: choice
        options: [patch, minor, major]
        default: patch

jobs:
  ci:
    name: CI
    permissions:
      contents: write
      packages: write
    uses: psychodracon/github-workflows/.github/workflows/node-service.yaml@v1
    with:
      version_bump: ${{ inputs.version_bump || 'patch' }}
```

The calling job must grant `contents: write` and `packages: write`: new repositories get a read-only
token by default, and a called workflow cannot raise it. Only the workflow's release job uses them (see
[Release flow](#release-flow)).

Pull requests only build and test. A push or manual run on the default branch also releases: a push
bumps the patch version, a manual run picks the bump from the `version_bump` choice. The caller has to
declare that choice and pass it on as above, otherwise every run bumps the patch. The `|| 'patch'`
covers pushes, where `inputs` is empty.

The `pull_request` filter leaves out `.github/**` so a PR that changes the workflow runs it, and the
`push` filter leaves out `.nvmrc`, which only sets CI's Node.js version. A new
commit on a pull request cancels that PR's running build. A run on the default branch is never
cancelled, so a release is never stopped halfway, and runs of one branch never overlap; a newer run
replaces one still waiting.

Release a minor or major version by hand with **Actions → CI → Run workflow**, or:

```sh
gh workflow run ci.yaml -f version_bump=minor
```

## Usage

### Workflows

| Workflow | For | Version comes from | Publishes |
| --- | --- | --- | --- |
| `node-service.yaml` | Node.js services | `package.json` | image `ghcr.io/<owner>/<repo>` |
| `node-library.yaml` | npm packages | `package.json` | package on GitHub Packages |
| `node-action.yaml` | JavaScript actions | `package.json` | git tags, including the moving `v<major>` |
| `dotnet-service.yaml` | .NET services | an MSBuild file (`version_file`) | image |
| `docker-image.yaml` | anything with a Dockerfile | git tags only | image |

Common inputs: `version_bump` and `disable_publish` (build only).
`dotnet-service.yaml` also takes `version_file` (default `Directory.Build.props`).

Images are tagged `X.Y.Z` and `latest`.

### Release flow

Every workflow has two jobs. `build` runs on every event with a read-only token; it is the only job
that installs dependencies or runs the repository's scripts. `release` runs after it, only for a push
or manual run on the default branch, and holds the write token. A malicious dependency therefore
cannot push commits or tags with the token, but it can still change the image or package that
`build` produces and `release` publishes.

1. Build and test.
2. Work out the version: a version in a file that has no tag yet is released as it is, otherwise it is
   bumped.
3. Build the image (or pack the npm package) and, when publishing, stash it as a one-day artifact.
4. In the release job, check out the built commit (it has to be on the branch), work out the version
   again, commit the bumped files, tag `vX.Y.Z` and push both.
5. Only then push the stashed image as `X.Y.Z` and `latest`, or publish the stashed package if its name
   and version match `package.json`, so nothing is released that has no tag. `node-action` stops at
   step 4.

If the branch moved during the run, step 4 rebases onto commits that only touch the caller's
`on.push` `paths-ignore`. Otherwise the newer run releases everything and this one pushes nothing
(`released` is false), unless the new commits skip CI, which fails the run.

### Actions

Workflows are built from the actions in `.github/actions`, which repositories with their own release
process also use directly:

| Action | Purpose |
| --- | --- |
| `publish-check` | Decides whether this run publishes and which ref to check out |
| `version` | Computes the next version (`npm`, `msbuild` with three or four parts, or `tags`) and bumps the files. `bump: auto` releases a major after a breaking commit (`type!:` or `BREAKING CHANGE:`) since the last release, otherwise a patch |
| `git-release` | Commits the bumped files, tags the release and pushes atomically; `released` is false when a newer run releases instead |
| `setup-node` | Installs Node.js from `.nvmrc`, caches npm downloads keyed on `package-lock.json` (which must exist) and points the `@psychodracon` scope at GitHub Packages |
| `node-ci`, `dotnet-ci` | Restore, build, lint and test |
| `docker-build`, `docker-push` | Build the image, then push it after the release is tagged |
| `release-stash`, `release-checkout`, `release-unstash` | Hand files and the image from the build job to a release job, which checks out the built commit and takes only the named files and the image tagged with its own version |
| `notify` | Sends a Pushover message with the run's result; does nothing without a Pushover token |

## Development

Workflows are checked with `actionlint`, and the `version` action (a Node.js action without
dependencies) has tests. Both tools are pinned in `mise.toml` (install with `mise install`):

```sh
actionlint
node --test "test/actions/*.test.mjs"
```

CI also runs the local actions end to end, the way `node-service`, `dotnet-service` and
`docker-image` use them, against the small projects in `test/e2e/fixtures` (`node`, `dotnet`,
`docker`): version, build, test and a Docker image that `test/e2e/check.sh` runs. The .NET job also
runs on Windows, without the image. `e2e-release` then takes the stashed node package and images
back the way a release job does. Nothing is tagged or pushed.

Changes reach the other repositories only when this repository's CI has released them and moved the
major tag those repositories use.

## Releases

Every merge to `main` is released once the build and every e2e job pass, using the `version` action's
`bump: auto`:

- Usually a patch that moves the current major tag (`v1.0.6` moves `v1`).
- After a breaking commit (a `type!:` subject or a `BREAKING CHANGE:` footer), the next major. Its
  release commit points every internal `psychodracon/github-workflows/...@v1` reference, and the
  example above, at `@v2` and is tagged `v2.0.0` and `v2`; `v1` stays on its last commit.

A manual run picks `patch`, `minor` or `major` instead.

## License

Copyright (C) Kamil Ganczarek. Licensed under the GNU General Public License, version 3 or (at your option) any later version. See [LICENSE](LICENSE).
