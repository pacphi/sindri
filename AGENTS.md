# Sindri: the `v2.5.x` branch

The maintenance branch for Sindri 2.5. It starts at the last 2.5 release and only carries fixes on top of it. New work
goes to `v2`.

The code to change is in `v2/`. The `v1/` and `v3/` folders are old copies from before the versions had their own
branches. Don't change them here.

## Commands

Run these from the top folder.

```bash
bash v2/test/unit/yaml/run-all-yaml-tests.sh             # extension and profile checks
shellcheck v2/cli/sindri                                 # check each script you change
docker build -t sindri:v2-local -f v2/Dockerfile .       # build the image
bash .github/scripts/v2/npm-audit.sh                     # the same audit as CI
```

Some of the extension checks already fail on this branch. Compare with a run from before your change.

## Rules

- **No crossing streams.** Never merge or cherry-pick from another branch, including `v2`. Make the fix here, against
  this branch's own files.
- Fixes only: security updates, bug fixes and patch updates to tools. No new features.
- Keep dependencies inside their current major version. Ask before a bigger jump.
- An audit exception goes in `v2/npm-audit-ignore`, with every detail the comment at its top asks for.
- `sindri deploy` and `sindri destroy` can create or delete real cloud machines that cost money. Ask before running
  them against anything but local Docker.
- Patch releases (2.5.2 and later) are tagged from this branch. Ask before creating a tag, and never mark one as GitHub's
  Latest release.

## Changes

Open pull requests against `v2.5.x`. List user-facing fixes in `v2/CHANGELOG.md`.
