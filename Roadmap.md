# OpenAV Roadmap

OpenAV is developed in phases. Each phase is complete only when its code compiles, its tests pass, and its documentation is updated. The project deliberately avoids claiming capabilities before they are implemented and tested.

> **Development preview.** OpenAV is not production-ready antivirus. See the status table for what actually exists today.

## Status at a glance

| Phase | Scope | Status |
| --- | --- | --- |
| 1 | Foundation: workspace, core types, errors, CLI | **Complete** |
| 2 | Basic scanner: files, directories, SHA-256, reports | **Complete** |
| 3 | Signature engine: format, database, matching | **Complete** |
| 4 | File analyzer: PE, ELF, Mach-O, scripts | **Complete** |
| 5 | Heuristic engine: rules, confidence, explanations | **Complete** |
| 6 | Threat management: history, quarantine, restore | **Complete** |
| 7 | Advanced: real-time, behavior, secure updates | **Complete** |
| 8 | Production hardening: on-access protection, performance, stability | **Complete** |
| 9 | Advanced features: ML detector, eval harness, deeper analysis, release engineering | 🟨 |

**Legend:** ✅ done · 🟨 in progress · □ planned

## Phase 1 - Foundation (complete)

| Deliverable | Status |
| --- | --- |
| Cargo workspace with edition 2024 and workspace dependency management | ✅ |
| Initial crates: core, scanner, signatures, analyzer, heuristics, CLI | ✅ |
| Shared types: detections, threat classification, severity, confidence | ✅ |
| Error handling and scan reports | ✅ |
| Initial `openav` CLI | ✅ |
| MIT license, README, contributing guide | ✅ |

## Phase 2 - Basic scanner (complete)

| Deliverable | Status |
| --- | --- |
| Single-file scanning | ✅ |
| Recursive directory scanning with depth limits | ✅ |
| Streaming SHA-256 hashing with a bounded header prefix | ✅ |
| Glob-based exclusions | ✅ |
| Symbolic-link handling with cycle detection | ✅ |
| Per-file error recovery and scan summaries | ✅ |
| Progress reporter and cancellation hooks | ✅ |
| Scan reports with counters, detections, errors, and duration | ✅ |

## Phase 3 - Signature engine (complete)

| Deliverable | Status |
| --- | --- |
| Versioned text signature database format | ✅ |
| Strict validation of untrusted databases (size, lines, entries, digests) | ✅ |
| SHA-256 lookup and signature matching | ✅ |
| Threat identification with severity and classification | ✅ |
| Built-in EICAR test signature | ✅ |
| Signature detector plugged into the scanner via the `Detector` trait | ✅ |
| Per-entry provenance (source and license) in format v2 | ✅ |
| Curation CLI: `signatures add`, `merge`, `verify`, `stats` | ✅ |

## Phase 4 - File analyzer (complete)

Safe, bounded inspection of file structures without executing anything, exposed through `openav analyze file <path>`.

| Deliverable | Status |
| --- | --- |
| File format identification (PE, ELF, Mach-O, archives, text) | ✅ |
| PE header and section inspection (entry point, subsystem, permissions, entropy) | ✅ |
| ELF header and program header inspection (W+X segments, executable stack) | ✅ |
| Mach-O thin and universal header inspection | ✅ |
| Script analysis and suspicious characteristics (language detection, obfuscation, download/execute) | ✅ |
| PDF and OLE/Office document indicators (JavaScript, auto actions, embedded files, macros, encryption) | ✅ |
| CLI surface for on-demand analysis with human and JSON output | ✅ |
| 39 analyzer tests covering valid, truncated, and malformed headers | ✅ |

## Phase 5 - Heuristic engine (complete)

| Deliverable | Status |
| --- | --- |
| Weighted heuristic rules over analyzer facts | ✅ |
| Suspicious file characteristics and potentially malicious structures | ✅ |
| Detection confidence scoring derived from the heuristic score | ✅ |
| Explainable results listing every matched rule and its weight | ✅ |
| Conservative thresholds that keep one weak indicator below detection | ✅ |
| Findings always classified as suspicious, never confirmed malware | ✅ |
| Scanner integration with a `--no-heuristics` opt-out | ✅ |
| Advisory-only design: no deletion or quarantine from heuristics alone | ✅ |
| Unit and CLI integration tests | ✅ |

## Phase 6 - Threat management (complete)

| Deliverable | Status |
| --- | --- |
| Persistent threat history with lifecycle actions (detected, quarantined, restored, removed, false positive) | ✅ |
| Quarantine vault with integrity preservation and non-executable storage | ✅ |
| Verified restoration that refuses to overwrite an existing file | ✅ |
| Explicit scan integration (`--quarantine`, `--history`) with heuristic opt-in | ✅ |
| CLI management: `quarantine list\|info\|restore\|remove`, `history list\|false-positive` | ✅ |
| False-positive reporting with analyst notes | ✅ |
| Path-traversal protection, private vault permissions, and tamper-detection tests | ✅ |

## Phase 7 - Advanced capabilities (complete)

Delivered:

| Deliverable | Status |
| --- | --- |
| Real-time filesystem monitoring with debounced events (`openav watch`) | ✅ |
| Platform-native watching behind a safe cross-platform crate | ✅ |
| Process monitoring and explainable behavioral scoring (`openav monitor`) | ✅ |
| Ed25519-signed definition updates with size and digest verification | ✅ |
| Atomic installation, installed-state verification, and rollback | ✅ |
| Directory and HTTP(S) update sources (HTTPS enforced except loopback) | ✅ |
| Multi-key trust files for key rotation, plus key generation and signing | ✅ |
| Automated key rotation through signed transitions and a protected trust store | ✅ |
| Bounded archive member scanning (ZIP, TAR, GZIP, TAR.GZ) with decompression-bomb limits | ✅ |
| Parallel directory scanning with deterministic, order-preserving report merging | ✅ |
| Byte-pattern rule engine (TOML rules, hex wildcards, ASCII strings) | ✅ |
| Graceful Ctrl+C scan cancellation | ✅ |
| Hosted signed update channel on GitHub Pages with a published trust key | ✅ |
| CLI: `watch`, `monitor`, and `update check\|apply\|status\|rollback\|keygen\|sign` | ✅ |
| Cross-platform CI (Windows, Linux, macOS) with format, clippy, and tests | ✅ |
| Initial trust-key distribution via OPENAV_INITIAL_KEY env var (runtime override of compiled-in anchor); out-of-band initial setup, automatic rotation thereafter | ✅ |
| On-access protection API designed and compilable | ✅ |
| Behavioral enforcement available and opt-in (advisory remains the default) | ✅ |
| On-access protection via the user-mode reactive path: ReadDirectoryChangesW on Windows, inotify on Linux, FSEvents on macOS | ✅ |
| Kernel-level protection: Linux fanotify permission events implemented; Windows WFP/minifilter and macOS kernel paths not implemented - see [docs/fanotify-status.md](https://github.com/scorpionlegend/OpenAV/blob/main/docs/fanotify-status.md) | 🟨 |
| Quarantine integration design (ready for implementation) | ✅ |

## Phase 8 - Production hardening (complete)

Done:

| Deliverable | Status |
| --- | --- |
| Quarantine integration implementation | ✅ |
| Cross-platform dispatcher | ✅ |
| CLI enhancements for enforcement mode | ✅ |
| Integration test suite | ✅ |
| Production-ready stability testing | ✅ |
| Performance benchmarking | ✅ |
| False positive analysis and threshold tuning | ✅ |
| User documentation and tutorials | ✅ |

Milestone 5 (on-access protection) is complete for the user-mode reactive path: `openav-watch` drives `openav-protection` with ReadDirectoryChangesW on Windows, inotify on Linux, and FSEvents on macOS. Enforcement stays opt-in - `BehaviorConfig::default()` returns Advisory mode (no auto-quarantine, no prompts, threshold 0.7). The path is reactive: it cannot veto a write or block execution before it happens, and Linux fanotify permission events remain pending (they need unsafe syscalls, which the workspace forbids - see [docs/fanotify-status.md](https://github.com/scorpionlegend/OpenAV/blob/main/docs/fanotify-status.md)).


## Phase 9 - Advanced features 🟨

Plan: [docs/phase9.md](https://github.com/scorpionlegend/OpenAV/blob/main/docs/phase9.md). Milestones 1-4 are complete; milestones 5 and 6 are nearly complete (Linux fanotify and release artifact signing remain). Each milestone finishes only when its code compiles, its tests pass, and the documentation is updated.

Milestone 1 - Pluggable ML detector interface:

| Deliverable | Status |
| --- | --- |
| ModelDetector over the existing Detector trait, with a documented feature-vector schema from analyzer facts | ✅ |
| Feature-gated model backends; default build contains no model or inference dependency | ✅ |
| Reproducible reference model (logistic regression) to test the wiring end to end | ✅ |
| A missing or failing model degrades to no findings, never aborts a scan | ✅ |

Milestone 2 - Evaluation harness:

| Deliverable | Status |
| --- | --- |
| Benign/malicious corpus layout (no live malware in the repository) | ✅ |
| openav-eval harness reporting TP/FP/TN/FN with per-rule attribution | ✅ |
| Recorded baselines, gated in CI against regressions | ✅ |

Milestone 3 - Deeper static analysis (sandboxing of analysis, never execution):

| Deliverable | Status |
| --- | --- |
| Per-file CPU, memory, and archive-member budgets | ✅ |
| Recursive archive inspection with depth limits and cycle protection | ✅ |
| Bounded static script deobfuscation feeding existing indicators | ✅ |

Milestone 4 - Behavioral observation mode:

| Deliverable | Status |
| --- | --- |
| Bounded per-process timeline instead of polling snapshots only | ✅ |
| Timeline-driven rules with synthetic-input unit tests | ✅ |
| Enforcement stays opt-in; advisory remains the default | ✅ |

Milestone 5 - On-access protection completion:

| Deliverable | Status |
| --- | --- |
| Windows WFP / minifilter path (or a documented, tested ReadDirectoryChangesW enforcement path) - ReadDirectoryChangesW path documented in [docs/on-access.md](https://github.com/scorpionlegend/OpenAV/blob/main/docs/on-access.md) and tested end to end | ✅ |
| Linux fanotify permission events with inotify fallback - implemented via the safe `fanotify-rs` wrapper (no unsafe code); kernel permission blocking needs `CAP_SYS_ADMIN`, inotify fallback otherwise; kernel round trip verified as root (see [docs/fanotify-status.md](https://github.com/scorpionlegend/OpenAV/blob/main/docs/fanotify-status.md)) | ✅ |
| macOS FSEvents enforcement path - same platform-neutral dispatcher over FSEvents via openav-watch; covered by the CI matrix | ✅ |
| Single dispatcher feeding behavioral engine and quarantine vault | ✅ |

Milestone 6 - Release engineering:

| Deliverable | Status |
| --- | --- |
| Criterion benchmarks tracked over time | ✅ |
| Signed cross-platform release builds with checksums - builds and SHA-256 checksums exist; detached Ed25519 signing is wired into the release workflow but needs the `OPENAV_RELEASE_SIGNING_KEY` CI secret and the matching public key published under `docs/updates/` | □ |
| Versioned docs published per release | ✅ |

Non-goals: executing scanned files even in a sandbox, shipping unreproducible models, automatic blocking from heuristic or ML findings alone, and any production antivirus claim before on-access protection is tested across platforms.

## Guiding principles

1. OpenAV is an antivirus engine, not merely a file-hashing utility.
2. The detection engine is reusable independently of the CLI.
3. Cross-platform compatibility is considered from the beginning.
4. Platform-specific functionality stays isolated behind abstractions.
5. Security, reliability, and detection accuracy come first.
6. The architecture stays extensible for future detection technologies.
7. The project remains fully open source under the MIT license.
8. No placeholder detection that falsely reports malware protection.
9. Implemented features are clearly distinguished from planned ones.
10. No claim of production-ready protection until capabilities are thoroughly tested.

## How to help

Contributions are welcome at every level. Start with [CONTRIBUTING.md](https://github.com/scorpionlegend/OpenAV/blob/main/CONTRIBUTING.md), pick a crate, and open an issue or pull request. Every change should pass:

```sh
cargo fmt --all
cargo clippy --workspace --all-targets
cargo test --workspace
```
