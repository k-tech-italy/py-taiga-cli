# Releasing taiga-cli

Releases are published to [PyPI](https://pypi.org/project/taiga-cli/) by
`.github/workflows/release.yml` when a GitHub Release is published. The package version comes
from the git tag (`uv-dynamic-versioning`): there is no version to edit in `pyproject.toml`.

## TL;DR

```bash
uv run tox                                                # on develop, must pass
gh pr create --base master --head develop --fill          # then wait for CI and merge
gh release create v1.2.0 --target master --generate-notes # add --prerelease for rc/b/a
```

Then watch **Actions → Release** and check https://pypi.org/project/taiga-cli/.
Tag only on `master`; a version can be uploaded to PyPI only once.

## Branch model

- `develop`: integration branch. Feature branches are merged here; CI runs on every push.
- `master`: released code. Docs are published from it, and **releases are tagged only on
  `master`**. The workflow refuses a tag that is not on `master`.

## Versioning

Tags are PEP 440 versions with a `v` prefix:

| Kind          | Tag example  | PyPI version |
|---------------|--------------|--------------|
| Final         | `v1.2.0`     | `1.2.0`      |
| Release cand. | `v1.2.0rc1`  | `1.2.0rc1`   |
| Beta / alpha  | `v1.2.0b1`   | `1.2.0b1`    |

A version can be uploaded to PyPI only once, even if it is later deleted. When in doubt, cut
an `rc` first.

## Steps

### 1. Prepare `develop`

```bash
git switch develop && git pull
uv run tox                       # must pass
```

Make sure the docs (`docs/`) and bundled skills (`src/taiga_cli/skills/`) describe the
behaviour being released.

### 2. Merge `develop` into `master`

Open a PR `develop` → `master` (GitHub UI, or `gh pr create --base master --head develop`),
wait for CI to pass and merge it.

### 3. Create the GitHub Release

1. On GitHub: **Releases → Draft a new release**.
2. **Choose a tag**: type the new tag (e.g. `v1.2.0`) and select *Create new tag on publish*.
3. **Target**: `master`.
4. **Previous tag**: the last release; click **Generate release notes** and edit as needed.
5. Tick **Set as a pre-release** for `rc`/`b`/`a` versions.
6. Click **Publish release**.

Equivalent from the command line:

```bash
gh release create v1.2.0 --target master --generate-notes          # final
gh release create v1.2.0rc1 --target master --generate-notes --prerelease
```

### 4. Watch the workflow

Under **Actions → Release** the workflow:

1. checks the tag commit is on `master`;
2. runs lint, tests and the docs build;
3. builds the sdist and wheel and checks the wheel version matches the tag;
4. uploads to PyPI via trusted publishing (environment `pypi`, which may require approval).

### 5. Verify

```bash
uvx --from taiga-cli==1.2.0 taiga-cli --help
```

Check the project page on PyPI shows the new version.

## When something goes wrong

- **Fails before the upload** (wrong branch, tests, version mismatch): fix the cause, then
  delete the release and its tag and start again from step 3:

  ```bash
  gh release delete v1.2.0 --cleanup-tag --yes
  git fetch --prune --prune-tags
  ```

- **Fails during the upload**: re-run the failed job from the Actions page.
- **A bad version reached PyPI**: it cannot be replaced. Yank it on PyPI
  (*Manage → Releases → Options → Yank*) and release a new version with the fix.

## One-time setup (already done)

- PyPI trusted publisher: repository `k-tech-italy/py-taiga-cli`, workflow `release.yml`,
  environment `pypi`.
- GitHub environment `pypi` (**Settings → Environments**); adding required reviewers is
  recommended so nothing is published without a check.
