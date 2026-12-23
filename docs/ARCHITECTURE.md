# Architecture

NOVA is a static, browser-first defensive log analysis lab.

- `index.html`: direct browser entry point; no bundler required.
- `src/engine.js`: record normalization and explainable heuristic scoring.
- `src/analysis-worker.js`: Web Worker message boundary for background analysis.
- `src/storage.js`: IndexedDB persistence.
- `src/app.js`: UI state, import/export, filters, and visualizations.

The current dashboard runs its small initial dataset synchronously. The worker is an integration boundary for larger imports and is not yet wired into the UI. No server-side processing or telemetry exists.