# Sindri: the `v4` branch

The redesigned Rust version of Sindri. It isn't released yet. `v3` stays in use next to it, and some v3 features were
removed or changed on purpose: see `v4/docs/MIGRATION_FROM_V3.md`.

## Where things are

- `v4/crates/`: the Rust code. `sindri` is the command people run, and the other crates each do one job.
- `v4/registry-core/`: the built-in components and collections. `v4/docs/AUTHORING.md` says how to write one.
- `v4/schemas/`: what the YAML files may contain. All but `lock.json` are generated from the code.
- `v4/tools/`: generators and checks. `v4/renovate-plugin/`: update support for Renovate.
- `v4/docs/ADRs/`: decisions. Read the one for your area before changing how it works.

## Commands

CI uses the newest stable Rust.

```bash
cd v4
cargo fmt --all --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
cargo build --workspace
cargo audit --deny warnings              # the same audit as CI
cargo run -p target-doc-gen -- --check   # generated docs are up to date
cargo run -p schema-gen -- --check       # generated schemas are up to date
```

If one of the last two fails, run it again without `--check` and commit the result. Don't edit the files they check by
hand.

## Rules

- **No crossing streams.** Never merge or cherry-pick from another version branch. Make the fix here, against this
  branch's own files.
- Ask before moving a dependency to a new major version (new minor for 0.x packages).
- An audit exception goes in `v4/.cargo/audit.toml`, with every detail the comment at its top asks for.
- Signature and trust checks are in `v4/crates/sindri-registry/`. Never loosen one to make a test pass.
- Document public functions with `///` comments.
- Commands that create, start or destroy a target can use real cloud machines that cost money. Ask before running them
  against anything but local or Docker targets.
- Never commit `.gitnexus/` or secrets.

## Changes

Open pull requests against `v4`. The CI steps live on `main` in `.github/workflows/ci-v4.yml`.
