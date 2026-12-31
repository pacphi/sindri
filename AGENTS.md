# Sindri: the `main` branch

Sindri sets up development environments in the cloud or in Docker from YAML files. This branch has **no product code**.
It holds the shared documents, the project policies and most of the GitHub workflows. The code is on the version
branches.

## Pick the right branch

| Branch | What it is                        | Fixes go to                           |
| ------ | --------------------------------- | ------------------------------------- |
| `v4`   | Rust redesign, not released yet   | `v4`                                  |
| `v3`   | Rust, active                      | `v3`, and `v3.1.x` for patch releases |
| `v2`   | Bash and Docker, maintenance only | `v2`, and `v2.5.x` for patch releases |
| `v1`   | Retired and locked                | Nothing. Leave it alone               |

Each version branch has its own `AGENTS.md`. Read that one before changing code there.

## Rules

- **No crossing streams.** Never merge or cherry-pick between version branches. If several need a fix, make it
  separately on each one.
- Keep each line's dependencies inside their current major version (current minor for 0.x packages). A bigger jump is a
  separate decision, so ask first.
- A security exception needs its reason, the path to the package, why no fix fits, and when to remove it. `SECURITY.md`
  says where each line keeps them.
- `renovate.json` here controls updates for every branch. A mistake in it can stop them all.
- Many workflows here also run for the version branches. Check `.github/WORKFLOW_ARCHITECTURE.md` before renaming or
  removing a job, because required checks go by name.
- Releases come from the maintenance branches. Follow `docs/RELEASE.md`, and ask before creating a tag.

## Commands

```bash
make lint          # Markdown, YAML and JSON
make links-check   # links between documents
make format        # fix formatting
```

## Changes

Work on a branch and open a pull request against `main` for documents, policies and workflows. Open it against the
version branch for anything else.
