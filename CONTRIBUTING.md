# Contributing to ARA 2605 — Mountaineer · Volcanoes

Thanks for helping improve this local-first, trilingual (EN/PT/ES) volcano mountaineering agent.

## Principles
- **Local-first:** `index.html` must work offline in the browser with no account, no server, and no tracking. Do not add network calls, analytics, or external assets.
- **i18n parity:** every user-visible string exists in English, Portuguese (pt-BR), and Spanish with the same keys. A change in one language is incomplete until the other two match.
- **Safety first:** content must point mountaineers to official volcano observatory alerts and exclusion zones, and must never encourage entering restricted areas.
- **Specific, real content:** route, ash, gas, lahar, and crater-rim guidance should stay concrete for the Mountaineer role and the Volcanoes theme — no placeholder text.

## Before you commit
1. Open `index.html` locally and switch through EN / PT / ES, checking layout and wording in each language.
2. Run the test suite:

   ```bash
   node tests/run.mjs
   ```

   It verifies the page title, volcano tool identity, trilingual README links, and the docs banner. CI runs the same command on every push and pull request.
3. If you touch `docs/guide.md` or `examples/scenarios.md`, keep the three languages in parity there too.

## Commits and pull requests
- Use short, imperative commit messages (for example, `Add crater-rim checklist`).
- Keep each commit focused on one change; update `CHANGELOG.md` for user-visible changes.
- Describe what you tested, including the `node tests/run.mjs` result, in the pull request.

## Reporting issues
Include the volcano/route context, language selected, browser, and the exact steps that reproduce the problem. For safety-critical content errors (alert levels, exclusion zones), say so in the issue title.
