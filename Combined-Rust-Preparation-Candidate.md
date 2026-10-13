# Combined Rust preparation candidate

13 October 2026. Isolated integration of the validated parse-cache repair and logical-cursor DBPF writer against the recovered Cargo 0.7.0 source. This is a source-development checkpoint, not a deployed mod or Windows/game release.

## Integration result

Both frozen patches apply cleanly in sequence to a fresh complete source copy. Their production edits do not overlap: cache repair changes manifest handling, its CLI caller and profiling example; the writer changes dbpf.rs. Original recovered source, individual candidate trees, dependencies and Cargo.lock remain unchanged.

The combined Linux Rust 1.85.0 workspace passes 97 distinct tests in both debug and release: 83 core, 11 CLI and 3 writer integration tests. This is the 67 original tests plus 16 cache-repair regressions and 14 writer regressions; counts overlap focused suites and must not be added again. All-target Clippy with warnings denied, all-workspace formatting and a locked Linux release-profile workspace build pass. Both test-profile results are recorded in the logs.

The final manifest.rs and dbpf.rs hashes match the separately qualified candidate files exactly. Combining them does not change their algorithms. The bundle contains a combined patch and full filtered source tree, with exact manifests and command logs.

## What the two changes do

- Cache repair makes rejected corrupt binary/legacy JSON cache encodings durably repairable under exact identity/fingerprint/encoding provenance checks. Actual Rust tests include real SQLite rollback, a separate writer lock and stale-target rejection before any mixed-report write. It does not remove source proofs or make arbitrary stale data reusable.
- The writer replaces buffer-draining position queries with checked logical byte accounting, preserves exact DBPF bytes and opaque compressed metadata/payloads, then explicitly flushes, checks physical size, syncs, closes and renames. Existing downstream verification remains mandatory.

Separate writer qualification found exact byte agreement for 720 synthetic timing outputs, with substantial many-small-resource preparation gains. Its large/buffer-boundary and tail results are inconclusive. Those timings were measured on the writer-only candidate, not on this combined tree; they are not end-to-end loading or FPS measurements. Cache repair received correctness tests, not a performance claim.

## Reproduce

Use the official Rust 1.85.0 toolchain with standard registry dependencies and existing C build tools. From source/:

    cargo +1.85.0 fmt --all -- --check
    cargo +1.85.0 test --locked --offline --workspace --all-targets
    cargo +1.85.0 clippy --locked --offline --workspace --all-targets -- -D warnings
    cargo +1.85.0 build --locked --offline --release --workspace
    cargo +1.85.0 test --locked --offline --release --workspace --all-targets

Offline commands require the unchanged locked dependencies already cached. The original debug test run fetched nothing new from the previously prepared shared cache. Do not infer Windows-only test coverage from Linux results.

## Provenance

Cache patch SHA-256: 66830e42b970b79fde1cbcf89d49c0505e9630cf52f5f1cac87558351469a3b0

Writer patch SHA-256: ba3714eb154c49d3a4fb96d61b70a2974bc612c38322a287a99995185f36969e

manifest.rs: 8bcc47309cd4eff7e9b60a9e99781c360984e3352e4a93230abda29081002bb1

dbpf.rs: 98c01c2aa3e69a39480b1bdfdec26936abebf686da71496e805ac8751e22e7ab

Unchanged Cargo.lock: fb046c90387ab76d43215604780d0c9346dbbf0231157fe96c0f1007642d435f

The recovered source retains its historical SOURCE_MANIFEST.sha256 and documentation. Use this bundle's top-level VALIDATED_SOURCE_MANIFEST.sha256 for the actual delivered combined tree. Bytecode caches, build targets, compiled binaries and downloaded dependencies are excluded.

## Remaining gates

- Native Windows/MSVC/NTFS, supported rename and source identity semantics, Windows-only Rust tests, C++/PowerShell runtime gates.
- Real copied-mod-corpus preparation, cold/warm/incremental states, memory and tail non-regression, filesystem durability and source/temp races.
- Cache parser-to-wrapper mutation injection, unsupported journal/final-proof cases and all separately documented retained assumptions.
- Game loading, content/save/tool compatibility, gameplay FPS and frame-time lows.

No engine decoder replacement is integrated. zlib-ng remains a separate experiment with tiny-call regressions, allocator differences and potentially observable generic output writes. No vendor executable was run, no process was patched, and neither production source nor the public repository was overwritten.
