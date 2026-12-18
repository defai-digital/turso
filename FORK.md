# AkiDB fork of Turso

This branch is the Turso fork that AkiDB maintains under
[ADR-0004](https://github.com/defai-digital/akidb/blob/main/docs/adr/0004-maintained-engine-forks.md).
It carries fixes that AkiDB-S needs before an upstream release contains them.

| | |
| --- | --- |
| Base | Turso 0.8.4, tag `v0.8.4`, commit `72eafab83fee6ad5876657c5861b1fc9e5a39ec1`. The crates.io `turso` 0.8.4 release was published from this commit. |
| Branch | `akidb-s/perf` |
| Toolchain | Rust 1.100.1, pinned in `rust-toolchain.toml` |
| Consumer | AkiDB-S, through the `turso` and `turso_parser` crates with default features off |
| Status | Not a product dependency. AkiDB-S 1.1.0 resolves crates.io `turso =0.8.4`. |

## Rules for a change

1. Record the upstream commit a change adapts, or state that it is new here.
2. Add a test that fails before the change, or a measurement taken before
   and after it. Keep the test in this repository.
3. Keep the on-disk format and the public API of `turso` and `turso_parser`
   compatible with 0.8.4.
4. Add a row to the patch list in the same commit series.
5. Offer a new change upstream. Merging here does not wait for that.

## Patch list

Every entry so far adapts an upstream commit to the 0.8.4 code.

| Commit | Change | Upstream source | Check |
| --- | --- | --- | --- |
| `1b2a99b09` | When a group-commit waiter drops its `COMMIT` after the leader issued the record, the leader notifies the readers that depend on that waiter. Before, such a reader's `COMMIT` waited forever. | `2b594ab796a2` | `dropped_waiter_after_log_tx_releases_its_commit_dependents` in `core/mvcc/database/group_commit_tests.rs` |
| `e571447db` | `OpenWrite` reuses the statement's main pager and cached MVCC store. Before, it looked both up on every call. | `2045da57257d` | No test added here. Upstream measured the two lookups as half the cost of `op_open_write`. |
| `76de43794` | An explicit commit runs the same cleanup whether it finishes at once or resumes after I/O | `bdd6062af9ac` | CDC transaction IDs and repeated `RELEASE` on an attached database with injected I/O yields. Also lets the `io_memory_yield` test build compile without `fts`. |
| `fc97d2c2e` | Commit state is built in its box, and Unix write vectors are sized to the batch | `d2f1d510626f`, `233d360a696c` | MVCC transaction path, and byte order across the vectored-write limit |
| `a87c3a2cf` | A passive checkpoint keeps table and index data after a concurrent `ALTER` | `20dd1c153be4` | Checkpoint pause and reopen tests in `core/mvcc/database/tests.rs` |
| `b1e5398a2` | Vectored WAL appends reuse the input pages on completion | `1823e12eab2f` | Deferred visibility, raw frame order and the rolling checksum across two batches |
| `84b46d7a9` | Rolling back `DROP TABLE` restores TEMP triggers on that table | `98371195b13a` | `sqlite/conformance/sqlite-sqltests/temp_trigger.sqltest`, main and attached tables |
| `adaf5e0fa` | Type lookup skips lowercasing when no custom type is registered | `7b9396eec576` | 8,000 fewer allocations across 1,000 prepared eight-column `INSERT` statements |
| `2513b246c` | `turso_core` builds with the `fts` feature on Rust 1.100.1 | `28972ff38240` | `cargo check -p turso_core --features fts`, and the SQL conformance runner builds |
| `5bb79b033` | Toolchain pinned to Rust 1.100.1 | New here | The checks below ran on this compiler |

## Build AkiDB-S against this fork

Use a Cargo config file, so the AkiDB-S manifest and lockfile stay on the
registry release. Work in a copy of `products/akidb-s`, because the patch
rewrites the lockfile.

```toml
# fork-patch.toml
[patch.crates-io]
turso = { path = "/path/to/this/checkout/bindings/rust" }
turso_parser = { path = "/path/to/this/checkout/sqlite/parser" }
```

```sh
cargo test --all-features --config fork-patch.toml
cargo test --no-default-features --features bundled,interfaces --config fork-patch.toml
cargo clippy --all-targets --all-features --config fork-patch.toml -- -D warnings
cargo build --example qualification --config fork-patch.toml
```

Then run the `turso` probe, the four recovery phases and the workload
benchmark from the AkiDB-S
[release checks](https://github.com/defai-digital/akidb/blob/main/products/akidb-s/GA.md),
with the assertions the AkiDB CI job applies.

## Checks at `5bb79b033`

Run on 2026-12-18, macOS arm64, Rust 1.100.1.

| Check | Result |
| --- | --- |
| `cargo test --locked -p turso_core --lib --features fts index_method::fts` | 26 passed |
| `cargo test --locked -p turso_parser` | 30 passed |
| `temp_trigger.sqltest`, Rust backend, WAL | 16 passed |
| `temp_trigger.sqltest`, Rust backend, MVCC | 16 passed |
| AkiDB-S 1.1.0, `cargo test --all-features` | 153 passed |
| AkiDB-S 1.1.0, `--no-default-features --features bundled,interfaces` | 40 passed |
| AkiDB-S 1.1.0, Clippy with `-D warnings` | Passed |
| AkiDB-S `turso` probe, recovery at `pending`, `commit`, `committed` and `checkpoint`, and the 4 by 20 workload | All CI assertions held |
| `cargo test --locked -p turso_core --lib --features io_memory_yield` | See the next section |

## Core unit tests are not yet stable

`cargo test --locked -p turso_core --lib --features io_memory_yield` runs
2,545 tests. One run passed with 2,528 passed and 17 ignored. Two other runs
aborted. The host was busy with unrelated work during all of them, at a load
average between 11 and 21.

Two things failed.

- `mvcc::database::tests::attached_reader_does_not_pin_read_mark_until_checkpoint_gate_is_available`
  is an upstream test that 0.8.4 already contains. It expects `Busy` and gets
  a row. The pager then asserts `dirty pages should be empty for read txn`
  inside a destructor, which aborts the process and ends the whole run.
- Three `multiprocess_tests::*_child_process` tests timed out after 60
  seconds waiting for their start file. These failed only in the runs that
  shared the host with other builds.

The MVCC test passes alone and fails next to the other tests in its module.

| Build | Test alone | With `mvcc::database::tests::`, alternating runs |
| --- | --- | --- |
| This fork at `5bb79b033` | 40 of 40 passed | 37 of 42 passed |
| `v0.8.4` plus the one-line test build fix from `76de43794` | Not run | 40 of 42 passed |

Every failure in both builds was this test with the same two panics. The
failure is present at the base. These counts do not show whether the fork
makes it more frequent, and the cause has not been found. An earlier
unpaired series on the fork failed 3 of 6. Unmodified `v0.8.4` could not be
measured, because its test build does not compile with `io_memory_yield`
alone.

Treat this as open before AkiDB-S depends on the fork. A test that passes
alone and fails beside others in one process points at shared process state,
and AkiDB-S runs several connections in one process.

## Not done yet

- Windows x64 and Ubuntu AMD64 runs. ADR-0004 requires every platform in the
  AkiDB-S matrix before the product depends on this fork.
- The full SQL conformance suite. Only the TEMP trigger file was run here.
- The simulator and fuzz targets.
- A 24-hour soak of AkiDB-S on the fork.
