# Changelog

All notable changes to this project will be documented in this file.

## [Unreleased]

### Added
- calc/cli: Support analyzing a single Python file path (in addition to directories)
- analysis: Pass API key to LiteLLM, allow unknown models to fall through to provider, add GPT-5 and GPT-5-mini model aliases

### Changed
- core: Updated file discovery to accept files and refined exclusions
- docs: README updated with single-file usage example
- tests: Added unit tests for single-file analysis and core metric coverage improvements

### Fixed
- lint: Resolved ruff SIM102 and import-sorting issues

