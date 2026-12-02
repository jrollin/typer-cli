# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).


## [0.12.0] - 2026-12-02

### Bug Fixes

- Prevent empty-menu panic and fix per-key timing
- Count chars not bytes when generating lessons
- Make stats/config persistence atomic and crash-resilient
- Auto-install cargo-edit for cargo set-version

### Documentation

- Sync test count and dead-code annotations
- Sync structure and test count after refactors

### Miscellaneous Tasks

- Bump checkout to v7 and action-gh-release to v3

### Other Changes

- Merge pull request #1 from jrollin/fix/code-review-findings

fix: code-review findings (bugs, robustness, refactors)
- Move to edition 2024 and bump all dependencies
- Merge pull request #2 from jrollin/chore/bump-deps-edition-2024

build(deps)!: edition 2024, Rust 1.100 and dependency bumps

### Performance

- Index typing content in O(1) via a parallel Vec<char>
- Borrow lessons in render_menu instead of cloning per frame

### Refactoring

- Address code-review quality findings
- Share bigram/trigram drill logic via DrillItem trait
- Split render.rs into a by-concern module + test aggregation

### Testing

- Cover multibyte input, slow-key boundary, and custom parser edges

## [0.11.0] - 2026-02-22

### Documentation

- Add layout selection design and implementation plan

### Features

- Derive Serialize/Deserialize for LayoutVariant
- Add Config struct and load_config/save_config to Storage
- Add Settings screen for in-app layout selection with persistence

### Miscellaneous Tasks

- Bump version to 0.11.0

### Refactoring

- Load layout from config file, remove --layout CLI arg
- Remove orphaned clap::ValueEnum derive and clap dependency

### Testing

- Add Config default and JSON roundtrip tests, remove stale dead_code allow
- Add load_config error handling test for invalid JSON

## [0.10.0] - 2026-02-21

### Documentation

- Update missing feature task and requirements

### Features

- Add history, details, and export sub-views
- Add French AZERTY Mac layout support

### Miscellaneous Tasks

- Bump version to 0.10.0

### Refactoring

- Use clap ValueEnum for layout variant validation

## [0.9.0] - 2026-01-06

### Documentation

- Update documentation for Row Training feature

### Miscellaneous Tasks

- Bump version to 0.9.0

## [0.8.2] - 2026-01-03

### Miscellaneous Tasks

- Bump version to 0.8.2

### Performance

- Optimize git-cliff installation with binary download

## [0.8.1] - 2026-01-03

### Bug Fixes

- Use --tag flag in git-cliff to assign commits to version section

### Miscellaneous Tasks

- Bump version to 0.8.1

## [0.8.0] - 2026-01-03

### Bug Fixes

- Correct right-hand finger assignments on number row
- Show space errors as red dots for visibility

### Documentation

- Standardize requirements files to US-X naming convention

### Miscellaneous Tasks

- Sync Cargo.toml to v0.7.0 and add historical CHANGELOG
- Add release automation script and documentation
- Bump version to 0.8.0

## [0.7.0] - 2025-12-31

### Documentation

- Document intentional dead code annotations for Phase 3+
- Streamline documentation and eliminate redundancy

### Features

- Implement AltGr modifier support for French AZERTY keyboard
- Add custom user-provided markdown lessons
- Add Enter key support and random newlines in practice content

### Refactoring

- Clean up dead code and implement practice_weight() usage

## [0.6.0] - 2025-12-30

### Features

- Enhance statistics page UI with improved visual design

## [0.5.0] - 2025-12-30

### Bug Fixes

- Prevent integer underflow panic when typing too fast
- Resolve clippy empty line after doc comment warning

### Features

- Add French accented bigrams and trigrams for comprehensive typing practice
- Add two-level menu system for improved lesson navigation
- Add visual grouping separators in lesson menus

### Refactoring

- Standardize script naming and improve French accent handling

## [0.4.2] - 2025-12-29

### Refactoring

- Replace superscript key with Escape key in keyboard layout

## [0.4.1] - 2025-12-29

### Features

- Improve finger color differentiation in keyboard display

## [0.4.0] - 2025-12-29

### Features

- Improve lesson menu UX with scrolling and reversed flow
- Add finger-based training with 24 lessons and AZERTY corrections

## [0.3.1] - 2025-12-28

### Features

- Use last checkout action and cache for release

## [0.3.0] - 2025-12-28

### Bug Fixes

- Change F/H shortcuts to Ctrl+F/Ctrl+H to prevent typing conflict

### Features

- Add visual AZERTY keyboard display with real-time highlighting
- Add smart shift highlighting and persistent toggle hints
- Add character-level visual feedback in typing display
- Add red color highlighting for mistyped characters
- Improve interface layout with reorganized blocks and consistent margins

### Miscellaneous Tasks

- Remove unused Finger import from keyboard module

## [0.2.3] - 2025-12-26

### Bug Fixes

- Isolate storage tests to prevent race conditions in CI

## [0.2.2] - 2025-12-26

### Bug Fixes

- Use platform-specific binary names in release uploads

## [0.2.1] - 2025-12-26

### Documentation

- Add explanatory comments to dead_code attributes and fix CI/CD workflows

## [0.2.0] - 2025-12-26

### Features

- Implement timed sessions with multiline sliding window display
- Redesign lesson progression with key pair grouping and shift variants

### Refactoring

- Add release metadata and duplicate upload methods

## [0.1.0] - 2025-12-25

### Bug Fixes

- Add permissions to security audit job in CI workflow
- Add write permissions to release workflow
- Configure git-cliff to handle non-conventional commits gracefully
- Remove duplicate asset uploads in release workflow

### Documentation

- Update documentation for Adaptive Mode completion
- Update CLAUDE.md and README.md with Adaptive Mode details

### Features

- Add bigram training with French, English, and Code patterns
- Add code symbols practice for TypeScript, Rust, and Python
- Add Adaptive Mode for personalized typing training

### Miscellaneous Tasks

- Initial commit: Terminal-based typing trainer for AZERTY keyboards

Add Phase 1 MVP implementation with:
- Core typing engine with real-time feedback and WPM/accuracy scoring
- Home row practice lessons (AZERTY layout)
- TUI interface using ratatui
- Session statistics persistence to JSON
- Comprehensive test suite (32 tests)

Critical fixes applied:
- Remove panicking Default implementation in Storage
- Fix space display with visible colored indicators
- Preserve millisecond precision in duration serialization

🤖 Generated with [Claude Code](https://claude.com/claude-code)

Co-Authored-By: Claude Sonnet 4.5 <noreply@anthropic.com>
- Add testing utilities for Adaptive Mode
- Add GitHub Actions workflows and git-cliff changelog generation

### Other Changes

- Apply code formatting and update documentation

<!-- generated by git-cliff -->
