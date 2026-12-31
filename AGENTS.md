# Sindri: the `v3.1.x` branch

The maintenance branch for Sindri 3.1. It starts at the last 3.1 release and only carries fixes on top of it. New work
goes to `v3`.

The code to change is in `v3/`. The `v1/` and `v2/` folders are old copies from before the versions had their own
branches. Don't change them here.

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

- **No crossing streams.** Never merge or cherry-pick from another branch, including `v3`. Make the fix here, against
  this branch's own files.
- Fixes only: security updates, bug fixes and patch updates to tools. No new features.
- Keep dependencies inside their current major version (current minor for 0.x packages). Ask before a bigger jump.
- An audit exception goes in `v3/.cargo/audit.toml`, with every detail the comment at its top asks for.
- `sindri deploy` and `sindri destroy` can create or delete real cloud machines that cost money. Ask before running
  them against anything but local Docker.
- Patch releases (3.1.5 and later) are tagged from this branch. Ask before creating a tag.

## Changes

Open pull requests against `v3.1.x`. List user-facing fixes in `v3/CHANGELOG.md`.
