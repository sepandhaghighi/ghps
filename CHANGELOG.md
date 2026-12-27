# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/en/1.0.0/)
and this project adheres to [Semantic Versioning](http://semver.org/spec/v2.0.0.html).

## [Unreleased]
### Added
- `--info` CLI argument
- `_build_error_html` function
### Changed
- Default values moved to `params.py`
- `_load_config` function modified
- `_GHRequestHandler` class `send_error` method modified
- Server shutdown bug fixed
- Test system modified
## [0.8] - 2026-11-08
### Added
- `quiet` parameter
- `--quiet` CLI argument
- `--config` CLI argument
- `from_config` method
### Changed
- Test system modified
- Build system modified
- `Python 3.15` added to `test.yml`
- `README.md` updated
## [0.7] - 2026-09-22
### Added
- `host` parameter
- `--host` CLI argument
### Changed
- Test system modified
- `README.md` updated
## [0.6] - 2026-08-31
### Added
- Custom default error page
### Changed
- Server header modified
## [0.5] - 2026-08-02
### Added
- `directory_listing` parameter
- `--directory-listing` CLI argument
### Changed
- 404 page headers modified
- Port validation bug fixed
- `GHPageServer` class `start` method modified
- Error messages updated
- Dependencies structure modified
- Test system modified
- `README.md` updated
## [0.4] - 2026-05-08
### Added
- `GHPSError` class
- `GHPSValidationError` class
- `GHPSRuntimeError` class
- Port error messages
### Changed
- Test system modified
## [0.3] - 2026-04-05
### Added
- `auto_open` parameter
- `--auto-open` CLI argument
- Random port support
### Changed
- Test system modified
- CLI error messages updated
- `README.md` updated
## [0.2] - 2026-03-19
### Added
- Logo
- Input validation
### Changed
- Test system modified
- `README.md` updated
## [0.1] - 2026-02-27
### Added
- `GHPageServer` class
- Command line interface
- Test system

[Unreleased]: https://github.com/sepandhaghighi/ghps/compare/v0.8...dev
[0.8]: https://github.com/sepandhaghighi/ghps/compare/v0.7...v0.8
[0.7]: https://github.com/sepandhaghighi/ghps/compare/v0.6...v0.7
[0.6]: https://github.com/sepandhaghighi/ghps/compare/v0.5...v0.6
[0.5]: https://github.com/sepandhaghighi/ghps/compare/v0.4...v0.5
[0.4]: https://github.com/sepandhaghighi/ghps/compare/v0.3...v0.4
[0.3]: https://github.com/sepandhaghighi/ghps/compare/v0.2...v0.3
[0.2]: https://github.com/sepandhaghighi/ghps/compare/v0.1...v0.2
[0.1]: https://github.com/sepandhaghighi/ghps/compare/bc0a425...v0.1



