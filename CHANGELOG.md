# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.2.3] - 2026-12-15

### Changed

- Updated yggraLib from `0.1.3` to `0.1.4`.
- The release workflow can now be triggered manually.

### Fixed

- Fixed prize indexing in the preview GUI pagination.
- Refresh GUIs in place instead of reopening them.
- Only copy serializable NBT values when reading item NBT data.

## [1.2.2] - 2026-12-10

### Changed

- Updated yggraLib from `0.1.2` to `0.1.3`.
- The release workflow now publishes stable GitHub releases instead of pre-releases.

### Fixed

- Stale items are now cleared from GUI slots that no longer contain a chest in the main menu.

## [1.2.1] - 2026-12-09

### Added

- Startup check that verifies NBT-API is installed and disables the plugin with a clear error message when it is missing.

### Changed

- Updated yggraLib from `0.1.1` to `0.1.2`.
- Configuration is now loaded before dependency checks, removing duplicate initialization during startup.
- Command registration now uses the yggraLib command constructors instead of manually assigning command executors.
- Simplified the plugin startup success message.
- Updated repository links to the lowercase `rebus` name and removed the outdated "under major revisions" note from the README.

### Removed

- Removed the unused SnakeYAML version property, as it is now provided transitively by yggraLib.

## [1.2.0] - 2026-11-26

### Added

- Prize-based reward system configured in `prizes.yml`, including prize types, chances and configurable reward data.
- Chance-based reward slot distribution in the chest preview GUI.
- Service layer (`BoxService`, `PrizeService`, `NpcService`) with interfaces, replacing the previous manager classes.
- Vault and PlayerPoints economy support through a shared `IEconomyService`; PlayerPoints is used automatically when installed.
- PostgreSQL database backend alongside MySQL and SQLite, backed by the new `IRebusDatabase` interface.
- `ChestUsage` and `Cooldown` database models.
- Optional Redis caching through yggraLib's `RedisCache`.
- NBT-API-backed `NbtAccessor` for reading and writing item NBT data.
- Entity listener that protects entities while chests are being unlocked.
- Typed configuration models for general, NPC, particle, Redis and storage settings.
- Dependabot configuration, a label-sync workflow and a rewritten release workflow.

### Changed

- Migrated the plugin to yggraLib; `Rebus` now extends `YggraPlugin` and packages moved from `io.github.tavstaldev.rebus` to `com.github.TavstalDev.rebus`.
- Refactored `MainGUI` and `PreviewGUI` to use the yggraLib menu framework.
- Refactored command handling to the yggraLib command framework, with updated permission nodes.
- Reworked chest and prize configurations and restructured the English localization.
- Updated plugin metadata: API version `1.13`; Citizens, Vault, ProtocolLib, PlayerPoints and NBT-API are now soft dependencies.
- Updated dependencies, the Gradle wrapper and the build configuration.

### Fixed

- Fixed NPC skin trait handling.

### Removed

- Removed bStats/Metrics usage.
- Removed the legacy managers, models and utilities superseded by the service layer.
- Removed `items.yml` in favor of `prizes.yml`.
- Removed the bundled Hungarian localization file.

## [1.1.1] - 2025-10-28

Initial tagged release.

### Added

- Lootbox system with configurable Daily, Default, Pandora and Choosen chests, each with costs, cooldowns, permissions, particles and sounds.
- Main menu and chest preview GUI.
- Citizens NPC integration with a custom NPC trait.
- Vault economy support.
- MySQL and SQLite storage for player cooldowns, with player-data caching and a scheduled cache cleanup task.
- Commands for opening the menu, showing help/version information, spawning and removing the NPC, giving chests, resetting player cooldowns and reloading the configuration.
- Per-player and per-chest buy cooldowns, inventory-space checks and reward item duplication protection.
- English and Hungarian localization.
- bStats metrics integration.
- GitHub Actions release workflow.

[1.2.2]: https://github.com/TavstalDev/rebus/compare/v1.2.1...v1.2.2
[1.2.3]: https://github.com/TavstalDev/rebus/compare/v1.2.2...v1.2.3
[1.2.2]: https://github.com/TavstalDev/rebus/compare/v1.2.1...v1.2.2
[1.2.1]: https://github.com/TavstalDev/rebus/compare/v1.2.0...v1.2.1
[1.2.0]: https://github.com/TavstalDev/rebus/compare/v1.1.1...v1.2.0
[1.1.1]: https://github.com/TavstalDev/rebus/releases/tag/v1.1.1
