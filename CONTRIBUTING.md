# Contributing

## Local setup

The development compiler is pinned in `rust-toolchain.toml` (Rust 1.85.1).
Install the Cortex-M target for the embedded check:

```sh
rustup target add thumbv7em-none-eabihf --toolchain 1.85.1
```

Run the local checks below before submitting a change. GitHub Actions also tests
stable Rust on Linux, macOS and Windows:

```sh
cargo +1.85.1 fmt --all -- --check
cargo +stable clippy --all-targets --all-features --locked -- -D warnings
cargo +1.85.1 test --all-targets --all-features --locked
cargo +1.85.1 test --release --all-targets --all-features --locked
cargo +1.85.1 test --doc --all-features --locked
RUSTDOCFLAGS="-D warnings" cargo +1.85.1 doc --no-deps --all-features --locked
cargo +1.85.1 check --lib --target thumbv7em-none-eabihf --locked
cargo +stable package --locked --allow-dirty
cargo +stable publish --dry-run --locked --allow-dirty --registry crates-io
```

## Changes and pull requests

For behavior changes, open an issue with a minimal failing trace, initial state,
policy, fallback and model version when practical. Include the regression test
with the fix. For timing claims, identify the target, clock, compiler,
optimization flags and measurement method; distinguish measurements from goals.

Keep the core `no_std`, allocation-free, safe Rust and dependency-free. Keep
transport, persistence and executor integrations in separate adapters. Reducer
evaluation must not depend on hidden time, randomness or side effects.

Use a focused branch and pull request. Explain the problem and technical
approach, list the exact checks run, and call out public API and documentation
impact. Update the changelog for user-visible behavior or API changes; do not
add unreleased work to the `0.1.0` section. Public API changes require accurate
rustdoc and a compatibility rationale. Effect-delivery or safety guarantees
require an explicit design and evidence.

Do not include credentials, private data or unredacted device logs in issues or
pull requests. See [SECURITY.md](SECURITY.md) for vulnerability reporting.

By contributing, you agree to license your contribution under MIT or Apache-2.0,
at the recipient's option, unless explicitly agreed otherwise.

