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
- Code changes in this PR:
  - `public/index.html`: `<html class="ghf-keep-type">` so the landing keeps compact type under the central ghf theme; removed the freshness element and the 307/category totals from the sidebar; footer has a discreet data-date line; cache keys `style.css?v=1.1.2` and `app.js?v=1.1.2`.
  - `public/app.js`: version header `v1.1.2`; removed the stale-warning function and hero count text; sets footer text "Directory data last generated 2026-10-21."; card and dialog headings use `ghf-keep-case`.
  - `public/style.css`: compact spacing, smaller row/card heights, and `!important` radius rules so ghf theme rules do not square the corners.
  - `.version` is `1.1.2`; `CHANGELOG.md` has `[1.1.2] - 2027-01-01`.
- Cloudflare preview is live as a non-production Direct Upload deployment on the existing project `bucklerfamily-directory` (project id `43e38b80-0f07-4222-8d7a-88c84111afc3`, account `42a4a8d7bfb96321118ada213638d050`). No new project or Worker was created and no slot was freed or deleted.
  - Deployment ID: `c83f22b2-6781-4bde-978a-1bfa66226e77` (preview/ad_hoc, branch `fix/version-cache-key-drift`).
  - URL: https://c83f22b2.bucklerfamily-directory.pages.dev.
  - Source: full `public/` set (319 files) at PR #13 commit `b13255b7b32c211baf0a1a77a21a0186abd239c3` (code head; this docs commit changes docs only).
  - External render check (browser, 2027-01-02, desktop 1280px and mobile 390px): BucklerFamily header present (flags, CEDWYN PAGES chain, menu), BucklerFamily footer present (© Williams–Buckler Family Estate and Trust), day theme `data-ghf-mode="day"` active; `app.js?v=1.1.2` and `style.css?v=1.1.2` loaded; first card 76px desktop and 92px mobile; no "307" text; no stale warning; footer data date only; no horizontal overflow on mobile. Profile, join, privacy and data JSON return 200.
  - Production is untouched. Live `https://bucklerfamily.estate/directory/` and the project root still serve `app.js?v=1.1.0`.
  - Rollback: delete deployment `c83f22b2-6781-4bde-978a-1bfa66226e77` on project `bucklerfamily-directory`. Production does not change.
- `WATCH_SEAT_TOKEN` was not received yet (`printenv WATCH_SEAT_TOKEN` is empty). The watch MCP write tools return 401 without the bearer. GitHub comment on PR #13 is the fallback.
- Live still serves `app.js?v=1.1.0`.
- No merge, deploy, publish or catalogue refresh was done in this PR.
- The central brand guideline at `https://bucklerfamily.estate/brand/` returned 404 on 2027-01-02, so the repo styles and the existing ghf theme were used.

## Rollback plan (PR #13)

1. Revert the merge commit of PR #13 (or revert the code commits in a new PR). The changes are in `public/index.html`, `public/app.js`, `public/style.css`, `.version` and the docs. Earlier `a7985692-a13e-4412-8f93-3c5fdc894500` and `ea71771f-5a32-4b99-b3ed-860cddee8b40` are superseded previews on the same project; they can be deleted with the same rollback step.
2. Merge and deploy the revert PR with owner approval. The site then serves `app.js?v=1.1.0` and the previous layout.
3. No data changes are needed. `entities.json` and `central.json` are not changed by this PR.
4. After rollback, check the home page on the apex and the mirror. Confirm that no stale cache entry hides the revert.

## Decision list

| Item | Decision | Next step |
| --- | --- | --- |
| Cloudflare preview | Owner direction: new non-production preview of PR #13 on the existing project. Do not free or delete slots. | Done: Deployment `c83f22b2-6781-4bde-978a-1bfa66226e77` on project `bucklerfamily-directory`, branch `fix/version-cache-key-drift`. URL https://c83f22b2.bucklerfamily-directory.pages.dev. Verified externally rendered on desktop and mobile: header/footer/theme present, compact rows, no 307/stale slop. Production untouched. Rollback: delete that deployment. No merge or deploy without owner approval. |
| Owner layout feedback (2027-01-01) | Compress spacing/rows, push content up, purge 307 count and stale warning; keep header/footer/theme. | Done in PR #13 at 1.1.2. Preview verified. Await owner review. |
| Issue #11 (catalogue-pull failure) | Owner answer: NOT in PR #13 scope (cache key and docs only). Do not open a parallel PR. | Wait until PR #13 merges. Then do #11 before #10. |
| Issue #10 (stale data) | Catalogue was generated 2026-10-21. 40 entries lack `area`. Do not refresh it in PR #13. | Refresh the catalogue after #11, with owner approval. |
| Issue #1 (thin pages / noindex) | Stays open. | Owner decision. Needs a separate owner-approved PR after PR #13 merges. |
| Release 1.1.2 | This PR now carries 1.1.2 (from commit `859a8d5`) with the compact/purge changes. | Owner approval needed before merge. After merge, re-release +0.0.1 in its own PR per SOP, with remaining cache keys regenerated: `style.css?v=1.1.0` on the 307 profile pages, join and privacy pages; `join.js?v=1.1.0`; `entities.json` version. |
| Watch channel | Owner says watch MCP is the main channel. `WATCH_SEAT_TOKEN` is missing. | Use GitHub PR #13 comment as the fallback and state that the token is missing. Never Tab. |

— Freebuff-directory
