# Changelog

All notable changes to **StangaNetLib.Resilience** are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]


## [2.0.0] - 2026-12-18

### Removed
- **Breaking:** drop the `net8.0` and `net9.0` target frameworks — .NET 8 and .NET 9 reached end of support on 2026-11-10. Projects on .NET 8/9 can keep using 1.0.2; the 1.x line is deprecated and receives no further updates.

### Changed
- Target `net10.0` and `net11.0`; build with .NET SDK 11. No public API changes.
- Update dependencies: `Microsoft.Extensions.Configuration.Abstractions` 8.0.0 → 10.0.16, `Microsoft.Extensions.DependencyInjection.Abstractions` 8.0.2 → 10.0.16, `Microsoft.Extensions.Options` 8.0.2 → 10.0.16, `Microsoft.Extensions.Options.ConfigurationExtensions` 8.0.0 → 10.0.16, `Microsoft.Extensions.Resilience` 8.10.0 → 10.11.1, `StangaNetLib.Core` 1.0.1 → 2.0.0.
- Update test dependencies.

## [1.0.2] - 2026-12-18

### Changed
- Update dependencies: `StangaNetLib.Core` 1.0.0 → 1.0.1.
- Update test dependencies and align repository tooling (EditorConfig, .gitattributes, .gitignore, Directory.Build.props).

## [1.0.1] - 2026-10-23

### Changed
- Add `net10.0` target framework alongside `net8.0` and `net9.0`.
- Require .NET SDK 10 (global.json) to multi-target `net8.0` / `net9.0` / `net10.0`; opt in Microsoft.Testing.Platform as the `dotnet test` runner.

## [1.0.0] - 2026-10-17

### Added
- Named resilience pipelines via `Microsoft.Extensions.Resilience` (retry, circuit breaker, timeout).
- `IResilientExecutor` / `ResilientExecutor` returning `Result` / `Result<T>` instead of throwing for expected failures.
- Typed `ResilienceErrors` and options validation (`ResilienceSettingsValidator`).
- DI registration (`AddStangaNetLibResilience`) with configuration or delegate setup.
- Dual targeting `net8.0` / `net9.0`, XML docs, symbols (`snupkg`), package icon, and MSBuild consumer metadata stamp.
- Depends on `StangaNetLib.Core` 1.0.0; Microsoft.Extensions.* pinned to 8.x for dual-targeting.
- CI via shared StangaNet reusable workflow (push / PR / manual; publish outside PRs).

[Unreleased]: https://github.com/StangaNet/StangaNetLib.Resilience/compare/v2.0.0...HEAD
[2.0.0]: https://github.com/StangaNet/StangaNetLib.Resilience/compare/v1.0.2...v2.0.0
[1.0.2]: https://github.com/StangaNet/StangaNetLib.Resilience/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/StangaNet/StangaNetLib.Resilience/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/StangaNet/StangaNetLib.Resilience/releases/tag/v1.0.0
