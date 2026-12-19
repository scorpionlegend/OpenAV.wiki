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

## Phase 1 - Foundation (complete)

- [x] Cargo workspace with edition 2024 and workspace dependency management
- [x] Initial crates: core, scanner, signatures, analyzer, heuristics, CLI
- [x] Shared types: detections, threat classification, severity, confidence
- [x] Error handling and scan reports
- [x] Initial `openav` CLI
- [x] MIT license, README, contributing guide

## Phase 2 - Basic scanner (complete)

- [x] Single-file scanning
- [x] Recursive directory scanning with depth limits
- [x] Streaming SHA-256 hashing with a bounded header prefix
- [x] Glob-based exclusions
- [x] Symbolic-link handling with cycle detection
- [x] Per-file error recovery and scan summaries
- [x] Progress reporter and cancellation hooks
- [x] Scan reports with counters, detections, errors, and duration

## Phase 3 - Signature engine (complete)

- [x] Versioned text signature database format
- [x] Strict validation of untrusted databases (size, lines, entries, digests)
- [x] SHA-256 lookup and signature matching
- [x] Threat identification with severity and classification
- [x] Built-in EICAR test signature
- [x] Signature detector plugged into the scanner via the `Detector` trait
- [x] Per-entry provenance (source and license) in format v2
- [x] Curation CLI: `signatures add`, `merge`, `verify`, `stats`

## Phase 4 - File analyzer (complete)

Safe, bounded inspection of file structures without executing anything, exposed through `openav analyze file <path>`.

- [x] File format identification (PE, ELF, Mach-O, archives, text)
- [x] PE header and section inspection (entry point, subsystem, permissions, entropy)
- [x] ELF header and program header inspection (W+X segments, executable stack)
- [x] Mach-O thin and universal header inspection
- [x] Script analysis and suspicious characteristics (language detection, obfuscation, download/execute)
- [x] PDF and OLE/Office document indicators (JavaScript, auto actions, embedded files, macros, encryption)
- [x] CLI surface for on-demand analysis with human and JSON output
- [x] 39 analyzer tests covering valid, truncated, and malformed headers

## Phase 5 - Heuristic engine (complete)

- [x] Weighted heuristic rules over analyzer facts
- [x] Suspicious file characteristics and potentially malicious structures
- [x] Detection confidence scoring derived from the heuristic score
- [x] Explainable results listing every matched rule and its weight
- [x] Conservative thresholds that keep one weak indicator below detection
- [x] Findings always classified as suspicious, never confirmed malware
- [x] Scanner integration with a `--no-heuristics` opt-out
- [x] Advisory-only design: no deletion or quarantine from heuristics alone
- [x] Unit and CLI integration tests

## Phase 6 - Threat management (complete)

- [x] Persistent threat history with lifecycle actions (detected, quarantined, restored, removed, false positive)
- [x] Quarantine vault with integrity preservation and non-executable storage
- [x] Verified restoration that refuses to overwrite an existing file
- [x] Explicit scan integration (`--quarantine`, `--history`) with heuristic opt-in
- [x] CLI management: `quarantine list|info|restore|remove`, `history list|false-positive`
- [x] False-positive reporting with analyst notes
- [x] Path-traversal protection, private vault permissions, and tamper-detection tests

## Phase 7 - Advanced capabilities (complete)

Delivered:

- [x] Real-time filesystem monitoring with debounced events (`openav watch`)
- [x] Platform-native watching behind a safe cross-platform crate
- [x] Process monitoring and explainable behavioral scoring (`openav monitor`)
- [x] Ed25519-signed definition updates with size and digest verification
- [x] Atomic installation, installed-state verification, and rollback
- [x] Directory and HTTP(S) update sources (HTTPS enforced except loopback)
- [x] Multi-key trust files for key rotation, plus key generation and signing
- [x] Automated key rotation through signed transitions and a protected trust store
- [x] Bounded archive member scanning (ZIP, TAR, GZIP, TAR.GZ) with decompression-bomb limits
- [x] Parallel directory scanning with deterministic, order-preserving report merging
- [x] Byte-pattern rule engine (TOML rules, hex wildcards, ASCII strings)
- [x] Graceful Ctrl+C scan cancellation
- [x] Hosted signed update channel on GitHub Pages with a published trust key
- [x] CLI: `watch`, `monitor`, and `update check|apply|status|rollback|keygen|sign`
- [x] Cross-platform CI (Windows, Linux, macOS) with format, clippy, and tests
- [x] Initial trust-key distribution via OPENAV_INITIAL_KEY env var (runtime override of compiled-in anchor); out-of-band initial setup, automatic rotation thereafter
- [x] On-access protection API designed and compilable
- [x] Behavioral enforcement (blocking, not just advisory findings)
- [x] On-access / kernel-level real-time protection (design started, WFP + fanotify + kqueue modules created)
- [x] Cross-platform protection modules (Windows WFP, Linux fanotify, macOS kqueue)
- [x] Quarantine integration design (ready for implementation)

## Phase 8 - Production hardening (planned)

In progress:

- [x] Quarantine integration implementation
- [x] Cross-platform dispatcher  
- [x] CLI enhancements for enforcement mode
- [x] Integration test suite

Planned:

- [ ] Production-ready stability testing
- [ ] Performance benchmarking
- [ ] False positive analysis and threshold tuning
- [ ] User documentation and tutorials
- [ ] Phase 9: Advanced features (sandboxing, machine learning integration, etc.)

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