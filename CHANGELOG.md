# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.4.6] - 2026-12-30

### Changed

- No change to the package itself. The packages locked for its development are updated, with a security fix for filelock.

## [0.4.5] - 2026-11-16

### Changed

- `requires-python` is now `>=3.11.5` (was `>=3.11`), the floor of every soupsieve release that fixes its current security advisories. Python 3.11.0 to 3.11.4 are no longer supported

### Security

- Locked soupsieve 4.1 (was 2.9.1), clearing four advisories in CSS selector compilation and matching. suggests itself calls no CSS selectors, so the package was not exposed through its own code

## [0.4.4] - 2026-11-13

### Changed

- Updated locked dependencies: ruff 0.17.3, virtualenv 21.15.6, and filelock 4.2.9
- Updated tooling: ruff pre-commit hook 0.17.3 and astral-sh/setup-uv 10.3.3 in the CI workflows
- Synced the repo with the repotemplates 0.15.0 tooling template

## [0.4.3] - 2026-10-21

### Security

- Bumped locked dependencies to patched versions, resolving the open Dependabot alert and the advisories found by pip-audit: urllib3 2.8.0 (unbounded chunk-size line buffering), certifi 2026.10.19, pillow 13.0.0, and virtualenv 21.14.8

### Fixed

- `get_suggests_tree` creates the parent directory of `save_to` when it does not exist, instead of failing to open the file

### Changed

- Updated locked dependencies: polars 2.0.0, matplotlib 3.11.2, pre-commit 4.7.0, pyrefly 1.4.0, and ruff 0.17.1
- Updated GitHub Actions: astral-sh/setup-uv 10.3.0, actions/upload-artifact 7.0.2, actions/download-artifact 8.0.2, and pypa/gh-action-pypi-publish 1.14.3
- The source distribution now includes `CHANGELOG.md`
- Tests run with coverage by default, and CI fails below 50% coverage

## [0.4.2] - 2026-07-26

First release published to PyPI. The `suggests` name on PyPI was controlled by
another party until [pypi/support#9871](https://github.com/pypi/support/issues/9871#issuecomment-4633850179)
was resolved and ownership was transferred to this project.

### Security

- Bumped locked dependencies to patched versions, resolving all 15 open Dependabot alerts: pillow 12.3.0 (heap out-of-bounds writes, decompression bombs, and DoS) and soupsieve 2.9.1 (ReDoS and memory exhaustion)

### Changed

- Updated grouped dependencies: polars 1.42.1, beautifulsoup4 4.15.0, adjusttext 1.4.0, matplotlib 3.11.0, pyrefly 1.1.1, pytest 9.1.1, and ruff 0.15.20
- GitHub Actions workflows now pin actions to commit SHAs; updated actions/checkout 7.0.1, astral-sh/setup-uv 8.3.2, and pypa/gh-action-pypi-publish 1.14.1
- `add_metanodes` uses `hstack` instead of the horizontal `pl.concat` deprecated in polars 1.42

## [0.4.1] - 2026-06-10

### Security

- Bumped locked dependencies to patched versions, resolving all open Dependabot alerts: urllib3 2.7.0, pillow 12.2.0, requests 2.34.2, idna 3.18, Pygments 2.20.0, and pytest 9.0.3

### Changed

- Updated grouped dependencies: polars 1.41.2, matplotlib 3.10.9, pytest-cov 7.1.0, and ruff 0.15.16

## [0.4.0] - 2026-06-10

### Added

- `suggests-plot` command for rendering a network plot from any edge-list CSV (requires the `viz` extra); demo and plot scripts moved into the package as `suggests.scripts`
- PyPI publish workflow (tag-triggered, gated on the `PUBLISH_ENABLED` repository variable) and Dependabot configuration

### Changed

- `get_google_url()` and `get_bing_url()` results are cached, and the requester's URL caches are bounded
- `to_edgelist()` uses a faster columnar build

### Fixed

- Import error in the `nets` module on Python 3.11 (deferred annotations)
- `sleep=0` no longer falls back to the default throttle delay

### Removed

- Unused functions `set_edge_attributes`, `get_source_target_columns`, `parse_raw_data`, `get_edges`, and `parse_bing_qry`

## [0.3.1] - 2026-03-21

### Added

- `plot_network()` for rendering suggestion networks with an igraph layout, Louvain communities, and adjustText labels, plus `spacing` and `label_alpha` parameters
- Test suite with pytest, coverage, integration-test fixture data, and a GitHub Actions CI workflow
- Type hints and docstrings across all modules

### Changed

- **Breaking:** migrated data operations from pandas and numpy to polars
- **Breaking:** requires Python >= 3.11
- New `add_metanodes()` API
- Replaced deprecated `str.concat` with `str.join`

### Fixed

- Bugs in the requester, `set_edge_attributes()`, and `parse_bing_qry()`
- Multi-parent concatenation in `add_parent_nodes()`
- Demo script handling of mixed-type Google data

## [0.3.0] - 2026-03-12

### Added

- Language support: `hl` parameter for Google and `mkt` parameter for Bing, with encoding-aware result decoding

### Changed

- API parameters are URL-encoded for Google and Bing
- Removed `sclient` from the public API (still used internally by `get_google_url`)
- Migrated packaging from Poetry to uv

## [0.2.0] - 2025-02-04

### Added

- Argument for setting session headers
- Demo script

### Changed

- Requires pandas and numpy >= 2
- Switched to a Poetry v2 setup
- Replaced deprecated `datetime.utcnow()` usage

### Removed

- Unused general utilities

## [0.1.3] - 2024-11-12

### Changed

- Cleanup, docstrings, and type hints across modules

### Removed

- bumpversion configuration

## [0.1.2] - 2024-10-29

First tagged release.

### Changed

- Replaced the root logger with a package-scoped logger
- Use the full `beautifulsoup4` package name in dependencies

[Unreleased]: https://github.com/gitronald/suggests/compare/v0.4.6...HEAD
[0.4.6]: https://github.com/gitronald/suggests/compare/v0.4.5...v0.4.6
[0.4.5]: https://github.com/gitronald/suggests/compare/v0.4.4...v0.4.5
[0.4.4]: https://github.com/gitronald/suggests/compare/v0.4.3...v0.4.4
[0.4.3]: https://github.com/gitronald/suggests/compare/v0.4.2...v0.4.3
[0.4.2]: https://github.com/gitronald/suggests/compare/v0.4.1...v0.4.2
[0.4.1]: https://github.com/gitronald/suggests/compare/v0.4.0...v0.4.1
[0.4.0]: https://github.com/gitronald/suggests/compare/v0.3.1...v0.4.0
[0.3.1]: https://github.com/gitronald/suggests/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/gitronald/suggests/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/gitronald/suggests/compare/v0.1.3...v0.2.0
[0.1.3]: https://github.com/gitronald/suggests/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/gitronald/suggests/releases/tag/v0.1.2
