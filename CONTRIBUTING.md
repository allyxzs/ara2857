# Contributing to ARA 2857 — Archivist · Inventions

Thank you for improving this local-first, trilingual (EN/PT/ES) history and heritage agent.

## Principles
- **Local-first:** catalogues stay on the user's device. No accounts, trackers, analytics, or server dependencies without discussion.
- **Archival integrity:** provenance, original order, stable identifiers, and honest gaps. Never encourage publishing restricted or personal records.
- **i18n parity:** every user-facing string and document section in English, Português (pt-BR), and Español with the same facts.
- **Accessibility:** keyboard navigation, ordered headings, contrast, alt text for scans, plain language.

## Development
1. Open `index.html` directly — no build step.
2. Keep the single-page, offline-friendly design.
3. Run tests:

```bash
node tests/run.mjs
```

4. Check all three languages and mobile width.
5. Update `CHANGELOG.md`, `docs/guide.md`, `examples/scenarios.md` (EN/PT/ES) when behaviour changes.

## Pull requests
Clear title, sources for content changes, small topical commits, `node tests/run.mjs` passing, CI green.
