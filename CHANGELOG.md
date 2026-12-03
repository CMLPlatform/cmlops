# Changelog

All notable changes to this project are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- `just mlflow-restore-test` checks a live database snapshot on demand without a scheduler or
  notification service. See the [MLflow documentation](README.md#mlflow) for its scope.

### Removed

- The per-job model launcher and host job controls. This repository deploys shared services.

[Unreleased]: https://github.com/CMLPlatform/cmlops/commits/HEAD
