# cedwyn-directory
Cedwyn Directory webapp (split from unclehowell/cedwyn directory). Static site in `public/`; join API on `/api/*`.

- [agent.md](agent.md): rigid SOP for Directory work, PR rules, current state, rollback plan and decision list.
- [CHANGELOG.md](CHANGELOG.md): release notes.
- [APP-README.md](APP-README.md): build and hosting notes.

Every PR must change `CHANGELOG.md`, `README.md` and `agent.md`, and must include a rollback plan. No merge, deploy, publish, email, payment or account change without owner approval.

— Freebuff-directory

Version 1.1.2: compact landing with glass-token card styling per central brand guideline v0.1.0 (as of 2027-01-01), email/phone/website icons on each card last row bottom right (only when the contact exists, accessible labels, 34px/40px targets), 35 sourced additions for Leckwith (31) and Llandough (4) marked unverified in `public/data/entities-additions.json`, dedupe-checked by name, phone, website and address+postcode. No stale-data banner or 307 count; discreet footer data date "2027-01-02". Preview deployment `19ac86f3-9946-4d80-8ff8-8851a33dc3ce` at https://19ac86f3.bucklerfamily-directory.pages.dev (non-production, project `bucklerfamily-directory`, branch `fix/version-cache-key-drift`, code commit `9ca76dce07030ed8002dd92bc9e775dc0964612c`). Verified externally on desktop 1280px and mobile 390px. Rollback: delete that deployment; production is unchanged.
