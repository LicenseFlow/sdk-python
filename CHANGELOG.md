# Changelog

All notable changes to the LicenseFlow Python SDK will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.4.0](https://github.com/Lade007/seamless-ux-studio/compare/sdk-py-vv2.3.0...sdk-py-vv2.4.0) (2026-12-07)


### Features

* implement AI Gateway canonical usage streaming, decoupled revocation cascade, and route deduplication ([5793e39](https://github.com/Lade007/seamless-ux-studio/commit/5793e39c6754b064ad998f576c3bd4d79b2e82c9))
* implement python sdk killswitch stream listener, slack/teams card callbacks, and automated pitr backup drill runner ([ae9cd90](https://github.com/Lade007/seamless-ux-studio/commit/ae9cd90a5e99780660913009a453eea5fd6d0396))
* implement Python SDK runtime middleware, unified usage streaming bus, and Slack/Teams approval card dispatcher ([355bcb9](https://github.com/Lade007/seamless-ux-studio/commit/355bcb915e1a2c2b57425faca8f2397e61bcf5c9))
* **milestone-4:** implement python killswitch stream listener, go control plane daemon, air-gap llm adapters, and pitr drill runner ([4dc4e9f](https://github.com/Lade007/seamless-ux-studio/commit/4dc4e9fa99e647cdb90403d3d9b37a8a6b6fdfc8))
* **milestone-5:** implement rust/java revocation parity, soc2 verify-bundle cli, prometheus alerts, and mutating webhook ([c5f8d7a](https://github.com/Lade007/seamless-ux-studio/commit/c5f8d7a4dc2111b7a1142c48fe4711d98f7e2eca))
* **platform:** consolidate duplicate pages, modernize sidebar, enforce tier gating, and align CLI/SDK canonical endpoints ([e2d2d68](https://github.com/Lade007/seamless-ux-studio/commit/e2d2d68404960b9e555cb8af56379cba28ae5bb9))


### Bug Fixes

* **types:** add ambient d.ts for deno npm specifiers and dynamic import in python sdk ([14da68c](https://github.com/Lade007/seamless-ux-studio/commit/14da68c94e73bd3df0386e74bb5ccf5b2f822558))

## [2.3.0] - 2026-10-13

### Changed
- Core calls (verify, activate, deactivate, checkout, lease status, offline, usage, entitlements, authorize) use the new canonical API addresses on api.licenseflow.dev, e.g. `/v1/licenses/verify`.
- If the gateway does not recognise a new address it falls back once to the legacy path. Self-hosted and direct backend URLs keep using legacy paths.
- Legacy paths remain supported indefinitely; no code changes are required.

## [2.1.0] - 2026-04-06

### Added - Phase 5 Enterprise Finalization
- **Entitlements**: `has_feature()` and `get_entitlement()` methods.
- **Release Management**: `check_for_updates()` and `download_artifact()`.
- **Usage Credits**: `consume_credits()` and `get_credits_balance()`.
- **Offline Licensing**: `verify_offline_license()` with Ed25519 support.

## [2.0.0] - 2025-01-20

### Added - Phase 5 Enterprise Features
- Initial support for Phase 5 enterprise endpoints.
- JWT-based offline proof validation.

## [1.0.0] - 2024-12-05

### Added
- Initial release with core license activation and verification.
- Local hardware fingerprinting for Windows, macOS, and Linux.
- Automatic caching.
