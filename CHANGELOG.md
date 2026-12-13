# Changelog

All notable changes to this project will be documented in this file.

The format is based on **[Keep a Changelog](https://keepachangelog.com/en/1.1.0/)**, and this project adheres to **[Semantic Versioning](https://semver.org/spec/v2.0.0.html)**.

---

## [Unreleased]

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.21] - 2026-12-13

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-12-13). Refresh published Plasius package baselines after upstream releases.

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.20] - 2026-12-06

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-12-06). Refresh published Plasius package baselines after upstream releases.

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.19] - 2026-11-22

- Refresh supported npm dependency and security tooling baselines; preserve runtime API contracts (weekly maintenance, 2026-11-22).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - Handle detached stale-refresh rejections with or without telemetry while preserving foreground errors, shared fetches, TTL eligibility and recovery (Project #39).

- **Security**
  - (placeholder)

## [0.1.18] - 2026-10-28

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - Fence pending refreshes on tag invalidation or priming so obsolete responses cannot restore cache entries, overwrite explicit state, or remove newer in-flight work; retain current-request deduplication without generation tombstones.
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.17] - 2026-10-21

- Restore trusted-push-only CI on approved quarantined self-hosted Linux/X64 runners, retaining hosted exact-main npm OIDC publication and all quality/artifact gates.

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.16] - 2026-10-18

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-10-18). Refresh published Plasius package baselines after upstream releases.

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.15] - 2026-10-11

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-10-11). Refresh published Plasius package baselines after upstream releases.

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.14] - 2026-10-04

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-10-04). Refresh published Plasius package baselines after upstream releases.

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.13] - 2026-09-27

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-09-27). Refresh published Plasius package baselines after upstream releases.

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.12] - 2026-09-20

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-09-20). Refresh published Plasius package baselines after upstream releases.

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.11] - 2026-09-13

### Changed
- Refresh compatible npm dependencies from the registry for the weekly dependency maintenance wave.


- **Added**
  - (placeholder)

- **Changed**
  - Bound npm publication to the exact prepared `main` commit after successful push-triggered CI.
  - Added a pre-publication package inventory check to the package lifecycle.
  - (placeholder)

- **Fixed**
  - Added exact-commit CI dispatch and disabled package-manager cache finalization in both hosted validation jobs.
  - (placeholder)

- **Security**
  - Removed the npm write-token path, added a fail-closed npm 11.5.1-or-newer OIDC guard, and denied fork PR code access to reviewed CI.
  - Pinned patched transitive npm dependencies to clear the current audit baseline.
  - Moved reviewed CI to explicit GitHub-hosted runners while retaining the same-repository pull-request guard.
  - Added fail-closed source and npm-package admission for the administrative contributor registry and pinned the CI/CD runtime to Node.js 24.18.0 LTS.
  - Pinned patched transitive build-tool dependencies for the current npm audit advisories.
  - (placeholder)

## [0.1.10] - 2026-06-28

- **Added**
  - (placeholder)

- **Changed**
  - Refreshed development dependency baselines to `@types/node@26.0.1`, `@typescript-eslint/*@8.62.0`, and `eslint@10.6.0`.

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.9] - 2026-06-22

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.8] - 2026-06-22

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.6] - 2026-06-01

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.5] - 2026-05-13

- **Added**
  - (placeholder)

- **Changed**
  - Refreshed dependencies to the latest stable published versions.
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.4] - 2026-05-13

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.3] - 2026-04-21

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.2] - 2026-04-02

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.1] - 2026-03-06

- **Added**
  - Optional telemetry sink support in `GraphClientOptions`.
  - Client-side analytics metrics for cache outcome, latency, and deduped inflight requests.
  - Error analytics for fetch/refresh failures.
  - Fast-fail query payload validation with `isGraphQuery`.
  - Telemetry behavior test coverage.

- **Changed**
  - README now documents client-core telemetry signals.

- **Fixed**
  - N/A

- **Security**
  - N/A

## [0.1.0] - 2026-03-05

### Added

- Initial package scaffolding.
- Initial source implementation and baseline tests.
- CI/CD workflow baseline for GitHub Actions and npm publish path.


[0.1.0]: https://github.com/Plasius-LTD/graph-client-core/releases/tag/v0.1.0
[0.1.1]: https://github.com/Plasius-LTD/graph-client-core/releases/tag/v0.1.1
[0.1.2]: https://github.com/Plasius-LTD/graph-client-core/releases/tag/v0.1.2
[0.1.3]: https://github.com/Plasius-LTD/graph-client-core/releases/tag/v0.1.3
[0.1.4]: https://github.com/Plasius-LTD/graph-client-core/releases/tag/v0.1.4
[0.1.5]: https://github.com/Plasius-LTD/graph-client-core/releases/tag/v0.1.5
[0.1.6]: https://github.com/Plasius-LTD/graph-client-core/releases/tag/v0.1.6
[0.1.8]: https://github.com/Plasius-LTD/graph-client-core/releases/tag/v0.1.8
[0.1.9]: https://github.com/Plasius-LTD/graph-client-core/releases/tag/v0.1.9
[0.1.10]: https://github.com/Plasius-LTD/graph-client-core/releases/tag/v0.1.10
[0.1.11]: https://github.com/Plasius-LTD/graph-client-core/releases/tag/v0.1.11
[0.1.12]: https://github.com/Plasius-LTD/graph-client-core/releases/tag/v0.1.12
[0.1.13]: https://github.com/Plasius-LTD/graph-client-core/releases/tag/v0.1.13
[0.1.14]: https://github.com/Plasius-LTD/graph-client-core/releases/tag/v0.1.14
[0.1.15]: https://github.com/Plasius-LTD/graph-client-core/releases/tag/v0.1.15
[0.1.16]: https://github.com/Plasius-LTD/graph-client-core/releases/tag/v0.1.16
[0.1.17]: https://github.com/Plasius-LTD/graph-client-core/releases/tag/v0.1.17
[0.1.18]: https://github.com/Plasius-LTD/graph-client-core/releases/tag/v0.1.18
[0.1.19]: https://github.com/Plasius-LTD/graph-client-core/releases/tag/v0.1.19
[0.1.20]: https://github.com/Plasius-LTD/graph-client-core/releases/tag/v0.1.20
[0.1.21]: https://github.com/Plasius-LTD/graph-client-core/releases/tag/v0.1.21
