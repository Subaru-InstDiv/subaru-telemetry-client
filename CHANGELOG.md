# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

## [3.0.0] - 2026-12-07

This release has two breaking changes: the default host and the package name.

### Changed
- Removed the README's "Internal datums" section: radio IDs 0, 1 and 2 were pre-seeded only by the archived Go `sts-board`. On production STSboard, radio ID 1 does not exist, so the example's `receive` would drop the connection (#19).
- `CLAUDE.md` describes the GitHub-issue workflow instead of Jira, the current ecosystem, and the `subaru.sts` namespace rule (#16).
- `subaru.sts` is now a namespace package (the empty `src/subaru/sts/__init__.py` is removed), so other STS packages such as `subaru-telemetry-server` (`subaru.sts.cli`) can install alongside the client. Imports such as `from subaru.sts.client import Radio` are unchanged (#14).
- **Breaking:** `Radio` default `host` changed from `"sts"` (the production server hostname) to `"localhost"` for safety. Scripts targeting the production STS board must now pass `host="sts"` explicitly (#11).
- **Breaking:** the package is renamed from `subaru-sts-client` to `subaru-telemetry-client`, matching the repository. Install and pin it under the new name; the import path `subaru.sts.client` is unchanged.
