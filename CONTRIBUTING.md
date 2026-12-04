# Contributing

[fork]: https://github.com/github/metrics-exporter-statsd/fork
[pr]: https://github.com/github/metrics-exporter-statsd/compare
[code-of-conduct]: CODE_OF_CONDUCT.md

Hi there! We're thrilled that you'd like to contribute to this project. Your help is essential for keeping it great.

Contributions to this project are [released](https://help.github.com/articles/github-terms-of-service/#6-contributions-under-repository-license) to the public under the [project's open source license](LICENSE.md).

Please note that this project is released with a [Contributor Code of Conduct][code-of-conduct]. By participating in this project you agree to abide by its terms.

## Submitting a pull request

1. [Fork][fork] and clone the repository
1. Set up a local build
1. Create a new branch: `git checkout -b my-branch-name`
1. Make your change
1. Push to your fork and [submit a pull request][pr]
1. Pat yourself on the back and wait for your pull request to be reviewed and merged.

Here are a few things you can do that will increase the likelihood of your pull request being accepted:

* Write tests.
* Keep your change as focused as possible. If there are multiple changes you would like to make that are not dependent upon each other, consider submitting them as separate pull requests.
* Write a good PR description
* Write a [good commit message](https://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html).

## Setting up a local build

Make sure you have [rust toolchain installed](https://www.rust-lang.org/tools/install) on your system and then:

```sh 
cargo build && cargo test
```

Run clippy and fix any lints:

```sh
cargo fmt --all -- --check
cargo clippy -- --deny warnings -D clippy::unwrap_used
cargo clippy --tests -- --deny warnings -A clippy::unwrap_used
```

## Releasing a crate

Releases are managed with [release-plz](https://release-plz.dev). Publishing uses [crates.io Trusted Publishing](https://crates.io/docs/trusted-publishing), so no long-lived API token is stored in this repository.

1. Run the [`Create release PR`](../../actions/workflows/create-release-pr.yaml) workflow via *Run workflow*. It opens a PR with version and changelog updates.
2. Review and adjust the generated changelog and version.
3. Get PR approval and merge it. The [`publish-release.yaml`](../../actions/workflows/publish-release.yaml) workflow publishes the new version and creates its git tag and GitHub release.

Before the first automated release, allow GitHub Actions to create and approve pull requests, create a `crates-io` environment, and configure a Trusted Publisher for `github/metrics-exporter-statsd` with workflow `publish-release.yaml` and environment `crates-io`. A direct crate owner with a verified crates.io email must configure it at [crate settings](https://crates.io/crates/metrics-exporter-statsd/settings).

Keep the `# Changelog` title and `## [Unreleased]` heading in `CHANGELOG.md`; review and edit generated entries in the release PR.

## Resources

* [How to Contribute to Open Source](https://opensource.guide/how-to-contribute/)
* [Using Pull Requests](https://help.github.com/articles/about-pull-requests/)
* [GitHub Help](https://help.github.com)
