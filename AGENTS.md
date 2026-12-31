# Sindri: the `v2` branch

The Bash and Docker version of Sindri. It gets bug fixes, security updates and small documented improvements. New
features usually go to `v3` or `v4`.

## Where things are

- `v2/cli/`: the commands people run. Shared helpers are in `v2/cli/extension-manager-modules/` and `v2/docker/lib/`.
- `v2/docker/lib/extensions/`: one folder per extension.
- `v2/deploy/adapters/`: one script per place it can deploy to.
- `v2/test/`: tests.
- `v2/docs/`: this version's documents.

## Commands

Run these from the top folder. This branch has no `package.json`, so the `make v2-*` targets that call `pnpm` don't work
here.

```bash
bash v2/test/unit/yaml/run-all-yaml-tests.sh             # extension and profile checks
shellcheck v2/cli/sindri                                 # check each script you change
docker build -t sindri:v2-local -f v2/Dockerfile .       # build the image
bash .github/scripts/v2/npm-audit.sh                     # the same audit as CI
```

Some of the extension checks already fail on this branch. Compare with a run from before your change.

## Rules

- **No crossing streams.** Never merge or cherry-pick from another version branch. Make the fix here, against this
  branch's own files.
- Keep dependencies inside their current major version. Ask before a bigger jump.
- Start new scripts with `set -euo pipefail`, and put quotes around variables: `"$var"`.
- An audit exception goes in `v2/npm-audit-ignore`, with every detail the comment at its top asks for.
- `sindri deploy` and `sindri destroy` can create or delete real cloud machines that cost money. Ask before running
  them against anything but local Docker.

## Changes

Open pull requests against `v2`. The CI steps live on `main` in `.github/workflows/ci-v2.yml`. Patch releases come from
`v2.5.x`, not from this branch.
