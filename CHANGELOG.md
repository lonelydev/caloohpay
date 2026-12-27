# Changelog

All notable changes to CalOohPay will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [3.0.0] - 2026-12-27

Major release because it requires Node.js 26. The calculation logic, exports and CLI flags are unchanged.

### Changed

- **BREAKING:** Node.js 26 or later is now required. `package.json` declares `"engines": { "node": ">=26" }`, so npm warns when installing on older versions. CI tests only on Node 26 (the current LTS).
- `InputValidator.validateScheduleIds` now attaches the original validation error as `cause` when it rethrows. The error message is unchanged.

### Security

- Production dependencies have no known vulnerabilities (`npm audit --omit=dev`). No runtime dependency changed in this release.
- Development-only dependencies were updated (ESLint 10, `eslint-plugin-security` 4, `@commitlint/config-conventional` 21, `@types/node` 26, `cross-spawn` 7.1.2 and others) to clear advisories. None of them are part of the published package.

### Internal

- The publish workflow stages with `npm stage publish --ignore-scripts`, so tests run once and the build that was checked is the build that is staged.
- GitHub Actions use `actions/setup-node` v7, and every workflow runs on the current Node LTS.
- Removed unused ESLint plugins (`eslint-plugin-import`, `eslint-import-resolver-typescript`, `eslint-plugin-simple-import-sort`, `eslint-plugin-unused-imports`).
- Added troubleshooting for a test failing during a release to `PUBLISHING.md` and the `publish-release` skill.

## [2.1.1] - 2026-10-10

Maintenance release. The calculation logic and public API are unchanged.

### Changed

- Updated the runtime dependency `dotenv` from `^16.4.5` to `^18.0.6`.
- The CLI now loads `.env` quietly (`dotenv.config({ quiet: true })`). `dotenv` 17 and later print an `injected env (N) from .env` line to stderr on every run by default; this keeps CLI output exactly as it was in 2.1.0. `.env` loading itself is unchanged.
- The npm package no longer includes AI-agent tooling files (`.claude/`, `AGENTS.md`, `CLAUDE.md`, `.env.example`).

### Security

- Production dependencies have no known vulnerabilities (`npm audit --omit=dev`).
- Development-only dependencies were updated (Jest 30, `@commitlint/cli` 21, TypeDoc and others) to clear advisories. None of them are part of the published package.

### Internal

- CI now gates pull requests on production-dependency audit results, runs once per pull request, and a weekly full audit was added.
- Added `AGENTS.md`, project skills and Dependabot grouped updates for contributors and AI coding agents.

## [2.1.0] - 2025-11-21

### 🌐 Browser Compatibility & Modular Architecture

This release restructures CalOohPay to work in both Node.js and browser environments, making it perfect for web applications built with Next.js, React, Vue, or vanilla JavaScript.

### Added

- **Browser-Compatible Core Module** (`caloohpay/core`)
  - Pure calculation engine with zero Node.js dependencies
  - Works in any JavaScript environment (browsers, Node.js, Deno, etc.)
  - Exports: `OnCallPaymentsCalculator`, `OnCallUser`, `OnCallPeriod`, `DEFAULT_RATES`, constants, and utilities
  - Perfect for React, Next.js, Vue, Angular, and other web frameworks

- **Node.js-Specific Module** (`caloohpay/node`)
  - File system-based configuration loading (`ConfigLoader`)
  - CSV file writing (`CsvWriter`)
  - PagerDuty API integration (`calOohPay`)
  - All CLI helpers and Node.js utilities

- **Package Exports Field**
  - Modern package.json exports for better module resolution
  - Three import paths: `caloohpay` (all), `caloohpay/core` (browser), `caloohpay/node` (Node.js)
  - TypeScript type definitions for all export paths

### Changed

- **Main Index (`caloohpay`)**: Now re-exports from `caloohpay/node` for backward compatibility
- **Package Description**: Updated to reflect browser compatibility
- **Keywords**: Added `browser`, `nextjs`, `react`, `web` for better discoverability

### Documentation

- Updated package.json with comprehensive examples
- Added browser usage examples in all export modules
- Enhanced JSDoc comments with environment-specific guidance

### Migration Guide for Existing Users

No breaking changes! Existing code continues to work:

```typescript
// ✅ Still works (backward compatible)
import { ConfigLoader, OnCallPaymentsCalculator } from 'caloohpay';
```

New users can choose the appropriate module:

```typescript
// 🌐 Browser/Web (new in v2.1.0)
import { OnCallPaymentsCalculator, DEFAULT_RATES } from 'caloohpay/core';

// 🖥️ Node.js (explicit)
import { ConfigLoader, CsvWriter } from 'caloohpay/node';
```

### Technical Details

- Separated browser-compatible code from Node.js-specific dependencies
- Core module has no dependencies on `fs`, `path`, `process`, `@pagerduty/pdjs`, `yargs`, or `dotenv`
- All type definitions properly exported for TypeScript users
- Maintains full backward compatibility with v2.0.x

---

## [2.0.0] - 2025-10-25

### 🚀 Major Features

#### Full Timezone Support for Distributed Teams

This release brings comprehensive timezone handling to CalOohPay, making it perfect for distributed teams working across multiple timezones.

**Key Highlights:**

- Automatic timezone detection from PagerDuty schedules
- Optional timezone override via CLI
- Accurate OOH calculations respecting schedule timezones
- Daylight saving time handling
- Support for all IANA timezone identifiers

### Breaking Changes

⚠️ **Important**: This is a major version with breaking changes

- **--timeZoneId behaviour changed**: Previously defaulted to local timezone, now optional and overrides schedule timezone from PagerDuty API
- **Default timezone source**: Now uses timezone from PagerDuty schedule instead of local system timezone
- **OnCallPeriod constructor**: Now requires timezone parameter (defaults to 'UTC' if not provided)

#### Migration Guide

If you were relying on the old behaviour where calculations used your local timezone:

**Before (v1.0.0):**

```bash
caloohpay -r "SCHEDULE_ID"  # Used local timezone
```

**After (v2.0.0):**

```bash
# Uses schedule's timezone from PagerDuty (recommended)
caloohpay -r "SCHEDULE_ID"

# Or explicitly set to your local timezone if needed
caloohpay -r "SCHEDULE_ID" -t "Europe/London"
```

### Added

- Time zone field in PagerdutySchedule interface to capture timezone from API
- Luxon DateTime integration throughout codebase for timezone-aware operations
- New `timeZone` property in OnCallPeriod class
- 7 new timezone-specific tests in TimezoneHandling.test.ts
- Console output now displays active timezone
- Warning message when CLI timezone overrides schedule timezone
- Comprehensive timezone documentation in README

### Changed

- CommandLineOptions.timeZoneId is now optional
- OnCallPeriod constructor signature: added timezone parameter
- DateUtilities functions now use Luxon instead of native Date
- All date/time calculations are now timezone-aware
- CLI examples updated to reflect new timezone behaviour

### Fixed

- OOH calculations now respect schedule timezone for distributed teams
- Accurate day/night classification across timezones
- Proper handling of timezone offsets and DST transitions

### Tests

- Total test count: 27 (up from 20)
- New timezone handling tests: 7
- All tests passing with timezone support
- Added tests for: Europe/London, America/New_York, Asia/Tokyo, UTC, DST transitions

---

## [1.0.0] - 2025-10-25

### 🎉 Initial Stable Release

First stable release of CalOohPay with core functionality for single-timezone teams.

### Features

- **Schedule Fetching**: Retrieve on-call schedules from PagerDuty API
- **Multi-Schedule Support**: Process multiple schedules simultaneously
- **Date Range Flexibility**: Custom or automatic date ranges (defaults to previous month)
- **Payment Calculation**: Separate rates for weekdays (£50) and weekends (£75)
- **Auditable Output**: User names, total compensation, and day breakdowns
- **API Key Override**: Use `--key` option to override environment variable API token
- **Environment Configuration**: Store API token in .env file

### CLI Options

- `--rota-ids` / `-r`: PagerDuty schedule ID(s), comma-separated (required)
- `--since` / `-s`: Start date in YYYY-MM-DD format
- `--until` / `-u`: End date in YYYY-MM-DD format
- `--timeZoneId` / `-t`: Timezone ID (defaults to local timezone in v1.0.0)
- `--key` / `-k`: API token override
- `--output-file` / `-o`: Output file path
- `--help` / `-h`: Show help

### Technical Details

- **Language**: TypeScript
- **Runtime**: Node.js v14+
- **Testing**: Jest with 20 comprehensive tests
- **Date Handling**: Native JavaScript Date objects
- **CLI Framework**: Yargs

### Known Limitations

- Uses local system timezone for all calculations
- Not suitable for distributed teams across multiple timezones
- Single compensation rate structure (not configurable)

---

## Release Notes

### Choosing the Right Version

#### Use v1.0.0 if

- ✅ Your team works in a single timezone
- ✅ You want stable, tested behaviour
- ✅ You don't need PagerDuty schedule timezone integration
- ✅ You prefer simpler timezone handling

#### Use v2.0.0 if

- ✅ Your team is distributed across multiple timezones
- ✅ You want accurate OOH calculations per schedule timezone
- ✅ You need PagerDuty timezone integration
- ✅ You handle daylight saving time transitions
- ✅ You want the latest features and improvements

### Installation

#### Installing Specific Version

```bash
# Clone the repository
git clone https://github.com/lonelydev/caloohpay.git
cd caloohpay

# For v1.0.0 (stable, single-timezone)
git checkout v1.0.0
npm install
npm run build
npm link

# For v2.0.0 (latest, multi-timezone)
git checkout v2.0.0
npm install
npm run build
npm link
```

### Upgrading from v1.0.0 to v2.0.0

1. **Backup your current setup** (optional but recommended)
2. **Review the breaking changes** section above
3. **Update your scripts** if you relied on local timezone behaviour
4. **Test with a single schedule** before processing multiple schedules
5. **Verify output** matches expected timezone behaviour

### Support

If you encounter issues with either version:

- Check the version-specific documentation in the README
- Review the [troubleshooting guide](README.md#-troubleshooting)
- Create an issue on [GitHub](https://github.com/lonelydev/caloohpay/issues)

### Future Releases

See the [Development Roadmap](README.md#-development-roadmap) for planned features.

[Unreleased]: https://github.com/lonelydev/caloohpay/compare/v3.0.0...HEAD
[3.0.0]: https://github.com/lonelydev/caloohpay/compare/v2.1.1...v3.0.0
[2.1.1]: https://github.com/lonelydev/caloohpay/compare/v2.1.0...v2.1.1
[2.0.0]: https://github.com/lonelydev/caloohpay/compare/v1.0.0...v2.0.0
[1.0.0]: https://github.com/lonelydev/caloohpay/releases/tag/v1.0.0
