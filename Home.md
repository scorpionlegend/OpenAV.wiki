# OpenAV Wiki

OpenAV is a modular, cross-platform antivirus engine written in Rust. It is built as a reusable engine that other applications can embed, with the `openav` command-line interface as one consumer.

> **Development preview.** OpenAV currently performs SHA-256 signature scanning over files and directories. It is **not** a production antivirus. Heuristics, behavioral detection, quarantine, and real-time protection are not implemented yet.

## Pages

- [Roadmap](Roadmap) - delivery phases, current status, and what comes next

## Quick links

- [Repository](https://github.com/scorpionlegend/OpenAV)
- [Website](https://scorpionlegend.github.io/OpenAV/)
- [Architecture](https://github.com/scorpionlegend/OpenAV/blob/main/docs/architecture.md)
- [Security model](https://github.com/scorpionlegend/OpenAV/blob/main/docs/security.md)
- [Signature database format](https://github.com/scorpionlegend/OpenAV/blob/main/docs/signatures.md)
- [Testing](https://github.com/scorpionlegend/OpenAV/blob/main/docs/testing.md)
- [Contributing](https://github.com/scorpionlegend/OpenAV/blob/main/CONTRIBUTING.md)

## Current capabilities

- Streaming SHA-256 hashing with bounded header reads
- Single-file and recursive directory scanning
- Glob exclusions, symlink cycle protection, size limits, per-file error recovery
- Versioned, strictly validated signature databases
- Signature detection with explainable findings
- On-demand file analysis: PE / ELF / Mach-O headers, script and document indicators, entropy
- Explainable heuristic scoring with advisory-only findings
- Signature database curation (`add`, `merge`, `verify`, `stats`) with per-entry provenance
- Byte-pattern rule engine (TOML rules with hex wildcards and ASCII strings)
- Archive member scanning (ZIP, TAR, GZIP, TAR.GZ) with decompression-bomb protection
- Quarantine, threat history, verified restoration, and false-positive reporting
- Reviewed digest allowlist that suppresses detections for trusted files
- Real-time filesystem watching, process/behavioral monitoring, and signed definition updates (Phase 7 in progress)
- Hosted signed update channel: https://scorpionlegend.github.io/OpenAV/updates
- CLI commands: `scan file`, `scan directory`, `analyze file`, `quarantine`, `history`, `watch`, `monitor`, `update`, `signatures info`, `status`
- JSON output and scriptable exit codes (`0` clean, `1` detections, `2` error)

## Platform support

The engine targets Windows, Linux, and macOS on x86-64 and ARM64 where practical. Core scanning is platform-independent Rust; operating-system integrations are isolated behind abstractions as they are added.

## License

MIT - see [LICENSE](https://github.com/scorpionlegend/OpenAV/blob/main/LICENSE).
