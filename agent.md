# Agent notes — Cedwyn Directory

This file records the working rules for the Directory repo. The owner approved these rules. They apply to all Directory work.

## Rules (rigid SOP)

Use the name "SOP" for the standard operating procedure below.

1. Work by PR only. Do not push to `main` directly.
2. Update a pending PR. Do not open a parallel PR while a PR is pending. Do not redeploy a preview while a PR is pending, except when the owner asks for a new preview of that same PR.
3. Show a Cloudflare preview to the owner before any deploy.
4. Change `CHANGELOG.md`, `README.md` and `agent.md` in the same PR as the code or data change.
5. Merge only after the owner approves.
6. After merge, re-release and bump the version by +0.0.1. A release as `1.1.2` needs owner approval.
7. Auto-merge only after 4 hours with no owner activity. Any owner activity resets the 4-hour timer.
8. Each PR must include a rollback plan.
9. Bypass a rule only with express owner approval.
10. Do not merge, deploy, publish, send email, pay or change an account without owner approval.

Keep the language short and simple (ASD-STE100). Say "suspected", not "alleged". Keep Parcel A and Parcel B distinct. Use "catalogue" and "Kissed Frogs" as the owner does. Do not change gauges or bars. Never share a URL until the apex and the mirror render it. Never use Proton. Never press Tab.

Muse Chats API is not published yet. Adopt the API and WebMCP manifest when they are published.

## Channel

The owner says `watch.bucklerfamily.estate/mcp` is the main channel for Directory work. Use it first. The seat token is `WATCH_SEAT_TOKEN` and comes privately from hive/FAO. Use GitHub issues and comments as the fallback. The hive is the second fallback. Do not use Tab.

## Current state (PR #13)

- PR #13 (`fix/version-cache-key-drift`) is open as a draft. Version is `1.1.2`.
- Owner direction (2027-01-01): compress vertical spacing and row heights, push content up, and purge the 307 count and stale-warning presentation. Keep the BucklerFamily header, footer and theme. Keep the data date only as a discreet footer line.
- Owner direction (2027-01-02, same PR only): add email, phone and website icons to each card last row bottom right (only when that contact exists, accessible labels, `mailto:`/`tel:`/`https` links, touch targets, no obstruction); follow central brand guideline; research Leckwith and Llandough businesses, add missing ones with sources, dedupe-check and mark unverified honestly.
- Code and data changes in this PR:
  - `public/index.html`: `<html class="ghf-keep-type">` so the landing keeps compact type under the central ghf theme; removed the freshness element and the 307/category totals from the sidebar; footer has a discreet data-date line; cache keys `style.css?v=1.1.2` and `app.js?v=1.1.2`.
  - `public/app.js`: version header `v1.1.2`; removed the stale-warning function and hero count text; card markup has `.cop` and `.last` rows with `.tags` and `.ics`; inline SVG icons for email, phone and website only when the contact exists, in that order, with `aria-label`, `title`, `mailto:`/`tel:`/`https` links and `rel="noopener"` on websites; results click handler ignores `a` clicks; fetches `entities.json` and `entities-additions.json` and merges by id (sets `D.count` and `D.generated` to 2027-01-02); unverified entries open in the dialog only (no "Open full page" link); footer text "Directory data last generated 2027-01-02."; card and dialog headings use `ghf-keep-case`.
  - `public/style.css`: compact spacing, smaller row/card heights, and `!important` radius rules so ghf theme rules do not square the corners; brand guideline v0.1.0 glass tokens (`--glass`, `--glass-line`, `--glass-rim`, `--glass-blur: 16px`, `--glass-sat: 160%`) for day and night themes; card radius 16px (`--r-card`); soft two-layer shadow; `.last` flex row with `.tags` and `.ics`; `.ic` 34px target (40px on coarse pointers), focus ring, glass background, `prefers-reduced-transparency` fallback; ghf-shell radius overrides include `.ic`.
  - `public/data/entities-additions.json`: 35 new entities (31 Leckwith, 4 Llandough), each `unverified: true`, `last_checked: "2027-01-02"`, label "Unverified", source list. No invented contact details. Original `entities.json` unchanged (160KB).
  - `tools/sync_central.py`: reads both `entities.json` and `entities-additions.json`.
  - `.version` is `1.1.2`; `CHANGELOG.md` has `[1.1.2] - 2027-01-02`.
- Brand guideline: `unclehowell/cedwyn-brand` `GUIDELINE.md` v0.1.0 as of 2027-01-01 (polish PR #2 pending). `/brand/` returned 404 on 2027-01-02, so the source repo was used. Glass tokens, 16–24px radii, restrained labels applied.
- Dedupe method for the 35 additions: normalized lowercase alphanumeric name match; phone match; website match; address+postcode match only when the address contains a digit (street-only addresses excluded as false positives). Result: 0 duplicates.
- Sources for the additions: OpenStreetMap Overpass (kumi mirror; nodes/ways listed in each entity's `sources`), Food Standards Agency ratings IDs 1597994, 1707304 and 2024079, `bpas.org`, Llandough Community Council contacts page, Google Maps place and Facebook page for A.M.T Roofing, and official websites for many entries. HTTP checks: 200 for many; 403 bot-block for some (buyandgocars, selcobw, sytner, burdens); 404 URLs were omitted from the data.
- Cloudflare preview is live as a non-production Direct Upload deployment on the existing project `bucklerfamily-directory` (project id `43e38b80-0f07-4222-8d7a-88c84111afc3`, account `42a4a8d7bfb96321118ada213638d050`). No new project or Worker was created and no slot was freed or deleted.
  - Deployment ID: `19ac86f3-9946-4d80-8ff8-8851a33dc3ce` (preview/ad_hoc, branch `fix/version-cache-key-drift`).
  - URL: https://19ac86f3.bucklerfamily-directory.pages.dev.
  - Source: full `public/` set (320 files) at PR #13 code commit `9ca76dce07030ed8002dd92bc9e775dc0964612c` (this docs commit changes docs only). Supersedes preview `c83f22b2-6781-4bde-978a-1bfa66226e77`.
  - External render check (browser, 2027-01-02, desktop 1280px and mobile 390px): BucklerFamily header present (flags, CEDWYN PAGES chain, menu), BucklerFamily footer present, day theme active and night theme (dark) renders dark cards/icons/header/footer; card radius 16px; icon targets 34px minimum, 0 overlaps with tags and 0 overflow; labels present ("Email Ableworld", "Call Ableworld", "Website for Ableworld"); hrefs `mailto:`, `tel:`, `https:`; cards without contacts show no icons; no "307" text and no stale warning; footer data date "2027-01-02"; no horizontal overflow on desktop or mobile. Added entries are searchable ("Screwfix", "BPAS Cardiff"); Screwfix dialog shows "Unverified", sources, Open map, and no "Open full page" link. Existing profile pages return 200 after trailing-slash redirect. `app.js?v=1.1.2` and `style.css?v=1.1.2` loaded.
  - Production is untouched. Live `https://bucklerfamily.estate/directory/` and the project root still serve `app.js?v=1.1.0`.
  - Rollback: delete deployment `19ac86f3-9946-4d80-8ff8-8851a33dc3ce` on project `bucklerfamily-directory`. Production does not change.
- `WATCH_SEAT_TOKEN` was not received yet (`printenv WATCH_SEAT_TOKEN` is empty). The watch MCP write tools return 401 without the bearer. GitHub comment on PR #13 is the fallback.
- Live still serves `app.js?v=1.1.0`.
- No merge, deploy, publish or catalogue refresh was done in this PR.
- The central brand guideline at `https://bucklerfamily.estate/brand/` returned 404 on 2027-01-02, so the repo `unclehowell/cedwyn-brand` was used (v0.1.0 as of 2027-01-01).

## Rollback plan (PR #13)

1. Revert the merge commit of PR #13 (or revert the code commits in a new PR). The changes are in `public/index.html`, `public/app.js`, `public/style.css`, `public/data/entities-additions.json`, `tools/sync_central.py`, `.version` and the docs. Earlier `a7985692-a13e-4412-8f93-3c5fdc894500`, `ea71771f-5a32-4b99-b3ed-860cddee8b40` and `c83f22b2-6781-4bde-978a-1bfa66226e77` are superseded previews on the same project; they can be deleted with the same rollback step.
2. Merge and deploy the revert PR with owner approval. The site then serves `app.js?v=1.1.0` and the previous layout.
3. No data repair is needed. `entities.json` and `central.json` are unchanged by this PR; `entities-additions.json` is a new file that the old `app.js` does not fetch.
4. After rollback, check the home page on the apex and the mirror. Confirm that no stale cache entry hides the revert.

## Decision list

| Item | Decision | Next step |
| --- | --- | --- |
| Cloudflare preview | Owner direction: new non-production preview of PR #13 on the existing project. Do not free or delete slots. | Done: Deployment `19ac86f3-9946-4d80-8ff8-8851a33dc3ce` on project `bucklerfamily-directory`, branch `fix/version-cache-key-drift`. URL https://19ac86f3.bucklerfamily-directory.pages.dev. Verified externally rendered on desktop and mobile: header/footer/theme (day and night) present, glass card styling, contact icons, compact rows, no 307/stale slop, added entries searchable. Production untouched. Rollback: delete that deployment. No merge or deploy without owner approval. |
| Contact icons (2027-01-02) | Email, phone and website icons on last row bottom right, only when the contact exists; accessible labels, `mailto:`/`tel:`/`https`, 34px (40px coarse) targets, no overlap. | Done in PR #13 at 1.1.2. Verified in rendered desktop and mobile page. |
| Leckwith and Llandough additions (2027-01-02) | Research all businesses, add missing ones with sources, dedupe-check, mark unverified. | Done: 35 additions (31 Leckwith, 4 Llandough) in `public/data/entities-additions.json`, 0 duplicates, all marked unverified, dialog-only (no profile page/404 link). Await owner review. |
| Brand guideline | Central `unclehowell/cedwyn-brand` v0.1.0 as of 2027-01-01 (polish PR #2 pending). | Glass tokens and radii applied. Re-check when polish PR #2 lands. |
| Owner layout feedback (2027-01-01) | Compress spacing/rows, push content up, purge 307 count and stale warning; keep header/footer/theme. | Done in PR #13 at 1.1.2. Preview verified. Await owner review. |
| Issue #11 (catalogue-pull failure) | Owner answer: NOT in PR #13 scope (cache key and docs only). Do not open a parallel PR. | Wait until PR #13 merges. Then do #11 before #10. |
| Issue #10 (stale data) | Catalogue was generated 2026-10-21. 40 entries lack `area`. Do not refresh it in PR #13. | Refresh the catalogue after #11, with owner approval. |
| Issue #1 (thin pages / noindex) | Stays open. | Owner decision. Needs a separate owner-approved PR after PR #13 merges. |
| Release 1.1.2 | This PR now carries 1.1.2 with compact/purge changes, contact icons, brand tokens and 35 additions. | Owner approval needed before merge. After merge, re-release +0.0.1 in its own PR per SOP, with remaining cache keys regenerated: `style.css?v=1.1.0` on the 307 profile pages, join and privacy pages; `join.js?v=1.1.0`; `entities.json` version. |
| Watch channel | Owner says watch MCP is the main channel. `WATCH_SEAT_TOKEN` is missing. | Use GitHub PR #13 comment as the fallback and state that the token is missing. Never Tab. |

— Freebuff-directory
