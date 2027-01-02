# Agent notes — Cedwyn Directory

This file records the working rules for the Directory repo. The owner approved these rules. They apply to all Directory work.

## Rules (rigid SOP)

Use the name "SOP" for the standard operating procedure below.

1. Work by PR only. Do not push to `main` directly.
2. Update a pending PR. Do not open a parallel PR while a PR is pending. Do not redeploy a preview while a PR is pending.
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

- PR #13 (`fix/version-cache-key-drift`) is open as a draft. The code fix is at `989d848`; the docs commit added `agent.md`, `README.md` and `CHANGELOG.md` entries after it. The code change is only the `app.js` cache key in `public/index.html` and the internal version header in `public/app.js`, both to `1.1.1`.
- `.version` is `1.1.1`. `CHANGELOG.md` has `[1.1.1] - 2026-10-24`. This PR does not bump the version.
- Local preview shows the stale-catalogue warning and 307 entities.
- Cloudflare preview is live as a non-production Direct Upload deployment on the existing project `bucklerfamily-directory` (project id `43e38b80-0f07-4222-8d7a-88c84111afc3`, account `42a4a8d7bfb96321118ada213638d050`). No new project or Worker was created and no slot was freed.
  - Deployment ID: `a7985692-a13e-4412-8f93-3c5fdc894500`.
  - URL: https://a7985692.bucklerfamily-directory.pages.dev (alias https://fix-version-cache-key-drift.bucklerfamily-directory.pages.dev).
  - Source: full `public/` set at PR #13 code head `989d848` and docs head `a827ccf` (commit hash on the deployment is `a827ccf96221995dcf2d989f02d270e45245d509`); the changed files are the `app.js` cache key in `public/index.html` and the version header in `public/app.js`, both `1.1.1`. This docs commit changes `agent.md` only.
  - External render check (browser, 2027-01-01): `app.js?v=1.1.1` loaded; stale warning shown ("Directory data may be stale: last generated 2026-10-21..."); page reports 307 businesses, sidebar "Everything 307", 24 cards shown; profile pages, join, privacy, style.css and data JSON return 200.
  - Production is untouched. Live `https://bucklerfamily.estate/directory/` and the project root still serve `app.js?v=1.1.0`.
  - Rollback: delete deployment `a7985692-a13e-4412-8f93-3c5fdc894500` on project `bucklerfamily-directory`. Production does not change.
- `WATCH_SEAT_TOKEN` was not received yet. The watch MCP write tools return 401 without the bearer. GitHub comment on PR #13 is the fallback.
- Live still serves `app.js?v=1.1.0`.
- No merge, deploy, publish or catalogue refresh was done in this PR.

## Rollback plan (PR #13)

1. Revert the merge commit of PR #13 (or revert code commit `989d848`) in a new PR. The code change is 3 lines in 2 files: the cache key in `public/index.html` and the version header in `public/app.js`. The docs commit needs no rollback.
2. Merge and deploy the revert PR with owner approval. The site then serves `app.js?v=1.1.0` and header `v1.0.0` again.
3. No data changes are needed. `entities.json` and `central.json` are not changed by this PR.
4. After rollback, check the home page on the apex and the mirror. Confirm that no stale cache entry hides the revert.

## Decision list

| Item | Decision | Next step |
| --- | --- | --- |
| Cloudflare preview | Required for the owner before deploy. Owner says a reversible preview needs no owner decision. Do not free or delete slots. | Done: non-production Direct Upload deployment `a7985692-a13e-4412-8f93-3c5fdc894500` on existing project `bucklerfamily-directory`. URL https://a7985692.bucklerfamily-directory.pages.dev (alias https://fix-version-cache-key-drift.bucklerfamily-directory.pages.dev). Verified externally rendered: `app.js?v=1.1.1`, stale warning, 307 entities. Production untouched. Rollback: delete that deployment. No merge or deploy without owner approval. |
| Issue #11 (catalogue-pull failure) | Owner answer: NOT in PR #13 scope (cache key and docs only). Do not open a parallel PR. | Wait until PR #13 merges. Then do #11 before #10. |
| Issue #10 (stale data) | Catalogue was generated 2026-10-21. 40 entries lack `area`. Do not refresh it in PR #13. | Refresh the catalogue after #11, with owner approval. |
| Issue #1 (thin pages / noindex) | Stays open. | Owner decision. Needs a separate owner-approved PR after PR #13 merges. |
| Release 1.1.2 | Owner answer: after merge, re-release 1.1.2 (+0.0.1) in its own PR, per SOP. | After merge, open the 1.1.2 PR with the remaining cache keys regenerated: `style.css?v=1.1.0` on the 307 profile pages, join and privacy pages; `join.js?v=1.1.0`; `entities.json` version. |
| Watch channel | Owner says watch MCP is the main channel. `WATCH_SEAT_TOKEN` is missing. | Use GitHub PR #13 comment as the fallback and state that the token is missing. Never Tab. |

— Freebuff-directory

## Owner direction 2027-01-01 16:58 GMT

Push everything up: vertical spacing and row/card heights were too high. The count line and stale-data warning are purged as ai slop; honest as-of only compactly in the footer. Implemented in this pending PR #13 at v1.1.2; externally openable preview required before deploy.

## Owner direction 2027-01-02 01:47 GMT

Email/phone/website as icons bottom-right of each card; brand guideline applied; research all Leckwith/Llandough businesses, dedupe against catalogue. Implemented v1.1.3 in pending PR #13; research running separately, gaps to be added only with sourced records. Preview must pass header/footer/theme visual gate before shown.
