# Additive encoded parse-cache prototype: correctness checkpoint

13 October 2026. Isolated source prototype based on frozen combined preparation v2. Correctness and negative controls are qualified on Linux; performance is not established by this checkpoint. The ordinary CLI/profile callers still use the eager loader. No default switch, frozen-source integration, game execution or deployment occurred.

## API and behavior

Adds ManifestDb::load_encoded_cache_with_repairs() and opaque EncodedRepairableParseCache::scan(), returning the existing CacheRepairScan. Existing eager APIs remain available and unchanged in meaning.

The loader reads/converts all nine SQL fields in the original order before filtering, including unselected payloads and unused/obsolete rows. It retains raw signed size, exact time string and both encodings. Ordinary unique-path rows decode only after fresh metadata/token eligibility; blobs keep strict precedence, both-None is a valid cached None, and arbitrary cached parse-error/safety fields are retained. Newly decoded packages move directly into reports. Worker code has no SQLite objects or calls.

Distinct stored strings that compare equal as PathBuf trigger a correctness-only eager compatibility mode. Previously captured rows are replayed by encounter ordinal using the same SQL statement; independent last-successful and last-rejected winners are preserved. This intentionally allows eager/ineligible decoding for alias-containing manifests, including full-hash loads.

Repair provenance is consumed once per path in report order, before marker/eligibility checks, preserving duplicate behavior. Both raw encodings and scalars flow to the unchanged transaction checks. The eager completion loop was mechanically extracted to a private helper so differential pipeline tests exercise the actual baseline completion. The eager SQL loader, source-repair fence and update transaction bodies are byte-identical to v2. Normal source observation/parse and borrowed lookup are shared internally; this can change generated code despite preserved semantics, so later timing must include an independent frozen-v2 eager control as well as candidate eager/lazy.

## Passed gates

- 143 distinct Linux Rust 1.85.0 tests: 129 core, 11 CLI and 3 writer integration, in debug and again in release. No failures/ignored tests in final runs. Two example targets contain zero tests.
- 101 inherited v2 tests, plus replay of all 16 existing repair regressions through the encoded API, 15 focused codec/scanner/fence tests, and 11 parameterized SQL/provenance/compatibility tests.
- Rustfmt check; warnings-denied all-target Clippy; locked offline release workspace build.
- Exact full reports, ordering, cache-hit/parse counts, manifest identities, database rows/resources/update statistics and persisted snapshot bytes across 18 payload/staleness cases.
- All nine SQL conversion failures across six contexts (54 cases), plus conversion-order/exhaustion controls after alias dispatch.
- Thirty alias winner/order combinations, exact stored-path transaction behavior, and a real concurrent WAL writer proving the existing single-statement snapshot is retained while replaying aliases.
- Exact selected/unselected payload and raw scalar proof checks, leading-zero timestamps, negative raw sizes, mixed-update rollback and source-after-wrapper limitations.
- Zero-codec negative controls for ordinary unique-key stale, deleted, excluded, empty and full-hash paths; cached None has no codec attempt. A pointer-identity control proves a freshly decoded entries vector is moved, not deep-cloned.
- Actual repeated-candidate scans with 1/2/4 Rayon workers compare the real eager adapter and original completion helper to lazy reports and full repair proofs.
- Deterministic post-discovery metadata failure and post-metadata token-read failure compare eager/lazy errors, preserve database payloads, and retry via real fresh database/cache loads. Token failure waits for a successful hit on another worker, covering discarded partial work.
- Real identity-to-decode mutation and fresh-parse-to-wrapper mutation/deletion hooks exercise the changed observation window. The deletion hook must run once, leave the source absent, and return NotFound, preventing an unrelated earlier error from satisfying the test.

The two bytes/mtime-restoration duplicate experiments are explicitly cfg(not(windows)) and assert blake3 content-hash tokens. They do not apply to NTFS USNs, which cannot be restored by restoring bytes and mtime. Callback path comparisons use canonical paths, accounting for Windows verbatim prefixes, but native execution remains unrun.

## Scope and remaining risks

Codec timing, allocation lifetime, the identity-to-return window and parallel failure scheduling change. Encoded raw blobs/JSON remain live through scanning; this can increase peak memory, particularly when both valid encodings are present. Clone removal and codec-skipping are proven controls, not end-to-end speed or memory guarantees.

The source fence remains non-atomic. The database transaction still does not reacquire source identity after the completed wrapper. A dedicated test confirms that a source-only change at that point can pass the existing DB repair update and is then rejected by downstream source verification. No open-writer, ABA or immutable-source guarantee is added. The controlled duplicate tests do not claim identical concurrent-file race outcomes.

No performance timings, allocation benchmark, native Windows/NTFS tests, copied real-mod corpus, game loading, FPS/1% lows or deployment are qualified by this checkpoint. The next predeclared benchmark has frozen-v2 eager, candidate eager and candidate lazy controls, plus a dual-valid-encoding memory case. Existing warm launch shortcuts already bypass this full cache path.

## Reproduce

Use run.sh with explicit cargo +1.85.0. It pins CARGO_HOME/RUSTUP_HOME to the approved official toolchain, sets RUSTUP_AUTO_INSTALL=0, uses its own target, and records command/output/exit files. Dependencies are unchanged, locked and offline.

Final logs: fmt-freeze-check, tests-freeze, clippy-freeze, release-tests-freeze and release-freeze. Earlier failed test/lint/format logs remain: missing test imports, two deliberate scoped Clippy design choices, and a differential fixture whose two writes initially received different timestamps. The latter was corrected to use the same predeclared stale timestamp; it was not a production mismatch. The two local lint allowances document preserving alias key spelling without cloning every path and avoiding a per-hit heap box for a short-lived cache decision. No global warning suppression is added.

lazy-encoded-cache.patch applies to frozen v2. VALIDATED_SOURCE_MANIFEST.sha256 describes the exact 107-file delivered source tree; source/SOURCE_MANIFEST.sha256 remains historical input metadata. Packaging verifies clean patch application and exact whole-tree reconstruction. The delivered payload manifest excludes itself to avoid self-reference. Targets, executables, bytecode and downloaded dependencies are excluded; the existing tiny synthetic.package test fixture is data.
