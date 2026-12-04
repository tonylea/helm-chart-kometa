# Changelog

All notable changes to this project will be documented in this file. See [commit-and-tag-version](https://github.com/absolute-version/commit-and-tag-version) for commit guidelines.

## [1.2.0](https://github.com/tonylea/helm-chart-kometa/compare/v1.1.0...v1.2.0) (2026-12-04)

### Features

* support extra volumes and mounts ([2e03d52](https://github.com/tonylea/helm-chart-kometa/commit/2e03d527861228fbd98ed7bad287761097914043))

## [1.1.0](https://github.com/tonylea/helm-chart-kometa/compare/v1.0.0...v1.1.0) (2026-11-28)

### Features

* mount a claim at /config/backups for Kometa's backups ([8e6ddde](https://github.com/tonylea/helm-chart-kometa/commit/8e6ddde5eacfa10dd1796bb64e39c59b51d69769))

### Documentation

* trim the backups claim's README entry to one table row ([5e508cf](https://github.com/tonylea/helm-chart-kometa/commit/5e508cfbe884a5c94f54abd9e5d129c2d7ae8e8e))

## 1.0.0 (2026-11-22)

### Features

* run Kometa on a schedule, as a non-root CronJob with a read-only config ([cecafb6](https://github.com/tonylea/helm-chart-kometa/commit/cecafb6fa12efd1d53d3da5775c4ccd5dd6930a2))

### Bug Fixes

* default to a daily run at 05:00, London time ([d3bbc36](https://github.com/tonylea/helm-chart-kometa/commit/d3bbc36de7730eadbadb710accf3d45914ae0303))
* retry a failed run with Kubernetes' default back-off ([747231c](https://github.com/tonylea/helm-chart-kometa/commit/747231c1eb11b60b6a69e951134fffdcbadaa617))

### Documentation

* describe the chart, its values and how to contribute ([68b2ee1](https://github.com/tonylea/helm-chart-kometa/commit/68b2ee1bf7300bc5d52367b274ffaffb1640c317))
