# Contributing

The kit serves Miragon's repositories that build Orca plugins. Changes go through a pull request
with a code owner's review; `test.yml` must pass.

## Layout

The repository is grouped by the kind of part it ships, so a new action or image gets a folder of
its own instead of a new entry in the root:

- `actions/<name>/action.yml`: the composite actions, called as
  `Miragon/orca-plugin-kit/actions/<name>@<sha>`.
  - [`setup-orca`](actions/setup-orca/action.yml): installs an Orca release into the runner's
    cache with [`scripts/install-orca.mjs`](scripts/install-orca.mjs).
  - [`publish-plugin`](actions/publish-plugin/action.yml): checks out
    [Miragon/orca-plugins](https://github.com/Miragon/orca-plugins) at `main`, installs the Orca
    release its `.orca-version` names and runs its `scripts/publish-plugin.mjs`. The rules of the
    catalog live there; this action only carries its inputs.
- `images/<name>/Containerfile`: the container images, built with the repository root as context.
  - [`orca`](images/orca/Containerfile): the image `ghcr.io/miragon/orca:<version>`, which installs
    Orca with the same script.
- `scripts/`: what several parts share. Actions reach it through `$GITHUB_ACTION_PATH/../../scripts`.
- `test/`: fixtures for `test.yml`.

Reusable workflows for consumers would go to `.github/workflows/`, the only place GitHub looks for
them. Moving any of these paths breaks every consumer's `uses:`, so it is a major release.

## Testing

`test.yml` runs on every pull request:

- `setup-orca` on the channels `minimum` (against
  [`test/fixtures/orca-plugin.json`](test/fixtures/orca-plugin.json)) and `latest`, on x64 and arm64
  runners. It starts each Orca under xvfb, and `minimum` must install exactly the fixture's floor:
  change `engines.orca` there and the version in `test.yml` together.
- `publish-plugin` with `dry-run: true` on the plugin in
  [`test/fixtures/publish-plugin/`](test/fixtures/publish-plugin), against the real
  `scripts/publish-plugin.mjs` of Miragon/orca-plugins at `main`. A wrong path, option or environment
  variable fails here instead of in a consumer's release. A change in Miragon/orca-plugins can turn
  this job red too; it would break consumers the same way.
- The image of the newest Orca release, built without pushing it.

The dry run doesn't cover the token's rights, the release entry Orca computes, or opening and merging
the pull requests in the catalog. Never call `publish-plugin` without `dry-run: true` in a test.

## Images

[`image.yml`](.github/workflows/image.yml) builds `ghcr.io/miragon/orca` of one Orca release for
linux/amd64 and linux/arm64 from the newest kit release, and pushes it as
`<orca version>-<kit version>` and `<orca version>`; the newest Orca release also moves `latest`.
It runs

- every Monday, for the newest Orca release when it has no image yet,
- on a kit release that changes `images/orca/` or `scripts/install-orca.mjs`, for the newest Orca
  release, so `latest` gets the changed image,
- by hand with one Orca release, to build any other.

The workflow's `GITHUB_TOKEN` needs write access to the package: in the package settings,
**Manage Actions access** grants `orca-plugin-kit` the Write role.

## Versioning

Consumers pin a commit with the version as a comment (`@<sha> # v1.2.0`). Dependabot moves those
pins on every release.

| Change                                                        | Version |
| ------------------------------------------------------------- | ------- |
| An input or output removed or renamed, or its meaning changed | major   |
| A new input, output or channel                                | minor   |
| A fix, a pinned action moved, a new Node minor or patch       | patch   |

Commit messages follow Conventional Commits; `feat!` or `fix!` marks a major. release-please keeps
a release pull request open; merging it tags `vX.Y.Z` and moves `vX` to the same commit. Only the
release-please app creates `v*` tags. The same pull request sets the new version in the examples of
`README.md`: it replaces the first version in every line between `x-release-please-start-version` and
`x-release-please-end`, so keep other versions, such as those of other actions, outside these blocks.

`publish-plugin` follows the rules of Miragon/orca-plugins at `main`, whatever version is pinned:
its version covers its inputs, not the catalog's checks.
