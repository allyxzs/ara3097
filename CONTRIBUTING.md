# Contributing to ARA 3097 — Imaginary Cartographer

Help the Cartographer keep every parallel atlas legible.

## Ground rules
- **Local-first, always.** No accounts, trackers, analytics, or network calls. Atlases stay in `localStorage` under `ara3097:` keys; never send user maps anywhere.
- **Trilingual parity (EN/PT/ES).** Place names, legends, READMEs, guides, and scenario summaries must exist in English, Portuguese, and Spanish, updated together.
- **Single page, no build.** Keep `index.html` self-contained; no bundlers or dependencies.
- **Anchors and legends.** New map features should support anchor landmarks, parallel overlays, divergence symbols, echo places, and honest blank spaces.

## Before you commit
1. Run `node tests/run.mjs` — all checks must pass.
2. Open `index.html` and switch through EN, PT, and ES, checking legends and labels.
3. Confirm saved atlases survive reload and export cleanly.

## Welcome changes
Territory seeds, legend symbol sets, route-note templates, accessibility fixes, and translation improvements in all three languages.

## Português
Mantenha local-first, paridade trilíngue EN/PT/ES e página única sem build. Rode `node tests/run.mjs` antes de enviar.

## Español
Mantén local-first, paridad trilingüe EN/PT/ES y página única sin compilación. Ejecuta `node tests/run.mjs` antes de enviar.
