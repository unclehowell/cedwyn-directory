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

## Current state (PR #13)

- PR #13 (`fix/version-cache-key-drift`) is open as a draft. The code fix is at `989d848`; the docs commit added `agent.md`, `README.md` and `CHANGELOG.md` entries after it. The code change is only the `app.js` cache key in `public/index.html` and the internal version header in `public/app.js`, both to `1.1.1`.
- `.version` is `1.1.1`. `CHANGELOG.md` has `[1.1.1] - 2026-10-24`. This PR does not bump the version.
- Local preview shows the stale-catalogue warning and 307 entities. There is no Cloudflare preview or check run for this head yet. Live still serves `app.js?v=1.1.0`.
- No merge, deploy, publish or catalogue refresh was done in this PR.

## Rollback plan (PR #13)

1. Revert the merge commit of PR #13 (or revert code commit `989d848`) in a new PR. The code change is 3 lines in 2 files: the cache key in `public/index.html` and the version header in `public/app.js`. The docs commit needs no rollback.
2. Merge and deploy the revert PR with owner approval. The site then serves `app.js?v=1.1.0` and header `v1.0.0` again.
3. No data changes are needed. `entities.json` and `central.json` are not changed by this PR.
4. After rollback, check the home page on the apex and the mirror. Confirm that no stale cache entry hides the revert.

## Decision list

| Item | Decision | Next step |
| --- | --- | --- |
| Cloudflare preview | Required for the owner before a deploy. | Get a Cloudflare preview or deployed staging check for PR #13. Do not deploy first. |
| Issue #11 (catalogue-pull failure) | Do not open a separate PR while PR #13 is pending. Fold the capture-failure fix into PR #13 only if it is in scope. | Wait for the owner if it is not in scope. Then do #11 before #10. |
| Issue #10 (stale data) | Catalogue was generated 2026-10-21. 40 entries lack `area`. Do not refresh it in PR #13. | Refresh the catalogue after #11, with owner approval. |
| Issue #1 (thin pages / noindex) | Stays open. | Needs a separate owner-approved PR after PR #13 is merged. |
| Release 1.1.2 | Only with owner approval. | After merge, release per SOP (+0.0.1). Regenerate the remaining cache keys (`style.css?v=1.1.0` on 307 profile pages, join and privacy pages; `join.js?v=1.1.0`; `entities.json` version) before merge of that release. |

— Sion's Tab agent
