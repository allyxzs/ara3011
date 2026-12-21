# Contributing to ARA 3011 — Storyteller · Fairies

Thank you for helping the Storyteller grow. This is a local-first, trilingual (EN/PT/ES) dreams & fantasy agent: a single `index.html`, documentation in `docs/`, examples in `examples/`, and tests in `tests/run.mjs`. There is no build step and no backend.

## Before you start
- Open `index.html` in a browser (or serve the folder statically) and try the Storyteller in all three languages.
- Read `docs/guide.md` and `examples/scenarios.md` so new tale seeds, fairy rules and refrains match the role: character + desire + obstacle, a bargain or gift, three trials, a kind price.

## Tests
Run the test suite before and after every change:

```bash
node tests/run.mjs
```

CI runs the same command on every push and pull request (`.github/workflows/ci.yml`, Node 20). A change is ready only when tests pass locally and in CI.

## i18n parity (EN/PT/ES)
- Every user-visible string must exist in English, Portuguese and Spanish with the same keys and meaning; never add a string in one language only.
- Keep `README.md`, `README.pt-BR.md` and `README.es.md` in sync: same sections, same order, equivalent detail.
- Fairy names, tone labels and refrains need natural translations that still read aloud well; note adapted idioms in your pull request.

## Local-first principles
- No accounts, no analytics, no network calls for core features; saved stories stay in browser storage on the user's device.
- Do not add trackers, blocking remote fonts, or dependencies that require a build step.
- Copy/export must be an explicit user action; never send story text anywhere automatically.

## Pull requests
- Keep each pull request focused: one feature, fix or translation pass.
- Describe what changed, how you tested it (`node tests/run.mjs` output), and which languages you touched.
- Update `CHANGELOG.md` and, when behaviour changes, `docs/guide.md` plus `examples/scenarios.md`.
