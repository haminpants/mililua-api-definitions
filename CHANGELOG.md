# Changelog

All notable changes to this project will be documented in this file.

## [Unreleased]

### Changed
- Cleaned up Gil Resource formatting.
- Enforce extracted class fields with `(exact)` tag for Signals and Structures.

## [3.7.4]

### Added
- Custom variable typing support for Player Credentials.

### Changed
- Updated definitions and documentation for Genshin Impact version 7.3.

## [3.7.2]

### Changed
- Fixed incorrect enum index display for enum completion suggestions.
- Clarified which type enum completion suggestions are for.

## [3.7.0]

### Changed
- Separates Save Explorer into "Save Explorer (Global)" and "Save Explorer (CN)" to resolve incompatibility with CN server accounts.

## [3.6.0]

### Added
- Gil Resource Extraction for Script Mapping identifiers and reference paths.

## [3.5.0]

### Added
- Autocomplete Enum suggestions for functions with Enum parameters.

## [3.4.7]

### Changed
- Fixed Structure name extraction for structures with conflicting names, short names, or names containing special characters and whitespaces.

## [3.4.3]

## Added
- Add documentation to overloaded functions created for typed return values.

## [3.4.2]

## Added
- Read-only workspace settings to prevent accidental editing of the internal API definitions.

## [3.4.1]

### Added
- Word Completion is automatically disabled for new projects.
- Quick access buttons in the status bar hover menu to toggle Word Completions and the Need Nil Check lint.

## [3.4.0]

### Added
- Gil Resource Extraction for Structures.

### Changed
- Added type-checking for Custom Variables through `game.GetGlobalCustomVariableValue`.

## [3.3.0]

### Changed
- Added type-checking for Script Variables through `script:GetParam`.

## [3.2.0]

### Added
- Gil Resource Extraction for Custom Variable names.

## [3.1.0]

### Added
- Gil Resource Extraction for Script Variable names.

## [3.0.0]

### Changed
- Full extension rewrite.

## [2.4.0]

### Added
- Save Explorer.

## [2.3.0]

### Added
- Gil Resource Extraction for Client Control names.

## [2.2.0]

### Added
- Gil Resource Extraction for Client Control Template indexes.

## [2.1.0]

### Added
- Gil Resource Extraction for Signals.

## [2.0.0]

### Added
- Gil Resource Extraction for Script Text Variables.

## [1.3.0]

### Added
- Code snippets for creating lifecycle functions, Tweens, and Tween Sequences.

## [1.2.0]

### Added
- Status bar item to show whether definitions are currently active.

## [1.1.0]

### Removed
- "Open Docs" command.

## [1.0.0]