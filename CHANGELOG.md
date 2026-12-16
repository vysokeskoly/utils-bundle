# Changelog

<!-- There is always Unreleased section on the top. Subsections (Added, Changed, Fixed, Removed) should be added as needed. -->
## Unreleased

## 8.0.1 - 2026-12-16
- Fix `RoadRunnerMemcachedSessionHandler` throwing `Session name cannot be empty` on session destroy (logout) — `open()` no longer skips `parent::open()`, which stores the session name required by `destroy()`

## 8.0.0 - 2026-11-05
- Fix `RoadRunnerWorker` losing trusted proxies on kernel boot (re-applied per request), which made Symfony redirects downgrade to `http://`
- `RoadRunnerWorker` keeps the trusted header set configured by the kernel (`framework.trusted_headers`) instead of forcing its own
- [BC] Remove `RoadRunnerWorker::withStaticDebugResolver()` — it ran before the container resolver and could keep a `?dbg=` level for non-internal requests; use the container-based `DebugLevelResolverInterface` instead

## 7.10.0 - 2026-06-03
- Add `RoadRunnerWorker`
- Add `DebugLevelResolverInterface`
- Add `RoadRunnerMemcachedSessionHandler`

## 7.9.0 - 2026-05-19
- Add `CloudflareHelper` service
- Add `Base64` helper class
- Drop support for Symfony 5 and require ^6.3

## 7.8.0 - 2026-05-19
- Add `Instance` value object

## 7.7.0 - 2026-05-18
- Add `Environment` and `Tier` value objects

## 7.6.0 - 2024-04-30
- Ignore warning in parsing HTML

## 7.5.0 - 2023-11-29
- Fix finding html tags when there are encoded html entities
- Add and throw `FindHtmlTagExcpetion` when there is a problem while finding a html tag

## 7.4.1 - 2023-11-29
- Fix finding a similar html tag

## 7.4.0 - 2023-10-25
- Encode html entities in `HtmlHelper` to prevent parse errors

## 7.3.0 - 2023-05-23
- Support `figure` html tag in `HtmlHelper::xpathHtmlDocument` method

## 7.2.0 - 2023-05-22
- Allow to parse multi-line html for
  - `HtmlHelper::findAllImages`
  - `HtmlHelper::findAllLinks`
- Add `HtmlHelper::xpathHtmlDocument` method
  - Require `ext-dom` extension

## 7.1.0 - 2022-10-10
- Add mime-type constants to `Image`

## 7.0.0 - 2022-07-11
- Allow Symfony 6
- Drop support for Symfony 4
- Require php 8.1
  - [BC] Use php 8.1 features and types

## 6.0.0 - 2022-07-11
- Make private library public
