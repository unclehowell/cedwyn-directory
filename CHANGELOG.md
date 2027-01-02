# Changelog

## [1.1.2] - 2027-01-02

### Changed
- Compact vertical spacing and row/card heights throughout; content pushed up. The landing opts out of central ghf type scaling (`ghf-keep-type`, `ghf-keep-case`) while keeping the BucklerFamily header, footer and day/night theme; card and control radii restored.
- Purged the stale-data warning banner and the 307 count line from the landing; removed category totals from the sidebar. The footer shows only a discreet data date.
- Version and cache keys aligned to 1.1.2 (`style.css?v=1.1.2`, `app.js?v=1.1.2`; `app.js` header `v1.1.2`).
- Brand guide: applied `unclehowell/cedwyn-brand` `GUIDELINE.md` v0.1.0 (as of 2027-01-01; polish PR #2 pending). Added glass tokens (`--glass`, `--glass-line`, `--glass-rim`, `--glass-blur: 16px`, `--glass-sat: 160%`) for day and night themes, card radius 16px (`--r-card`), soft two-layer shadow, and a focus ring on icon links; `prefers-reduced-transparency` fallback. Compact spacing kept.
- Contact icons on each card: email, phone and website links on the last row, bottom right. Icons show only when that contact exists. Order is email, phone, website. Each icon is an inline SVG with `aria-label` and `title`, links to `mailto:`, `tel:` or the site URL (`rel="noopener"` for websites), and has a 34px target (40px on coarse pointers). Tags and icons share the last row and do not overlap; no card content is obstructed.
- Card markup: `<li class="item"><div class="card" data-id><button class="cop">…</button><div class="last"><div class="tags">…</div><div class="ics">…</div></div></div></li>`. The results click handler ignores clicks on icon links.
- Research of Leckwith and Llandough businesses: added 35 missing entities (31 Leckwith, 4 Llandough) in `public/data/entities-additions.json`, merged at runtime by id with `data/entities.json`. `D.count` and the footer data date update to 2027-01-02. The original `entities.json` is not rewritten.
- Dedupe check against existing entities used four keys: normalized lowercase alphanumeric name match; phone match; website match; address+postcode match, only when the address contains a digit (street-only addresses excluded as false positives). Result: 0 duplicates in the 35 additions.
- New entries have `unverified: true`, `last_checked: "2027-01-02"`, an "Unverified" label, and a source list. They open in the dialog only; no "Open full page" link is shown because no profile page exists for them. No contact details were invented; missing contacts stay absent.
- Sources: OpenStreetMap Overpass (kumi mirror; nodes/ways referenced in each entity's `sources`); Food Standards Agency ratings IDs 1597994 (Canton RFC), 1707304 (Shining Stars), 2024079 (Kimi's Catering); `bpas.org`; Llandough Community Council contacts page; Google Maps place and Facebook page for A.M.T Roofing; official websites for many entries. `tools/sync_central.py` now reads both `entities.json` and `entities-additions.json`.

### Preview
- Non-production Direct Upload deployment `19ac86f3-9946-4d80-8ff8-8851a33dc3ce` on existing project `bucklerfamily-directory`, branch `fix/version-cache-key-drift`, code commit `9ca76dce07030ed8002dd92bc9e775dc0964612c`. URL https://19ac86f3.bucklerfamily-directory.pages.dev. Supersedes preview `c83f22b2-6781-4bde-978a-1bfa66226e77`.
- Externally rendered check (2027-01-02, browser, desktop 1280px and mobile 390px): BucklerFamily header (flags, CEDWYN PAGES chain, menu), BucklerFamily footer and day theme present; night theme (dark) renders dark cards, icons and header/footer; card radius 16px; no "307" count and no stale warning; footer data date "2027-01-02"; no horizontal overflow on desktop or mobile.
- Icon check in rendered page: 34px minimum target, 0 overlaps with tags, 0 cards over edge; accessible labels present (e.g. "Email Ableworld", "Call Ableworld", "Website for Ableworld"); hrefs use `mailto:`, `tel:` and `https:`. Cards without contacts show no icons.
- Added entries are searchable: "Screwfix" and "BPAS Cardiff" return results; the Screwfix dialog shows the "Unverified" label, sources, Open map and no "Open full page" link. Existing profile pages return 200 after trailing-slash redirect.
- Production untouched. Rollback: delete deployment `19ac86f3-9946-4d80-8ff8-8851a33dc3ce` on project `bucklerfamily-directory`. Production does not change.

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
