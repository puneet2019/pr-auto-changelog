# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Features
- listen to /changelog comment and auto commit changlog ([#21](https://github.com/puneet2019/pr-auto-changelog/pull/21))

- enhance comment handling for edits and multiple comments ([#22](https://github.com/puneet2019/pr-auto-changelog/pull/22))
- skip dependabot, and have a PR template  ([#28](https://github.com/puneet2019/pr-auto-changelog/pull/28))

### Chores

- update README.md ([#24](https://github.com/puneet2019/pr-auto-changelog/pull/24))
- **deps-dev**: bump jest from 29.7.0 to 30.0.5 ([#25](https://github.com/puneet2019/pr-auto-changelog/pull/25))
- **deps**: bump @actions/core from 1.10.1 to 1.11.1 ([#27](https://github.com/puneet2019/pr-auto-changelog/pull/27))
- upgrade Node.js to 26 LTS (>= 26.15.1) ([#76](https://github.com/puneet2019/pr-auto-changelog/pull/76)) <!-- ac:cf5cd246:76 -->

### Bug Fixes

- update readme.md ([#30](https://github.com/puneet2019/pr-auto-changelog/pull/30))
- migrate eslint config to flat config format ([#66](https://github.com/puneet2019/pr-auto-changelog/pull/66)) <!-- ac:3511dfe7:66 -->

### Documentation

- update readme so anyone can follow and cleanup CI and categorize commented chlog ([#31](https://github.com/puneet2019/pr-auto-changelog/pull/31))
- update readme and cleanup parsing comments for chlog ([#32](https://github.com/puneet2019/pr-auto-changelog/pull/32))

### Changes


### CI/CD

- move GitHub Actions off deprecated Node runtimes ([#77](https://github.com/puneet2019/pr-auto-changelog/pull/77)) <!-- ac:0932f854:77 -->
- bump actions/checkout to v7.0.1 ([#78](https://github.com/puneet2019/pr-auto-changelog/pull/78)) <!-- ac:421c6baa:78 -->

## [1.0.0] - 2024-01-20

### Added
- Initial release of PR Auto Changelog action
- Support for Keep a Changelog format
- Automatic PR linking and categorization