# Changelog

All notable changes to this project are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- `just mlflow-restore-test` checks that a snapshot of `mlflow.db` opens in a throwaway MLflow
  server with the live server's runs and experiments, and pings a Healthchecks URL when
  `CMLOPS_RESTORE_HC_URL` is set. `just restore-timer` runs it weekly as a systemd user timer.
  Compose configuration errors trigger a failure ping, and ping warnings omit the URL.

[Unreleased]: https://github.com/CMLPlatform/cmlops/commits/HEAD
