# Change Log

All notable changes to this project will be documented in this file.
This project adheres to [Semantic Versioning](http://semver.org/).

## [Unreleased]

## [1.7.1] - 2026-12-03
### Changed
- Bump rubocop minimum to 1.93, which also drops the `mcp` transitive dependency [[#84](https://github.com/ManageIQ/manageiq-style/pull/84)]

## [1.7.0] - 2026-05-20
### Changed
- Bump rubocop to minimum 1.88.2 for numerous CVEs in transitive dependency [[#82](https://github.com/ManageIQ/manageiq-style/pull/82)]
- Various style updates [[#79](https://github.com/ManageIQ/manageiq-style/pull/79)]
  - Enable `Style/CollectionMethods` with preferred methods `find: detect`
  - Enable `Style/MethodCallWithArgsParentheses`
  - Enable `Style/SpecialGlobalVars` with `use_builtin_english_names`
  - Remove disabled cops: `Style/GuardClause`, `Style/IfUnlessModifier`, `Style/NegatedIf`, `Style/NegatedIfElseCondition`, `Style/ParallelAssignment`, `Style/RescueStandardError`, `Style/SymbolArray`, `Style/WordArray`, `Layout/SpaceBeforeFirstArg`

## [1.6.1] - 2026-04-03
### Changed
- Bump rack for numerous CVEs [[#78](https://github.com/ManageIQ/manageiq-style/pull/78)]

## [1.6.0] - 2026-03-20
### Changed
- Bump rubocop to 1.85 [[#76](https://github.com/ManageIQ/manageiq-style/pull/76)]
- Bump TargetRubyVersion to 3.3 [[#76](https://github.com/ManageIQ/manageiq-style/pull/76)]
- Update .rubocop_base.yml after upgrade of rubocop [[#76](https://github.com/ManageIQ/manageiq-style/pull/76)]
- Add Ruby 3.3, 3.4, and 4.0 [[#77](https://github.com/ManageIQ/manageiq-style/pull/77)]

## [1.5.10] - 2026-02-18
### Changed
- Bump minimum version for rack to 2.2.22 for various CVEs [[#69](https://github.com/ManageIQ/manageiq-style/pull/69)], [[#74](https://github.com/ManageIQ/manageiq-style/pull/74)]
- Add more allowed methods to Style/MethodCallWithArgsParentheses [[#73](https://github.com/ManageIQ/manageiq-style/pull/73)]

## [1.5.9] - 2025-10-08
### Changed
- Bump minimum version for rack to 2.2.19 for CVE-2025-61772 [[#67](https://github.com/ManageIQ/manageiq-style/pull/67)]

## [1.5.8] - 2025-10-01
### Changed
- Bump minimum version for rack for CVE-2025-59830 [[#66](https://github.com/ManageIQ/manageiq-style/pull/66)]

## [1.5.7] - 2025-09-22
### Changed
- Bump minimum for rexml for CVE-2025-58767 [[#65](https://github.com/ManageIQ/manageiq-style/pull/65)]
- Drop require_nested and include_concern [[#63](https://github.com/ManageIQ/manageiq-style/pull/63)]

## [1.5.6] - 2025-07-03
### Changed
- Lockdown rubocop-ast to the last version before the deprecation warnings [[#62](https://github.com/ManageIQ/manageiq-style/pull/62)]
- Revert rack individual exclusion in favor of a simple minimum [[#61](https://github.com/ManageIQ/manageiq-style/pull/61)]

## [1.5.5] - 2025-03-14
### Changed
- Loosen rack dependency down to the 2.2 range, but only to safe versions [[#60](https://github.com/ManageIQ/manageiq-style/pull/60)]

## [1.5.4] - 2025-03-13
### Changed
- Enforce a minimum version for rack for CVEs [[#59](https://github.com/ManageIQ/manageiq-style/pull/59)]

## [1.5.3] - 2025-01-09
### Changed
- Bump Rexml minimum version for CVE-2024-49761 [[#57](https://github.com/ManageIQ/manageiq-style/pull/57)]

## [1.5.2] - 2024-03-29
### Changed
- Revert "Drop Ruby 2.7" [[#49](https://github.com/ManageIQ/manageiq-style/pull/49)]

## [1.5.1] - 2024-03-29
### Changed
- Change Gemspec cop rules for Gemspec/DevelopmentDependencies and Gemspec/RequiredRubyVersion [[#45](https://github.com/ManageIQ/manageiq-style/pull/45)]

## [1.5.0] - 2024-02-28
### Changed
- Change TargetRubyVersion to 3.0 [[#42](https://github.com/ManageIQ/manageiq-style/pull/42)]
- Drop Ruby 2.7 [[#43](https://github.com/ManageIQ/manageiq-style/pull/43)]

## [1.4.0] - 2023-11-22
### Added
- Ensure .haml-lint.yml and .yamllint files [[#39](https://github.com/ManageIQ/manageiq-style/pull/39)]
- Add lookup for existing rubocop channels [[#39](https://github.com/ManageIQ/manageiq-style/pull/39)]

### Changed
- Bump to rubocop 1.56.3 channel [[#39](https://github.com/ManageIQ/manageiq-style/pull/39)]
- Bump to Ruby 2.7 [[#37](https://github.com/ManageIQ/manageiq-style/pull/37)]

## [1.3.3] - 2022-10-20
## [1.3.2] - 2022-06-21
## [1.3.1] - 2021-06-17
## [1.3.0] - 2021-04-27
## [1.2.0] - 2021-01-27
## [1.1.3] - 2021-01-05
## [1.1.2] - 2020-12-17
## [1.1.1] - 2020-11-10
## [1.0.1] - 2020-08-26
## [1.0.1] - 2020-06-19
## [1.0.0] - 2020-05-19

[Unreleased]: https://github.com/ManageIQ/manageiq-style/compare/v1.7.1...HEAD
[1.7.1]: https://github.com/ManageIQ/manageiq-style/compare/v1.7.0...v1.7.1
[1.7.0]: https://github.com/ManageIQ/manageiq-style/compare/v1.6.1...v1.7.0
[1.6.1]: https://github.com/ManageIQ/manageiq-style/compare/v1.6.0...v1.6.1
[1.6.0]: https://github.com/ManageIQ/manageiq-style/compare/v1.5.10...v1.6.0
[1.5.10]: https://github.com/ManageIQ/manageiq-style/compare/v1.5.9...v1.5.10
[1.5.9]: https://github.com/ManageIQ/manageiq-style/compare/v1.5.8...v1.5.9
[1.5.8]: https://github.com/ManageIQ/manageiq-style/compare/v1.5.7...v1.5.8
[1.5.7]: https://github.com/ManageIQ/manageiq-style/compare/v1.5.6...v1.5.7
[1.5.6]: https://github.com/ManageIQ/manageiq-style/compare/v1.5.5...v1.5.6
[1.5.5]: https://github.com/ManageIQ/manageiq-style/compare/v1.5.4...v1.5.5
[1.5.4]: https://github.com/ManageIQ/manageiq-style/compare/v1.5.3...v1.5.4
[1.5.3]: https://github.com/ManageIQ/manageiq-style/compare/v1.5.2...v1.5.3
[1.5.2]: https://github.com/ManageIQ/manageiq-style/compare/v1.5.1...v1.5.2
[1.5.1]: https://github.com/ManageIQ/manageiq-style/compare/v1.5.0...v1.5.1
[1.5.0]: https://github.com/ManageIQ/manageiq-style/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/ManageIQ/manageiq-style/compare/v1.3.3...v1.4.0
[1.3.3]: https://github.com/ManageIQ/manageiq-style/compare/v1.3.2...v1.3.3
[1.3.2]: https://github.com/ManageIQ/manageiq-style/compare/v1.3.1...v1.3.2
[1.3.1]: https://github.com/ManageIQ/manageiq-style/compare/v1.3.0...v1.3.1
[1.3.0]: https://github.com/ManageIQ/manageiq-style/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/ManageIQ/manageiq-style/compare/v1.1.3...v1.2.0
[1.1.3]: https://github.com/ManageIQ/manageiq-style/compare/v1.1.2...v1.1.3
[1.1.2]: https://github.com/ManageIQ/manageiq-style/compare/v1.1.1...v1.1.2
[1.1.1]: https://github.com/ManageIQ/manageiq-style/compare/v1.0.1...v1.1.1
[1.0.1]: https://github.com/ManageIQ/manageiq-style/compare/v1.0.1...v1.0.1
[1.0.1]: https://github.com/ManageIQ/manageiq-style/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/ManageIQ/manageiq-style/tree/v1.0.0
