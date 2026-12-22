# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.3] - 2026-12-22

### Changed

- Rebuilt from upstream image `imthai/adguardhome-unbound-redis:v1.0.3`
  (AdGuard Home [v1.0.3](https://github.com/AdguardTeam/AdGuardHome/releases/tag/v1.0.3))

## [1.0.2] - 2026-12-08

### Changed

- Rebuilt from upstream image `imthai/adguardhome-unbound-redis:v1.0.2`
  (AdGuard Home [v1.0.2](https://github.com/AdguardTeam/AdGuardHome/releases/tag/v1.0.2))

## [1.0.1] - 2026-12-04

### Changed

- Rebuilt from upstream image `imthai/adguardhome-unbound-redis:v1.0.1`
  (AdGuard Home [v1.0.1](https://github.com/AdguardTeam/AdGuardHome/releases/tag/v1.0.1))

## [1.0.0] - 2026-11-20

### Changed

- Rebuilt from upstream image `imthai/adguardhome-unbound-redis:v1.0.0`
  (AdGuard Home [v1.0.0](https://github.com/AdguardTeam/AdGuardHome/releases/tag/v1.0.0))

## [0.107.80] - 2026-11-04

### Changed

- Rebuilt from upstream image `imthai/adguardhome-unbound-redis:v0.107.80`
  (AdGuard Home [v0.107.80](https://github.com/AdguardTeam/AdGuardHome/releases/tag/v0.107.80))

## [0.107.79.20261027] - 2026-10-27

### Changed

- Rebuilt from upstream image `imthai/adguardhome-unbound-redis:v0.107.79`
  (AdGuard Home [v0.107.79](https://github.com/AdguardTeam/AdGuardHome/releases/tag/v0.107.79))

## [0.107.79] - 2026-10-27

### Changed

- Rebuilt from upstream image `imthai/adguardhome-unbound-redis:v0.107.79`
  (AdGuard Home [v0.107.79](https://github.com/AdguardTeam/AdGuardHome/releases/tag/v0.107.79))

### Fixed

- Installing or updating the add-on failed with an image pull error since
  0.107.74: the automatic upstream updates bumped the version but never built
  its images. Versions 0.107.74–0.107.78 were never published; this release
  includes all of their upstream changes.
- New versions are now only offered once their images are published.

## [0.107.73] - 2026-03-25

### Added

- Initial release
- AdGuard Home with Unbound recursive DNS resolver and Redis in-memory caching
- Web UI access on port 3000 ("Open Web UI" button on the add-on page)
- S6-overlay v3 process supervision for all services
- Automatic HAOS CoreDNS coexistence (dns.bind_hosts auto-configuration)
- Config folder fully compatible with standalone Docker container for multi-server sync
- Custom AppArmor security profile
- Multi-architecture support (amd64, aarch64)
- Unbound compiled from source with hiredis/cachedb support
- Default DNS-over-TLS forwarding to Cloudflare DNS
- Pre-configured ad blocklists (AdGuard DNS filter, HaGeZi's TIF & Pro)
- DNSSEC validation enabled by default
- Redis cachedb via Unix socket for minimal latency
- Automatic upstream tracking with daily CI checks and smoke-tested builds
- Dynamic config extraction from upstream Docker image (always in sync)
- Version scheme follows upstream AdGuard Home releases
