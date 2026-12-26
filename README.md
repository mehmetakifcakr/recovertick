# RecoverTick

![Rust 1.85+](https://img.shields.io/badge/rust-1.85%2B-orange)
![no_std](https://img.shields.io/badge/no__std-default-blue)
![dependencies 0](https://img.shields.io/badge/dependencies-0-brightgreen)
![license MIT or Apache 2.0](https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-blue)
[![CI](https://github.com/mehmetakifcakr/recovertick/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/mehmetakifcakr/recovertick/actions/workflows/ci.yml)

**Replay the failure. Bound the recovery. Keep the controller predictable.**

RecoverTick is a small Rust decision engine for embedded controllers, robotics
and simulation. A pure application model proposes typed state transitions and
effect intents. The engine owns logical time, bounded retries, terminal fallback
and an allocation-free decision journal.

This is the working 0.1.0 source baseline and MVP. It does not claim safety
certification, hardware recovery, durable logging or a measured MCU worst-case
execution time. The crate has not been published to crates.io, and no GitHub
Release is currently listed.

## Quick start

The bundled `Motor` is a simulation model. In your controller, implement `Model`
with your own `State`, `Event`, `Fault` and `Effect` types.

```rust
fn main() {
use recovertick::{demo::{Motor, MotorEvent, MotorState}, Command, Engine, Policy, Transition};
let policy = Policy::new(2, 3).unwrap();
let fallback = Transition::silent(MotorState::Stopped);
let mut engine = Engine::<Motor, 16>::new(Motor, MotorState::Idle, policy, fallback).unwrap();
let decision = engine.dispatch(Command::event(1, MotorEvent::Start)).unwrap();
assert_eq!(decision.after.state, MotorState::Running);
}
```

Run the complete fault/recovery/replay example:

```sh
cargo run --example motor --locked
```

```text
tick 1: Scheduled { fault: Unavailable, attempts: 0, retry_at: 4 }
tick 4: Scheduled { fault: Unavailable, attempts: 1, retry_at: 7 }
tick 7: Applied { effect: Some(Drive) }
replay verified: Running
```

## Install

Until publication, depend on the source in this repository:

```toml
[dependencies]
recovertick = { git = "https://github.com/mehmetakifcakr/recovertick" }
```

When a version is published, use `recovertick = "0.1"` instead. Publication is
not implied by the existence of this repository or its version tag.
The crate has no runtime, build or development dependencies; all library code
uses `core`. Host examples and the benchmark use `std`.

## Architecture

```mermaid
flowchart LR
    IO[Sensor / event source] -->|typed Command + logical tick| A[Async input adapter]
    A --> V[Validate time, lifecycle, capacity]
    V --> M[Pure application Model]
    M --> C[Commit state and decision record]
    C --> J[Fixed-capacity journal segment]
    C -->|effect intent| D[External actuator driver]
    J -->|take_journal + caller archive| R[Replay verifier]
    R --> M
```

`src/model.rs` defines the public contracts. `src/engine.rs` owns lifecycle and
commit rules. `src/journal.rs` owns storage; `src/replay.rs` recomputes decisions.
Drivers and clocks stay outside the engine, so the same input trace can run on
a workstation or MCU with the same model version and policy.

## Recovery and error semantics

* Ticks are caller-defined `u64` units. Equal ticks are accepted; backwards ticks
  are rejected. The engine never reads a wall clock.
* `max_retries` counts additional evaluations after the original failure.
  A budget of zero commits fallback on the first fault.
* A failed reducer leaves domain state unchanged and retains its event.
  `Command::retry(tick)` reevaluates that event once at or after its deadline.
  Fresh events cannot replace it while recovery is pending.
* Exhaustion or deadline overflow commits the configured fallback and halts the
  engine. Its optional effect intent is returned in that one terminal decision.
  Further commands are rejected. Start a new engine for a new session.
* Application faults are `Outcome::Scheduled` or `Outcome::Halted`. Invalid
  commands return `DispatchError` without changing time, state, counters or log.
* One accepted command appends one record. A full segment returns `TraceFull`
  before calling the application reducer.

The retry mechanism retries **decisions**. It does not retry asynchronous I/O or
ensure exactly-once delivery of effects. A returned intent must still be applied
by your driver; represent driver acknowledgements as application events when
needed. Session-local record sequence numbers are useful for deduplication but
are not globally unique operation identifiers.

## Async input and cancellation

```rust
let command = core::future::ready(Command::event(1, MotorEvent::Start));
let record = engine.dispatch_async(command).await?;
```

Use any executor to await your input future. The engine waits only for the input
and then calls synchronous dispatch without another await. Dropping the future
while input is pending leaves the engine unchanged. Queue consumption and input
source cancellation are the source's responsibility. There is no background
task, executor dependency or busy retry loop.

## Archive and replay

```rust
let segment = engine.take_journal(); // State and global sequence are preserved.
let replayed = recovertick::verify_replay::<Motor, _, 1>(
    Motor, MotorState::Idle, policy, fallback, segment.iter(),
)?;
```

Archive each returned segment before dropping it if you need complete session
replay. Chain segment iterators in order and replay from the explicit original
state with the original model, policy and fallback. The verifier checks sequence,
input, full before/after snapshots and outcome, using bounded workspace.
Missing prefixes, gaps and recomputation mismatches fail.

A matching trace prefix is valid; detecting a missing tail requires an external
expected count or manifest. Records have ordinary Rust memory layout, not a
stable binary format. Verification is semantic, not cryptographic authentication.
An application model with hidden mutable state, clocks, randomness or I/O violates
the purity contract; `&self` alone cannot enforce determinism.

## Performance and resource bounds

The engine allocates no heap memory and forbids unsafe code. Dispatch performs
one reducer evaluation and a bounded amount of bookkeeping independent of log
capacity. Actual cost also depends on the size of copied application types.
Journal RAM grows linearly with capacity; `take_journal` may initialize/move a
whole segment, and callers must budget archive buffers and stack usage.

See [measured host layouts, benchmark method and unverified MCU targets](docs/PERFORMANCE.md).
To reproduce the host measurements from a checkout, record the commit, toolchain
and platform with the results. Run the benchmark three times and report each
run’s p50 and p99. Avoid comparing results across different build profiles or
machines without recording the differences.

```sh
git rev-parse HEAD
rustc -Vv
uname -sm
cargo tree --locked --offline
cargo run --release --example footprint --locked
cargo bench --bench dispatch --locked
```

The benchmark measures successful counter dispatches in batches of 256. The
percentiles summarize average dispatch time per batch. Fault recovery, driver
I/O and MCU timing require separate measurements.

### Verified CI results

The [26 December 2026 CI run](https://github.com/mehmetakifcakr/recovertick/actions/runs/51956034517)
passed formatting, Clippy, debug and release tests on Linux, Windows and macOS,
Rust 1.85.1 compatibility, the Cortex-M build and package dry-run. The
[Linux Rust 1.85.1 job](https://github.com/mehmetakifcakr/recovertick/actions/runs/51956034517/job/160638469736)
passed 25 tests in each build profile and one doctest. Its optimized benchmark
reported p50 **12.56 ns** and p99 **15.14 ns** per dispatch using batch averages
(1,000 batches of 256 dispatches) on an x86-64 Ubuntu runner. These figures
come from a single CI run on a host runner and do not establish MCU timing.

## Verify and contribute

```sh
cargo fmt --all -- --check
cargo clippy --all-targets --all-features --locked -- -D warnings
cargo test --all-targets --all-features --locked
cargo test --release --all-targets --all-features --locked
cargo test --doc --all-features --locked
RUSTDOCFLAGS="-D warnings" cargo doc --no-deps --all-features --locked
cargo check --lib --target thumbv7em-none-eabihf --locked
cargo package --locked --allow-dirty
cargo publish --dry-run --locked --allow-dirty --registry crates-io
```

Install the embedded target with
`rustup target add thumbv7em-none-eabihf --toolchain 1.85.1`.
The toolchain file pins the development compiler; CI also checks current stable.
See [contribution rules](CONTRIBUTING.md) and
[research, architecture and Codex work blocks (Turkish)](docs/MARKET_AND_SPEC.tr.md).

## CI and release

The included workflow checks formatting, Clippy, debug/release tests, doctests,
docs, Linux/Windows/macOS, MSRV, Cortex-M and package publication dry-run.
Actions use verified commit pins and read-only default permissions.

The workflow is configured for this repository's `main` branch. Test jobs have
read-only permissions; only the tag-gated release job receives write access.
The registry token is exposed only to the publish step. Confirm crate-name
availability and configure the repository-scoped `CARGO_REGISTRY_TOKEN` secret
before attempting the first public release.

The workflow only publishes a `vMAJOR.MINOR.PATCH` tag that exactly matches the
Cargo version, points to the current `main` commit, and passes every quality
job. Pull requests, branch pushes and manual workflow dispatch cannot publish.
A retried publication skips an existing version only when its archive checksum
matches; a conflict requires a new version. Crates.io versions are immutable.
No release or registry upload is performed by local verification.

## License

Dual licensed under [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE).

