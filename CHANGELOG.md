# Changelog

All notable changes to this project will be documented in this file.

## [v0.1.3] - 2026-12-01

### Changed
- **Dependencies**: Require `beartropy/tables: ^3.0.2` and `beartropy/ui: ^1.0.20` instead of `*`. The open constraint let apps keep `beartropy/tables` releases older than 2.9.13, which break table rendering on Laravel 13 (`__PHP_Incomplete_Class` from the hardened cache unserialization).
- **Dependencies**: Declare `livewire/livewire: ^3.7|^4.0` explicitly. Verified end to end on Laravel 13 + Livewire 4.
- **Dependencies**: Minimum PHP is now 8.2, matching `beartropy/tables`.

## [v0.1.2] - 2026-04-10

### Added
- **Docs**: AI assistant documentation (`docs/components/`, `docs/llms/`, `docs/ai-assistants/`) with API reference, usage examples, AI reference, cursor rules, and code examples.
- **Skills**: Claude Code skills (`bt-alert-system-setup`, `bt-alert-system-component`) and `skills.json` manifest for the `beartropy:skills` installer command.

## [v0.1.1] - 2026-04-07

### Changed
- Added Laravel 13 support (`illuminate/support: ^13.0`)

## [v0.1.0] - 2025-12-31

### Added
- Initial minor release v0.1.0
