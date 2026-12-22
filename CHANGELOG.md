# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- Corrected arXiv manuscript and PDF for *Insuring Agentic Processes* (`paper/`).
- Recorded prompt files, model responses, judge labels and result tables for the
  measurement, pooling and attestation experiments (`acsac2026-paper/`).
- Curated Rust workspace (`agent-insure-core/`) with the four crates used by the
  privacy and attestation experiments.
- `validate_recorded_results.py` to replay the reported statistics offline from the
  saved outputs, with checks and corrections described in `VALIDATION.md`.
- `SHA256SUMS` for the released files.

### Security
- Copyrighted text reproduced by models is redacted from the recorded responses;
  each redaction keeps the original length and SHA-256.

[Unreleased]: https://github.com/sarkar-dipankar/agent-risk-evidence/commits/main
