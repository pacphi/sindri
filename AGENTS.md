# Sindri: the `v3` branch

The Rust version of Sindri that is in active use. It sets up development environments in the cloud or in Docker from
YAML files.

## Where things are

- `v3/crates/`: the Rust code. `sindri` is the command people run, and the other crates each do one job.
- `v3/extensions/`: one folder per extension. `v3/registry.yaml` lists them, `v3/profiles.yaml` groups them, and
  `v3/compatibility-matrix.yaml` says which versions work together.
- `v3/schemas/`: what the YAML files may contain.
- `v3/docs/`: this version's documents. Start with `ARCHITECTURE.md`, `EXTENSIONS.md` and `MAINTAINER_GUIDE.md`.

## Commands

The Rust version is set in `v3/rust-toolchain.toml`.

```bash
cd v3
cargo fmt --all --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
cargo build --workspace
cargo audit --deny warnings      # the same audit as CI
```

## Rules

- **No crossing streams.** Never merge or cherry-pick from another version branch. Make the fix here, against this
  branch's own files.
- Keep dependencies inside their current major version (current minor for 0.x packages). Ask before a bigger jump.
- An audit exception goes in `v3/.cargo/audit.toml`, with every detail the comment at its top asks for.
- Before you change, rename or remove a function, find everything that uses it, and say so first if the change reaches
  far. If the GitNexus tools are set up, use `impact` for this, and `detect_changes` before a commit. If not, search
  the code.
- `sindri deploy` and `sindri destroy` can create or delete real cloud machines that cost money. Ask before running
  them against anything but local Docker.
- Never commit `.gitnexus/`, secrets or a real `sindri.yaml` with account details.

## Changes

Open pull requests against `v3`. The CI steps live on `main` in `.github/workflows/ci-v3.yml`. Patch releases come from
`v3.1.x`, not from this branch.
