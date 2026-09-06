# Release and Branching

## Branch model

The project uses GitHub Flow:

- `main` is the default branch and should remain releasable.
- Work uses short-lived `feature/`, `fix/`, `docs/`, `chore/`, `refactor/`,
  `test/`, `build/`, or `ci/` branches.
- Pull requests target `main`.
- Long-lived `develop`, release, and hotfix branches are not used.
- Release Please and Dependabot branches are managed exceptions.

Example branch names:

```text
feature/inpainting-controls
fix/websocket-timeout
docs/release-process
```

## Protected main

For non-admin contributors, `main` requires a pull request and these checks:

- `test-and-build (3.10)`
- `test-and-build (3.12)`
- `commitlint`
- `branch-name`

Checks must be current, conversations must be resolved, force pushes are
disabled, and merges use squash commits. Approvals are optional because the
repository has a solo maintainer. Repository administrators may bypass branch
protection when necessary; the repository currently has one administrator.

## Versioning

Releases use [Release Please](https://github.com/googleapis/release-please):

1. Merge Conventional Commits into `main`.
2. Release Please opens or updates a release pull request.
3. The release pull request updates the changelog and
   `src/comfyui_plugin/__init__.py`.
4. Merge the release pull request to create the version tag and GitHub release.

The package version is single-sourced from `src/comfyui_plugin/__init__.py`.
Do not manually maintain a second version value in packaging metadata.

## Commit format

Use `<type>[optional scope]: <description>` with types such as `feat`, `fix`,
`docs`, `refactor`, `test`, `build`, and `ci`. Breaking changes use `!` after
the type or scope, or a `BREAKING CHANGE:` footer. Headers must be no longer
than 100 characters.