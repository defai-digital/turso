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
| `9bceb1da8` | Unit tests that simulate a restart remove only their own entry from the process-wide database registry. Before, they cleared the whole registry and broke tests running beside them. Test code only. | `c7588f4036d8` | `mvcc::database::tests::` passed 40 of 40 runs. It failed 5 of 42 before. |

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
| Full `sqlite-sqltests` corpus, Rust backend, WAL | 13,913 passed, 5 skipped |
| Full `sqlite-sqltests` corpus, Rust backend, MVCC | 13,639 passed, 279 skipped |
| Full `turso-sqltests` corpus, Rust backend, WAL | 1,627 passed, 341 skipped |
| Full `turso-sqltests` corpus, Rust backend, MVCC | 1,479 passed, 489 skipped |
| AkiDB-S 1.1.0, `cargo test --all-features` | 153 passed |
| AkiDB-S 1.1.0, `--no-default-features --features bundled,interfaces` | 40 passed |
| AkiDB-S 1.1.0, Clippy with `-D warnings` | Passed |
| AkiDB-S `turso` probe, recovery at `pending`, `commit`, `committed` and `checkpoint`, and the 4 by 20 workload | All CI assertions held |
| `cargo test --locked -p turso_core --lib --features io_memory_yield` | See the next section |

The four full corpus rows ran at `1b4cafe5a`. `v0.8.4` with only the `fts`
build fix applied gave the same counts, except 13,911 and 13,637 passed in
`sqlite-sqltests`: the two extra tests here are the TEMP trigger cases that
`84b46d7a9` adds. Nothing that passes at the base fails on the fork.

## Core unit tests

`cargo test --locked -p turso_core --lib --features io_memory_yield` runs
2,545 tests. At `9bceb1da8` one full run passed with 2,528 passed and 17 ignored,
at a host load average near 10. `mvcc::database::tests::` then passed 40 of
40 runs. `9bceb1da8` changes test code only, so the other results in the table
above still apply.

Before `9bceb1da8` the run was not stable.
`mvcc::database::tests::attached_reader_does_not_pin_read_mark_until_checkpoint_gate_is_available`
passed alone and failed beside the other tests in its module, in 5 of 42
module runs on this fork and 2 of 42 at `v0.8.4`. Each failure aborted the
test process.

The cause was in the tests. 32 sites cleared the whole process-wide database
registry to simulate a restart. Unit tests run as threads of one process, so
a clear in one test removed the entry another test had just registered. The
attached-reader test then opened a second `Database` for the same file and
read a row where it expected `Busy`. Product code does not clear the
registry, so AkiDB-S was not exposed to this.

One thing stays open. Child-process tests in `multiprocess_tests` timed out
after 60 seconds in two earlier full runs, while other builds shared the
host. They passed in the run above and in three more full runs at
`c9ead2b65` on a quieter host, at a load average between 5 and 11, each with
2,528 passed and 17 ignored. They have not been run under deliberate load.

## Not done yet

- Windows x64 and Ubuntu AMD64 runs. ADR-0004 requires every platform in the
  AkiDB-S matrix before the product depends on this fork.
- The simulator and fuzz targets.
- A 24-hour soak of AkiDB-S on the fork.
