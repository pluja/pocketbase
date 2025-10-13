# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.2.0] - 2025-01-14

### Added
- Enhanced Makefile with server lifecycle management
- Background server management (`serve-bg`, `serve-stop`, `serve-status`)
- Automatic integration testing with `test-integration`
- Build metadata injection (version, commit, build time)
- Comprehensive development workflow targets
- Modern GitHub Actions CI/CD pipeline
- AGENTS.md documentation for AI development

### Changed
- Modernized CI workflow with parallel testing
- Updated GitHub Actions to latest versions
- Improved testing strategy (unit vs integration)
- Enhanced README with new make targets

### Fixed
- Integration tests no longer require manual server management
- Proper cleanup of server processes and PID files

## [0.1.0] - Previous Release
- Initial fork from upstream
- Basic PocketBase Go SDK functionality