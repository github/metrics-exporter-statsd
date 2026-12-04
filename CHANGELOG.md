# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.9.1](https://github.com/github/metrics-exporter-statsd/compare/0.9.0...0.9.1) - 2026-12-04

### Fixed

- fix lints

### Other

- Document the metrics 0.25 upgrade
- Grant pull-requests: read to release-plz release job
- Align CI and releases with rust-gems
- Upgrade metrics to 0.25
- Merge pull request #114 from github/dependabot/cargo/metrics-0.24.6
- Merge remote-tracking branch 'origin/main' into dependabot/cargo/metrics-0.24.6
- Merge pull request #111 from github/dependabot/cargo/cadence-1.8.0
- Update thiserror to fix generated-code Clippy errors
- Align RustSec workflow with merged Blackbird audit reporting
- Add RustSec auditing aligned with Blackbird workflows
- Bump thiserror from 2.0.18 to 2.0.21
- Bump metrics from 0.24.3 to 0.24.6
- Bump actions/checkout from 6.1.0 to 7.0.1
- Pin GitHub Actions to commit SHAs
- Bump cadence from 1.6.0 to 1.8.0
- Bump thiserror from 2.0.17 to 2.0.18
- switch to known-working syntax
- set dependabot to run at 05:00 UTC on the first Sunday of the month
- switch dependabot to monthly
- Bump metrics from 0.24.2 to 0.24.3
- Bump actions/checkout from 5 to 6
- Bump thiserror from 2.0.16 to 2.0.17
- Bump thiserror from 2.0.15 to 2.0.16
- Bump thiserror from 2.0.14 to 2.0.15
- remove the unused Histogram struct
- Bump thiserror from 2.0.12 to 2.0.14
- Bump actions/checkout from 4 to 5
- Update README.md
- Bump cadence from 1.5.0 to 1.6.0
- Bump metrics from 0.24.1 to 0.24.2
- Bump crossbeam-channel from 0.5.12 to 0.5.15 in the cargo group
- Add explict permissions.
- Bump thiserror from 2.0.6 to 2.0.12
- Merge pull request #80 from github/dependabot/cargo/metrics-0.24.1
- Bump thiserror from 1.0.64 to 2.0.6

### Changed

- Upgrade `metrics` to 0.25 (from 0.24) ([#118](https://github.com/github/metrics-exporter-statsd/pull/118)).

## [0.9.0](https://github.com/github/metrics-exporter-statsd/compare/4b0e2947a5d5...0.9.0) - 2024-10-21

### Changed

- Upgrade `metrics` to 0.24 (from 0.23) ([#70](https://github.com/github/metrics-exporter-statsd/pull/70)).
- Upgrade `cadence` to 1.5 (from 1.4) ([#67](https://github.com/github/metrics-exporter-statsd/pull/67)).
- Update the crates.io `categories` to `development-tools` (previously `observability` and `operations`) ([#72](https://github.com/github/metrics-exporter-statsd/pull/72)).

### Other

- Update `Cargo.lock` to `thiserror` 1.0.64 (from 1.0.59), which does not affect the published crate ([#65](https://github.com/github/metrics-exporter-statsd/pull/65), [#66](https://github.com/github/metrics-exporter-statsd/pull/66)).

## [0.8.0](https://github.com/github/metrics-exporter-statsd/compare/0.7.0...4b0e2947a5d5) - 2024-05-30

### Changed

- **Breaking:** Upgrade `metrics` to 0.23 (from 0.22), requiring Rust 1.70.0 (up from 1.65.0); thanks to @ijc ([#60](https://github.com/github/metrics-exporter-statsd/pull/60)).
- Upgrade `cadence` to 1.4, raising the minimum required version from 1.0 ([#56](https://github.com/github/metrics-exporter-statsd/pull/56), [#58](https://github.com/github/metrics-exporter-statsd/pull/58)).
- Send counter increments to `cadence` as `u64` instead of casting them to `i64`, now that `cadence` 1.3 supports `u64` counters, so values above `i64::MAX` are no longer wrapped to negative numbers; thanks to @James-Bartman for proposing this change ([#55](https://github.com/github/metrics-exporter-statsd/pull/55), [#56](https://github.com/github/metrics-exporter-statsd/pull/56)).

### Other

- Update `Cargo.lock` to `thiserror` 1.0.59, which does not affect the published crate ([#57](https://github.com/github/metrics-exporter-statsd/pull/57)).

## [0.7.0](https://github.com/github/metrics-exporter-statsd/compare/0.6.0...0.7.0) - 2024-01-12

### Added

- Add `StatsdBuilder::with_sink` to build a recorder with a custom `cadence` metric sink ([#23](https://github.com/github/metrics-exporter-statsd/pull/23)).

### Changed

- **Breaking:** Upgrade `metrics` to 0.22 (from 0.21), a major breaking change in `metrics` that removed `set_boxed_recorder` in favor of `set_global_recorder`; thanks to @ijc ([#44](https://github.com/github/metrics-exporter-statsd/pull/44)).
- Upgrade `cadence` to 1.0 (from 0.29) ([#45](https://github.com/github/metrics-exporter-statsd/pull/45)).

### Removed

- **Breaking:** Remove `StatsdRecorder::new`, which was public in 0.6.0 and built a recorder from a `StatsdClient` and a histogram type; recorders are now created through `StatsdBuilder` ([#23](https://github.com/github/metrics-exporter-statsd/pull/23)).

### Fixed

- Ignore `metrics` operations that StatsD does not support (descriptions via `describe_*`, `Counter::absolute`, `Gauge::increment`, and `Gauge::decrement`) instead of hitting `unimplemented!` panics, and document the limitation ([#46](https://github.com/github/metrics-exporter-statsd/pull/46)).

## [0.6.0](https://github.com/github/metrics-exporter-statsd/compare/0.5.0...0.6.0) - 2023-08-17

### Other

- Update `Cargo.lock` to `metrics` 0.21.1 ([#29](https://github.com/github/metrics-exporter-statsd/pull/29)), `cadence` 0.29.1 ([#28](https://github.com/github/metrics-exporter-statsd/pull/28)), and `thiserror` 1.0.40 ([#25](https://github.com/github/metrics-exporter-statsd/pull/25)); this release has no source or dependency-requirement changes, and `Cargo.lock` does not affect the published crate.

## [0.5.0](https://github.com/github/metrics-exporter-statsd/compare/0.4.0...0.5.0) - 2023-04-25

### Changed

- Upgrade `metrics` to 0.21 (from 0.20) ([ec447c9](https://github.com/github/metrics-exporter-statsd/commit/ec447c970390601e0f61685fd1c7ec4a38b0f11e)).

### Other

- Point the README documentation link at docs.rs instead of crates.io; thanks to @CleanCut ([#20](https://github.com/github/metrics-exporter-statsd/pull/20)).
- Update `Cargo.lock` to `thiserror` 1.0.39 (from 1.0.31), which does not affect the published crate ([#21](https://github.com/github/metrics-exporter-statsd/pull/21), [#24](https://github.com/github/metrics-exporter-statsd/pull/24)).

## [0.4.0](https://github.com/github/metrics-exporter-statsd/compare/0.3.0...0.4.0) - 2022-07-26

### Changed

- Upgrade `metrics` to 0.20 (from 0.19), updating the recorder's `describe_*` methods to take `SharedString` descriptions ([#13](https://github.com/github/metrics-exporter-statsd/pull/13)).

### Other

- Fix a broken `cadence` link in the README ([#11](https://github.com/github/metrics-exporter-statsd/pull/11)).
- Update `Cargo.lock` to `thiserror` 1.0.31, which does not affect the published crate ([#10](https://github.com/github/metrics-exporter-statsd/pull/10)).

## [0.3.0](https://github.com/github/metrics-exporter-statsd/compare/0.2.0...0.3.0) - 2022-06-03

### Changed

- Upgrade `metrics` to 0.19 (from 0.18) ([#8](https://github.com/github/metrics-exporter-statsd/pull/8)).

## [0.2.0](https://github.com/github/metrics-exporter-statsd/compare/0.1.0...0.2.0) - 2022-06-03

### Removed

- **Breaking:** Remove `StatsdBuilder::install`, which installed the global recorder and could cause metrics to stop emitting when an importing application links a different version of `metrics` than this library depends on; applications must now call `metrics::set_boxed_recorder` after building the recorder via `StatsdBuilder`, and the documentation was updated accordingly ([#7](https://github.com/github/metrics-exporter-statsd/pull/7)).

## [0.1.0](https://github.com/github/metrics-exporter-statsd/releases/tag/0.1.0) - 2022-06-02 [YANKED]

### Added

- Initial release of a `metrics-rs` exporter that reports metrics to StatsD, built on the `cadence` crate.
