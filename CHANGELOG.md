# Changelog

All notable changes to the Hotel Points Calculator are recorded here. Versions follow semantic versioning. The data date is part of the release because a points valuation is a snapshot, not a permanent fact.

## [1.1.0] - 2026-12-18

First versioned release. The original build went live unversioned on 10 December 2026; this release adds an explicit maintenance record and a stable way for other sites to cite the tool.

### Fixed

- Duplicated word in the source note under the value chart: "our our hotel points value chart" is now "our hotel points value chart". No numbers or calculations were affected.

### Added

- `CHANGELOG.md`, linked from the calculator footer, so every future data refresh has a dated record.
- A "Cite as" line in the footer with the version, the as-of date and a direct link to the full [hotel points value chart and buying guide](https://www.loyaltytip.com/hotel/how-much-are-hotel-points-worth/).
- A version marker in the page header (`Version 1.1 · Updated December 2026`) and in the footer.

### Data

- The nine-programme chart is unchanged. Typical values remain the midpoints of LoyaltyTip's December 2026 planning bands; Radisson remains an explicitly labelled editorial estimate.

## [1.0.0] - 2026-12-10

Initial public release, retrospectively numbered here.

### Added

- Standalone static calculator covering nine hotel programmes: low / typical / high balance values, a buy-or-pass verdict, a real-award formula that subtracts mandatory fees, and an FAQ.
- December 2026 value chart built from the midpoints of LoyaltyTip's planning bands, with Radisson marked as an editorial estimate.
- GitHub Pages deployment and a README documenting the single-source table and the update procedure.
