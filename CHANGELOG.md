# Changelog

[![SemVer 2.0.0][📌semver-img]][📌semver] [![Keep-A-Changelog 1.0.0][📗keep-changelog-img]][📗keep-changelog]

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog][📗keep-changelog],
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html),
and [yes][📌major-versions-not-sacred], platform and engine support are part of the [public API][📌semver-breaking].
Please file a bug if you notice a violation of semantic versioning.

[📌semver]: https://semver.org/spec/v2.0.0.html
[📌semver-img]: https://img.shields.io/badge/semver-2.0.0-FFDD67.svg?style=flat
[📌semver-breaking]: https://github.com/semver/semver/issues/716#issuecomment-869336139
[📌major-versions-not-sacred]: https://tom.preston-werner.com/2022/05/23/major-version-numbers-are-not-sacred.html
[📗keep-changelog]: https://keepachangelog.com/en/1.0.0/
[📗keep-changelog-img]: https://img.shields.io/badge/keep--a--changelog-1.0.0-FFDD67.svg?style=flat

## [Unreleased]

### Added

- kettle-jem-template-20261206-002 - New optional `templates.include` / `templates.exclude` config keys layer durable per-project deviations over the template profile's default entries; both are re-applied on every templating run. Typical use: monorepos that lint at the root can exclude member RuboCop configs (`exclude: [.rubocop, .rubocop.yml, .rubocop_rspec.yml]`) without the profile sync restoring them.

### Changed

- [kc] kettle-jem/template: updated 81 project files since the last release:
  - code and tests (1)
  - configuration (2)
  - dependencies (40)
  - documentation (3)
  - other (16)
  - workflows (19)

- kettle-jem-template-20261203-002 - Updated `CODE_OF_CONDUCT.md` and README
  badges from Contributor Covenant 2.1 to Contributor Covenant 3.0.
- kettle-jem-template-20261203-004 - Development Gemfiles now pass
  `relative_paths: true` to `nomono` (`>= 1.1.20`) so sibling `Gemfile.lock`
  PATH remotes stay relative and checkout-independent.
- kettle-jem-template-20261203-006 - Trimmed generated `AGENTS.md` to ~4k
  characters by removing duplicate sections, a hardcoded local path, and
  IDE-specific tool names.
- kettle-jem-template-20261203-007 - Split non-Linux CI lanes (macOS and
  Windows) out of `.github/workflows/current.yml` into `.github/workflows/platforms.yml`
  (with `fail-fast: false` and `Jitujoshi71/soft-fail`) so macOS runner starvation does not turn the Current MRI badge red.
- kettle-jem-template-20261204-001 - Documented the `autoload` library-loading
  convention and the `kettle-jem`-managed `version.rb` `require_relative` exception in `AGENTS.md`.
- kettle-jem-template-20261204-002 - Gated the `AGENTS.md` `autoload` loading
  guidance on Ruby `>= 3.2` (and single-threaded CLIs), recommending eager `require_relative` (`require` on `< 1.9.2`) for multi-threaded `< 3.2` or TruffleRuby libraries.
- kettle-jem-template-20261206-001 - The modular templating Gemfile now admits `tree_sitter_language_pack` 2.x
  (default requirements `"< 3", ">= 1.16.2"`, was `"~> 1.16", ">= 1.16.2"`), so bundles resolve the TSLP 2.0 alef-generated native binding; TSLP 2.0 requires Ruby >= 3.3, so older Rubies keep resolving 1.x.
- kettle-jem-template-20261207-001 - Documented the changelog and release policy in `AGENTS.md`: user-facing changes require an `## [Unreleased]` entry in `CHANGELOG.md` in the same PR (added via `bundle exec kettle-changelog --add-unreleased-entry`, the only approved method), purely internal changes need no entry, and no release should be proposed or cut when `## [Unreleased]` is empty.
- kettle-jem-template-20261210-003 - Gated `.github/workflows/platforms.yml` pull requests (macOS and Windows) on branch names (`platforms/*`, `macos/*`, `windows/*`, `feature/release*`) or `Release ` PR titles — matching JRuby and TruffleRuby workflows — and documented the branch conventions in `CONTRIBUTING.md`.

- kettle-jem-template-20261212-003 - Update the generated Discord notifier workflow to pin sarisia/actions-status-discord v1.17.0.

### Deprecated

### Removed

- kettle-jem-template-20261203-005 - Removed retired Tidelift funding links
  and badges; `SECURITY.md` now directs vulnerability reports to GitHub Private
  Vulnerability Reporting.

### Fixed

- kettle-jem-template-20261207-002 - Direct-sibling dependency blocks in generated `Gemfile`s indent the nomono bootstrap consistently with the enclosing `if` block; previously only its first line inherited indentation and the rest rendered flush-left, producing `Layout/IndentationConsistency` and `Layout/CommentIndentation` findings.

- kettle-jem-template-20261207-003 - Generated `gemfiles/modular/templating.gemfile` aligns the TSLP requirement branch with the project layout style (indented bodies, aligned `else`/`end`, no space inside hash braces).

- kettle-jem-template-20261207-004 - Generated `gemfiles/modular/style_local.gemfile` no longer ends its `local_gem_requirements` hash with a trailing comma (`Style/TrailingCommaInHashLiteral`).

- kettle-jem-template-20261207-005 - Generated `.simplecov` uses `SimpleCov::Configuration.method_defined?(:cover)`, satisfying RuboCop's `Style/ModuleMemberExistenceCheck`.

- kettle-jem-template-20261209-001 - Materialized every Ruby-series bucket and transitive modular gemfile referenced by static modular loaders (`gemfiles/modular/x_std_libs.gemfile`, `gemfiles/modular/rspec.gemfile`, `gemfiles/modular/runtime_heads.gemfile`, etc.), preventing Dependabot `dependency_file_not_found` errors on static `eval_gemfile` scans.

- kettle-jem-template-20261210-002 - Generated env-switched direct-sibling `eval_nomono_gems` wiring into `Appraisal.root.gemfile` (guarded by `!respond_to?(:generator_only)` so Appraisal2 skips it), allowing Bundler updates on `Appraisal.root.gemfile` to resolve unreleased sibling gems when `<FAMILY>_DEV` is set.

- kettle-jem-template-20261212-001 - License links in generated `LICENSE.md` and `README.md` percent-encode spaces in license file names (e.g. `Apache%20Software%20License%202.0.md`); raw spaces made the link target an invalid URI and crashed `rake yard` via `yard-relative_markdown_links`.

- kettle-jem-template-20261212-002 - The generated gemspec packages the RBS signature at `sig/<entrypoint_require>.rbs`, the path kettle-jem writes it to; gems whose name differs from their entrypoint (e.g. `ruby-openid` -> `openid`) no longer silently drop the signature from the package.

- kettle-jem-template-20261212-004 - Refresh the appraisal-root lockfile after templating changes direct sibling wiring so release tooling can find the locked nomono bootstrap gem.

- kettle-jem-template-20261212-005 - Generated `Appraisal.root.gemfile` now declares `gem "nomono"` outside the env-gated direct-sibling block (guarded by `!respond_to?(:generator_only)` and skipped below Ruby 3.2, nomono's own floor), so Bundler keeps nomono registry-locked in `Appraisal.root.gemfile.lock` across rewrites in every env while old-Ruby compatibility lanes can still bundle; previously the first plain-env `bundle` run dropped it and release bootstrap isolation failed with `Cannot isolate Gemfile bootstrap "nomono"`.

- kettle-jem-template-20261212-006 - Generated `Appraisal.root.gemfile` loads `gemfiles/modular/templating.gemfile` under plain Bundler (`bundle check`/`install`/`update`) when `K_JEM_TEMPLATING=true` or `STRUCTUREDMERGE_DEV` is set, not only inside `generator_only`, so unreleased StructuredMerge siblings resolve outside Appraisal generation.

- kettle-jem-template-20261213-001 - `.gitignore` no longer ignores the main `Gemfile.lock`: templating removes legacy `Gemfile.lock`, `/Gemfile.lock`, and `**/Gemfile.lock` rules, because the lockfile must be committed.

- kettle-jem-template-20261213-002 - Direct-sibling Gemfile wiring now covers sibling gems checked out in a directory with a different name (for example the `ruby-openid` gem in `ruby-openid2/`), passing nomono a `subdirs:` map, so the family `*_DEV` variable resolves them locally.

### Security

## [3.0.10] - 2026-10-21

- TAG: [v3.0.10][3.0.10t]
- COVERAGE: 100.00% -- 16/16 lines in 3 files
- BRANCH COVERAGE: 0.00% -- 0/0 branches in 3 files
- 71.43% documented

### Changed

- [kc] kettle-jem/template: updated 31 project files:
  - code and tests (1)
  - dependencies (7)
  - documentation (2)
  - other (2)
  - workflows (19)

- [kc] kettle-jem/prepare: updated 11 project files:
  - configuration (1)
  - dependencies (10)

### Fixed

- license-eye workflow: make the `standard` gem license override versionless, so dependency bumps no longer break the license check with "standard | Unknown"

## [3.0.9] - 2026-10-01

- TAG: [v3.0.9][3.0.9t]
- COVERAGE: 100.00% -- 16/16 lines in 3 files
- BRANCH COVERAGE: 0.00% -- 0/0 branches in 3 files
- 71.43% documented

### Added

- kettle-jem-template-20260913-001 - Templating now also surfaces a review
  entry in `dependency_conflicts.resolve` when a direct development
  dependency doesn't support one or more of this project's declared
  `engines:` and has no template-managed modular home (e.g. `sqlite3` on
  `jruby`). Review each entry and pick a resolution per the project's own
  engine support needs.

### Changed

- Make package metadata identify the Ruby 3.2 ruleset target.

- [kc] kettle-jem/prepare: updated 14 project files:
  - dependencies (14)

- [kc] kettle-jem/template: updated 25 project files:
  - code and tests (1)
  - dependencies (4)
  - other (2)
  - workflows (18)

## [3.0.8] - 2026-09-09

- TAG: [v3.0.8][3.0.8t]
- COVERAGE: 100.00% -- 16/16 lines in 3 files
- BRANCH COVERAGE: 0.00% -- 0/0 branches in 3 files
- 71.43% documented

### Added

- kettle-jem-template-20260720-005 - README Support & Community links now
  include RubyForum.
- kettle-jem-template-20260726-001 - Projects now include YARD lint
  configuration and documentation dependencies so documentation issues fail
  before generated docs are refreshed.
- kettle-jem-template-20260727-001 - Spec harness documentation now lists the
  RSpec helpers provided by `kettle-test`.

### Changed

- kettle-jem-template-20260716-002 - Gemspecs now ship fewer repository-only
  files, reducing package noise for downstream packagers.
- kettle-jem-template-20260720-002 - Development Gemfiles now use the released
  `tree_sitter_language_pack` gem 1.13.3 or newer by default.
- kettle-jem-template-20260725-002 - Version specs now use `anonymous_loader` to
  cover `version.rb` without redefining constants, or are removed when version
  specs are not managed for the project.
- kettle-jem-template-20260728-001 - Generated Ruby workflows now use clearer
  setup-ruby-flash planning and can prepare appraisal-only jobs without
  installing the main Gemfile bundle.

- kettle-jem-template-20260801-001 - Generated README gem dashboard links now
  use ClickGems instead of BestGems.

- Require standard-rubocop-lts 2.0.11 or newer so this profile loads the shared rubocop-lts-ruby API availability checks.

- [kc] kettle-jem/prepare: updated 39 project files:
  - configuration (1)
  - dependencies (38)

- [kc] kettle-jem/template: updated 44 project files:
  - code and tests (4)
  - configuration (1)
  - dependencies (25)
  - documentation (3)
  - other (10)
  - workflows (1)

### Fixed

- kettle-jem-template-20260720-003 - StructuredMerge Git diff driver config now
  uses the installed `smorg-rb` driver command.
- kettle-jem-template-20260725-001 - Release pull request branches beginning
  with `feature/release` now run JRuby and TruffleRuby workflows.
- kettle-jem-template-20260726-002 - Generated version files now document their
  version namespace and constants, reducing warning-only YARD lint output.
- kettle-jem-template-20260726-003 - Coverage upload steps now treat Coveralls,
  QLTY, and Codecov as optional, so provider outages do not fail CI when local
  coverage thresholds still pass.
- kettle-jem-template-20260728-002 - Generated RuboCop configs now ignore the
  same `gemfiles/vendor/bundle` tree as `.gitignore`, so vendored dependency
  installs are not reported as project lint debt.
- kettle-jem-template-20260728-003 - Generated dep-heads workflows now run
  TruffleRuby jobs with current RubyGems and Bundler, avoiding setup failures
  before the test suite starts.
- kettle-jem-template-20260728-004 - Generated dep-heads workflows now use the
  setup-ruby Bundler install path for direct appraisal Gemfiles, avoiding rv
  lockfile parser failures on Git and path dependencies.
- kettle-jem-template-20260728-005 - VersionGem bootstrap now creates the
  missing canonical version spec when a project only has shim namespace version
  specs.
- kettle-jem-template-20260730-001 - Gemspec package file enumeration now runs
  relative to the gemspec directory, so release package contents stay correct
  even when the gemspec is loaded from another working directory.

- kettle-jem-template-20260801-002 - Generated RSpec helpers now normalize
  managed configuration block bindings structurally, preventing mixed block
  parameter names from producing invalid configuration after a merge.
- kettle-jem-template-20260801-003 - Generated project metadata and
  documentation now normalize configured underscore hostnames to valid
  hyphenated hostnames.
- kettle-jem-template-20260801-004 - Generated organization README logos now
  use GitHub's stable organization avatar endpoint instead of assuming a
  matching Galtzo-hosted asset exists.

- kettle-jem-template-20260802-001 - Devcontainer JSON files now merge as JSONC,
  preserving comments and trailing commas during template updates.

- Exclude optional integration hooks from default coverage scope.

- Repair README Standard Ruby references and advanced-usage navigation.

## [3.0.7] - 2026-07-03

- TAG: [v3.0.7][3.0.7t]
- COVERAGE: 55.17% -- 16/29 lines in 5 files
- BRANCH COVERAGE: 0.00% -- 0/2 branches in 5 files
- 42.86% documented

### Fixed

- Package configured license files in gem release file lists.

## [3.0.6] - 2026-06-28

- TAG: [v3.0.6][3.0.6t]
- COVERAGE: 55.17% -- 16/29 lines in 5 files
- BRANCH COVERAGE: 0.00% -- 0/2 branches in 5 files
- 42.86% documented

## [3.0.5] - 2026-06-26

- TAG: [v3.0.5][3.0.5t]
- COVERAGE: 55.17% -- 16/29 lines in 5 files
- BRANCH COVERAGE: 0.00% -- 0/2 branches in 5 files
- 42.86% documented

### Fixed

- Restored the destination `spec.files` package declaration so the built gem
  includes its `rubocop-lts/*.yml` RuboCop configuration files.

## [3.0.4] - 2026-06-25

- TAG: [v3.0.4][3.0.4t]
- COVERAGE: 55.17% -- 16/29 lines in 5 files
- BRANCH COVERAGE: 0.00% -- 0/2 branches in 5 files
- 42.86% documented

### Added

- Added support for JRuby 10.1 and TruffleRuby 34.0.

### Changed

- Retemplated project metadata and CI/development automation with `kettle-jem` v7.0.0.

### Fixed

- Restored `docs/CNAME` so the generated documentation site keeps its custom domain.
- Corrected misspelled contact metadata to use `galtzo.com`.

## [3.0.2] 2026-06-01

### Added

### Changed

- Corrected gem metadata to declare the Ruby 3.2 runtime floor that has been implicit since the last major release.
- Updated dependency floors:
  - `version_gem` to `~> 1.1`, `>= 1.1.9`.
  - `rubocop-gradual` to `~> 0.3`, `>= 0.3.6`.
  - `rubocop-md` to `~> 2.0`, `>= 2.0.4`.
  - `rubocop-rake` to `~> 0.7`, `>= 0.7.1`.
  - `rubocop-thread_safety` to `~> 0.7`, `>= 0.7.3`.
  - `standard-rubocop-lts` to `~> 2.0`, `>= 2.0.3`.
  - Release, lint, documentation, and test dependencies to their latest compatible floors.
- Updated direct dependency floors and moved `rubocop-md` to plugin loading.

### Fixed

### Removed

## [3.0.1] 2026-06-01

### Added

### Changed

- Load `rubocop-thread_safety` through RuboCop's plugin API.

### Fixed

### Removed

## [3.0.0] 2026-05-30

### Added

### Changed

- Tidelift for Reporting Security vulnerabilities
- Updated `standard-rubocop-lts` dependency to the `2.x` series.

### Fixed

### Removed

- rubocop-shopify because they boiled the ocean
  - turning cops off isn't copacetic with the goal of strict compatibility

## [2.0.7] 2023-06-13

### Changed

- Moved development dependencies out of gemspec
- rubocop to 1.52.1
- rubocop-shopify to 2.14
- standard-custom to 1.0.1
- standard-rubocop-lts to 1.0.7
- version_gem to 1.1.3

### Fixed

- rubocop/rails.yml config
  - betterlint integration
  - standard-rails integration
- bin/pry now pre-loads this library

## [2.0.6] 2023-06-05

### Added

- Dependencies
  - yard-junk
  - redcarpet
  - pry, IRB alternative
  - pry-suite
  - debase,  for IDE debugging
- Some rules should ignore specs/tests
  - Style/MethodCallWithArgsParentheses
  - Style/ClassAndModuleChildren

### Fixed

- `yard` documentation task

### Changed

- Added Include to inherit_mode: merge
- Updated dependency on standard-rubocop-lts

## [2.0.5] 2023-05-22

### Fixed

- install_tasks and Railtie loading of rake tasks

### Changed

- tasks.rake => tasks.rb

## [2.0.4] 2023-05-21

### Fixed

- Ship rake tasks in gem package

## [2.0.3] 2023-05-19

### Fixed

- Fix rake_tasks hook on Railtie

## [2.0.2] 2023-05-17 [YANKED]

### Fixed

- Copyright year
- CHANGELOG version numbers and release dates
- Ruby version rules target - `standard-rubocop-lts: config/ruby-3.2.yml`
- SECURITY documentation
- CI runs on Ruby 3.2

## [2.0.1] 2023-05-17 [YANKED]

### Added

- Initial release
  - Configs for:
    - rubocop
    - rubocop-gradual
    - rubocop-md
    - rubocop-rake
    - rubocop-shopify
    - rubocop-thread_safety
    - standard
    - standard-performance
    - standard-custom
  - And optionally, if you are using RSpec:
    - rubocop-rspec
  - And optionally, if you are building a RubyGem:
    - rubocop-packaging
  - And optionally, if you are building a Rails app:
    - betterlint
    - standard-rails
  - version_gem

[Unreleased]: https://github.com/rubocop-lts/rubocop-ruby3_2/compare/v3.0.10...HEAD
[3.0.10]: https://github.com/rubocop-lts/rubocop-ruby3_2/compare/v3.0.9...v3.0.10
[3.0.10t]: https://github.com/rubocop-lts/rubocop-ruby3_2/releases/tag/v3.0.10
[3.0.9]: https://github.com/rubocop-lts/rubocop-ruby3_2/compare/v3.0.8...v3.0.9
[3.0.9t]: https://github.com/rubocop-lts/rubocop-ruby3_2/releases/tag/v3.0.9
[3.0.8]: https://github.com/rubocop-lts/rubocop-ruby3_2/compare/v3.0.7...v3.0.8
[3.0.8t]: https://github.com/rubocop-lts/rubocop-ruby3_2/releases/tag/v3.0.8
[3.0.7]: https://github.com/rubocop-lts/rubocop-ruby3_2/compare/v3.0.6...v3.0.7
[3.0.7t]: https://github.com/rubocop-lts/rubocop-ruby3_2/releases/tag/v3.0.7
[3.0.6]: https://github.com/rubocop-lts/rubocop-ruby3_2/compare/v3.0.5...v3.0.6
[3.0.6t]: https://github.com/rubocop-lts/rubocop-ruby3_2/releases/tag/v3.0.6
[3.0.5]: https://github.com/rubocop-lts/rubocop-ruby3_2/compare/v3.0.4...v3.0.5
[3.0.5t]: https://github.com/rubocop-lts/rubocop-ruby3_2/releases/tag/v3.0.5
[3.0.4]: https://github.com/rubocop-lts/rubocop-ruby3_2/compare/v3.0.2...v3.0.4
[3.0.4t]: https://github.com/rubocop-lts/rubocop-ruby3_2/releases/tag/v3.0.4
[3.0.2]: https://gitlab.com/rubocop-lts/rubocop-ruby3_2/-/compare/v3.0.1...v3.0.2
[3.0.1]: https://gitlab.com/rubocop-lts/rubocop-ruby3_2/-/compare/v3.0.0...v3.0.1
[3.0.0]: https://gitlab.com/rubocop-lts/rubocop-ruby3_2/-/compare/v2.0.7...v3.0.0
[2.0.7]: https://gitlab.com/rubocop-lts/rubocop-ruby3_2/-/compare/v2.0.6...v2.0.7
[2.0.6]: https://gitlab.com/rubocop-lts/rubocop-ruby3_2/-/compare/v2.0.5...v2.0.6
[2.0.5]: https://gitlab.com/rubocop-lts/rubocop-ruby3_2/-/compare/v2.0.4...v2.0.5
[2.0.4]: https://gitlab.com/rubocop-lts/rubocop-ruby3_2/-/compare/v2.0.3...v2.0.4
[2.0.3]: https://gitlab.com/rubocop-lts/rubocop-ruby3_2/-/compare/v2.0.2...v2.0.3
[2.0.2]: https://gitlab.com/rubocop-lts/rubocop-ruby3_2/-/compare/v2.0.1...v2.0.2
[2.0.1]: https://github.com/rubocop-lts/rubocop-ruby3_2/compare/91d4f2ff323ce25ebe8476244d50bb786fbb78f9...v2.0.1
