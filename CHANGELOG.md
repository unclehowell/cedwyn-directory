# Changelog

## [1.1.2] - 2027-01-01

### Changed
- Purged the stale-data warning and count line from the landing (owner: ai slop); compact data as-of in footer only.
- Compact vertical spacing and card/row heights; content pushed up.
- Version/cache keys aligned to 1.1.2.

## [1.1.1] - 2026-10-24

### Improved
- Display an accessible stale-catalogue warning when `entities.json` was generated more than 72 hours ago.
- Refresh the stylesheet cache key and keep the existing category totals unchanged; they match the 307 records in the current JSON catalogue.

### Documentation
- Add `agent.md` with the rigid SOP, rollback plan and decision list for Directory work.
- Extend `README.md` with links to `agent.md`, the changelog and the PR rules.

### Validated
- All 307 entities have a source list and `last_checked` value; 40 entries do not have an `area` field, so regional precision is incomplete for those listings.
- The data set was generated 21 October 2026. This release warns about age rather than fabricating an update timestamp or modifying source details.
