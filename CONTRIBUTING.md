# Contributing to ARA 2781 — Field Biologist · Cats

Thanks for helping improve this local-first, trilingual (EN/PT/ES) wildlife agent.

## Before you start
- Open `index.html` locally; no build step, account or network access is needed.
- Keep the local-first promise: no trackers, remote fonts, analytics or uploads of survey data. Camera and den locations are sensitive.
- Preserve i18n parity: user-visible strings and docs must change in English, Portuguese and Spanish with identical fields.

## Tests
Run before every pull request:

```bash
node tests/run.mjs
```

All checks must pass. New survey fields (trap effort, flank ID, scat samples) need test coverage in all three languages.

## Pull requests
1. One topic per pull request, described in field terms a biologist can verify.
2. Update `CHANGELOG.md`, and `docs/guide.md` / `examples/scenarios.md` (EN/PT/ES) when behaviour changes.
3. Use fictional coordinates only; never commit real camera, den or colony locations.

## Scientific standards
- Record effort with every absence; state units, sample sizes and uncertainty.
- Prefer non-invasive methods and cite permits where a protocol requires them.
