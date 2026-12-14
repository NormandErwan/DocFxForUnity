# Releasing

Each release tags a tested combination of DocFX, Unity and .NET SDK: the README Compatibility table at that tag lists it. Releases are published by
[release-please](https://github.com/googleapis/release-please): it reads the commit messages merged on `main` and keeps
a release PR open with the next version and its changelog. Merge that PR to publish the release.

This page covers how the version number is chosen and what to check before merging a PR. It does not cover the
GitLab mirror, which publishes no release.

## Version number

The version follows [Semantic Versioning](https://semver.org/): `major.minor.patch`. It is computed from the
[Conventional Commits](https://www.conventionalcommits.org/) prefix of each merged PR title (PRs are squash-merged, so
the title becomes the commit message).

A change is breaking (major) only when a user who follows the README of the new release must change their environment
or the files they copied. A change inside this repository alone, such as a new xref map, is not.

| Change | PR title prefix | Release |
|--------|-----------------|---------|
| New DocFX version that runs on the documented .NET SDK | `fix(deps):` | Patch |
| New DocFX version that needs a newer .NET SDK | `fix(deps)!:` | Major |
| Unity fix in the same LTS line, such as 6000.3.26f1 to 6000.3.30f1 | `fix(deps):` | Patch |
| New Unity LTS line, such as 6000.3 to 6000.7: users keep the xref map of their own Unity version | `feat(deps):` | Minor |
| Compatible addition to the files users copy (`Documentation/`, the workflows) | `feat:` | Minor |
| Incompatible change to those files, such as a renamed file or a new required step | `feat!:` | Major |
| Fix in those files | `fix:` | Patch |
| README, CI only, example project (`Assets/`) | `docs:`, `ci:`, `chore:` | None |

A change with no release waits for the next `feat` or `fix` to be published.

## Dependency updates

[Renovate](https://docs.renovatebot.com/) opens a PR when a new DocFX or Unity LTS version is out. It merges the PR
itself once the CI passes, except for a new Unity LTS line:

| Renovate PR | What happens | What you do |
|-------------|--------------|-------------|
| DocFX or Unity fix, CI passes | Renovate squash-merges it as `fix(deps):` | Nothing |
| DocFX needs a newer .NET SDK | The `Install DocFX` step fails: it installs DocFX for `DOTNET_VERSION` only | Raise `DOTNET_VERSION` in the workflow, the .NET channel in `.gitlab-ci.yml` and the .NET SDK in the README, add `!` to the PR title, then merge |
| CI fails at another step | Renovate leaves the PR open | Fix the PR or close it |
| New Unity LTS line (`feat(deps):` PR) | Renovate leaves the PR open | Decide whether to move the example to this line. If so, merge it |

Automerge needs these repository settings: `main` requires the `build` check to pass, only squash-merge is allowed,
with the PR title as the default commit message, and auto-merge is allowed.

## Publish a release

1. Open the PR titled `chore(main): release <version>`, opened by release-please.
2. Check the version and the changelog it proposes.
3. Squash-merge it. release-please tags the commit `v<version>` and publishes the GitHub release.

The release PR is opened with the `GITHUB_TOKEN`, so GitHub runs no workflow on it and the required `build` check never
reports. Merge it as an administrator, bypassing the branch protection: it only changes `CHANGELOG.md` and
`version.txt`.
