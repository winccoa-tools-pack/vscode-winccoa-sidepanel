# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.3] - 2026-12-30

### Added

- Add rebase-open-prs workflow

### Fixed

- update PR activity workflow to v1.0.1 (#76)
- align test dependency and update cross-spawn (#63)
- align sidepanel branch protections (#64)
- auto-merge major Dependabot updates (#60)
- use organization marketplace publisher (#39)

### Changed

- deps-dev(deps-dev): bump @vscode/test-electron from 2.5.2 to 4.0.0 (#75)
- deps-dev(deps-dev): bump glob from 15.0.9 to 15.0.12 (#74)
- deps-dev(deps-dev): bump globals from 17.15.0 to 17.15.1 (#73)
- deps-dev(deps-dev): bump the dev-tools group with 2 updates (#72)
- pin PR activity workflow to v1.0.0
- bump crazy-max/ghaction-github-labeler from 6 to 7 (#40)
- deps-dev(deps-dev): bump glob from 13.0.6 to 15.0.9 (#66)
- deps-dev(deps-dev): bump @vscode/vsce from 3.7.1 to 4.1.1 (#43)
- bump serialize-javascript and mocha (#59)
- add pull request activity labels (#61)
- align .github with the template (workflows, rulesets, settings) (#37)
- use org changelog actions, drop local copies (#36)
- refresh README badges/requirements
- fix template text and license grammar
- migrate to org-level reusable workflows
- deps-dev(deps-dev): bump glob from 13.0.0 to 13.0.6
- Finalize changelog for 0.1.1
- bump actions/checkout from 4 to 6

## [Unreleased]

## [0.1.1] - 2025-12-14

### Added

- Structured logging system with ExtensionOutputChannel
- Configurable log levels: ERROR, WARN, INFO, DEBUG, TRACE
- Visual log level icons (❌ ⚠️ ℹ️ 🔍 🔬) in output channel
- Detailed logging for all commands and operations
- Auto-show output channel on errors
- Timestamp and source information in log messages
- Toolbar buttons in Console view for quick access (Open Config, Open LogViewer)
- Automatic output channel display when toolbar buttons are clicked
- Integration with WinCC OA LogViewer extension
- Logging when opening VS Code Marketplace for extension installation
- Enhanced Makefile with test-local target for local development
- Version counter system in local builds (test-local-XX format)

### Changed

- Replaced console logging with unified ExtensionOutputChannel (matching ctrllang extension)
- Updated log level setting to use uppercase values for consistency
- Improved error reporting with structured log messages

## [0.1.0] - 2025-12-10

### Added

- Initial release
- System view for WinCC OA project monitoring
- Console view for manager monitoring and control
- Real-time status updates via REST API integration
- Manager control commands (Start, Stop, Restart)
- System control commands (Start, Stop, Restart)
- CTRL Library reload functionality
- Project information display
- Configuration file quick access
