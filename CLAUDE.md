# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

taskly-sample is a tiny task tracker (Express API, SQLite via Node's built-in `node:sqlite`, plain JavaScript page). It is the sample app that Foundry (the Foundry Portfolio project) changes: pull requests here are opened by Foundry's agents for visitors of that site and are closed automatically after a day unless labeled `keep-open`.

## Commands

```bash
npm install
npm start                          # http://localhost:3000
npm test                           # API tests (node:test)
node --test tests/<file>.js        # one test file
npm run e2e                        # Playwright smoke test (first: npx playwright install chromium)
```

Needs Node 22.13 or newer. The database is in memory unless `DB_PATH` is set.

## Architecture

- `src/db.js`: schema and the four task queries.
- `src/app.js`: Express routes under `/api/tasks` (app factory, imported by tests).
- `src/server.js`: starts the server.
- `public/`: the page (`index.html`, `app.js`, `style.css`), no build step. The project is ESM (`"type": "module"`).
- `tests/` (API) and `e2e/` (Playwright, config in `playwright.config.js`).
