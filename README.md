# cedwyn-directory
Cedwyn Directory webapp (split from unclehowell/cedwyn directory). Static site in `public/`; join API on `/api/*`.

- [agent.md](agent.md): rigid SOP for Directory work, PR rules, current state, rollback plan and decision list.
- [CHANGELOG.md](CHANGELOG.md): release notes.
- [APP-README.md](APP-README.md): build and hosting notes.

Every PR must change `CHANGELOG.md`, `README.md` and `agent.md`, and must include a rollback plan. No merge, deploy, publish, email, payment or account change without owner approval.

— Freebuff-directory

Version 1.1.2: compact landing, listings pushed up, no stale-data banner or 307 count; discreet data date in footer only. Preview deployment `c83f22b2-6781-4bde-978a-1bfa66226e77` at https://c83f22b2.bucklerfamily-directory.pages.dev (non-production, project `bucklerfamily-directory`, branch `fix/version-cache-key-drift`). Rollback: delete that deployment; production is unchanged.
