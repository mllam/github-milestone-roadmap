# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Support an optional `docs_url` per repository and link the Neural-LAM documentation in the example roadmap.

## [v0.1.1](https://github.com/mllam/github-milestone-roadmap/releases/tag/v0.1.1) - 2026-12-14

### Fixed

- Show every issue/PR of a milestone, also in repositories with more than 100
  open issues/PRs or 100 closed PRs. The page now queries each release
  milestone's items directly and follows GitHub API pagination, instead of
  reading only the first 100 open issues/PRs and 100 recently closed PRs of the
  repository.
  [\#5](https://github.com/mllam/github-milestone-roadmap/pull/5), @leifdenby

## [v0.1.0](https://github.com/mllam/github-milestone-roadmap/releases/tag/v0.1.0) - 2026-11-17

First release.

### Added

- Package the mllam roadmap page as the reusable `github-milestone-roadmap`
  tool: `github-milestone-roadmap build` writes the static site for any set of
  repositories described in a TOML config, and `github-milestone-roadmap changes`
  (formerly `scripts/milestone_changes.py`) prints recent milestone additions
  for the same repositories. Repositories can come from several owners.
  [\#2](https://github.com/mllam/github-milestone-roadmap/pull/2), @leifdenby

### Changed

- The site is no longer deployed from this repository. Sites that use the tool
  build it in their own deploy workflow (mllam's roadmap is served at
  https://mllam.github.io/roadmap from the `mllam/mllam.github.io` repository).
  [\#2](https://github.com/mllam/github-milestone-roadmap/pull/2), @leifdenby
