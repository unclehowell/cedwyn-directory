# Changelog

## [1.1.2] - 2027-01-01

### Changed
- Compact vertical spacing and row/card heights throughout; content pushed up. The landing opts out of central ghf type scaling (`ghf-keep-type`, `ghf-keep-case`) while keeping the BucklerFamily header, footer and day/night theme; card and control radii restored.
- Purged the stale-data warning banner and the 307 count line from the landing; removed category totals from the sidebar. The footer shows only a discreet data date ("Directory data last generated 2026-10-21.").
- Version and cache keys aligned to 1.1.2 (`style.css?v=1.1.2`, `app.js?v=1.1.2`; `app.js` header `v1.1.2`).

### Preview
- Non-production Direct Upload deployment `c83f22b2-6781-4bde-978a-1bfa66226e77` on existing project `bucklerfamily-directory`, branch `fix/version-cache-key-drift`, code commit `b13255b7b32c211baf0a1a77a21a0186abd239c3`. URL https://c83f22b2.bucklerfamily-directory.pages.dev.
- Externally rendered check (desktop 1280px and mobile 390px): BucklerFamily header (flags, CEDWYN PAGES chain, menu), BucklerFamily footer (© Williams–Buckler Family Estate and Trust) and day theme present; compact rows (first card 76px desktop, 92px mobile); no "307" count and no stale warning; footer data date only; no horizontal overflow on mobile. Production untouched.
- Rollback: delete deployment `c83f22b2-6781-4bde-978a-1bfa66226e77` on project `bucklerfamily-directory`. Production does not change.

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
