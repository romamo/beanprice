# Changelog

## Unreleased

### Changed
- Python 3.10 or newer is required. Python 3.9 is past its end of life, and
  urllib3, requests and curl_cffi have no patched release for it

---

## [2.1.4] - 2026-12-27

### Fixed
- A price quoted in a minor unit is converted to the major currency the ledger
  asks for: `price: "GBP:yahoo/VOD.L"` records 1.27 GBP for Yahoo's 127 pence,
  where it recorded 127 GBP. This covers `GBp`/`GBX`, `ZAc`/`ZAC` and `ILA`, on
  Yahoo and FT, which now report the currency they quote in. `GBX:` still
  records pence
- `--update-fill-gaps` no longer refetches past dates a source has no price for.
  `is_price_cache_skip` keyed the cache by the source module while fetches key it
  by the Source instance, so it never matched; both now use the module name
- A date at least 7 days old is settled: its cache entries never expire, and a
  fetch error on it, repeated on 2 separate days, is cached as a skip. A single
  error is still never cached as a skip (#4)

### Security
- The lock file moves to patched releases of certifi, urllib3, requests, curl_cffi,
  idna, pytest and Pygments; the published package does not pin them

---

## [2.1.1] - 2026-03-31

### Fixed
- Merge all source files into a single in-memory ledger before generating price
  jobs, so commodity directives and existing price history is visible across
  files; eliminates duplicate jobs and missed cross-file declarations for both
  the `--update` and plain-file paths.

### Added
- Added Financial Times price source
- Added Yahoo Finance index support
- Added `--update-fill-gaps` to backfill missing price history
- Added streaming output so fetched prices are written immediately
- Added documentation for streaming output and backfill workflow
- Added cache-skip handling to avoid re-fetching no-value or clobbered prices
- Added Yahoo SSL retry with exponential backoff

### Changed
- Improved cache handling for missing prices
- Switched from collect-all-then-print to per-entry output flushing for crash safety
- Improved clobbered-entry handling in the main flow
- Added defensive handling for missing commodity directives in the inactive path
- Added debug logging in the lifetime trimming pipeline
