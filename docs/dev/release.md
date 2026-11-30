# Release process

Releases are published to PyPI by `.github/workflows/release.yml` when a GitHub Release is
published. The package version is taken from the git tag (`uv-dynamic-versioning`), so there
is no version to bump in `pyproject.toml`.

In short: merge `develop` into `master`, then publish a GitHub Release with a new tag such as
`v1.2.0` **targeting `master`**. The workflow refuses tags that are not on `master`.

The full checklist, including pre-releases and recovering from a failed release, is in
[`RELEASE.md`](https://github.com/k-tech-italy/py-taiga-cli/blob/master/RELEASE.md) at the
repository root.
