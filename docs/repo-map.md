# Repo map

The index: find your row, open only the files it names. Written 2026-12-29.

| Area | Owner module | Entry point | Tests | Look next |
|---|---|---|---|---|
| Retention math (active, inactive, churn, conversion, momentum) | `src/calc.ts` | `src/main.ts` | `src/calc.test.ts` | `e2e/fixtures/current.csv`, `e2e/fixtures/prior.csv` |
| App state | `src/state.ts` | `src/main.ts` | `src/state.test.ts` | `src/dom.ts` |
| Page wiring | `src/main.ts` | `index.html` | `e2e/happy-path.spec.ts` | `src/styles/global.css`, `src/styles/tokens.css` |
| CSV upload screen | `src/components/upload.ts` | `src/main.ts` | `e2e/happy-path.spec.ts` | `src/components/upload.css` |
| Results and CSV downloads | `src/components/results.ts` | `src/main.ts` | `e2e/happy-path.spec.ts` | `src/components/results.css` |
| Header, hero, footer | `src/components/header.ts`, `hero.ts`, `footer.ts` | `src/main.ts` | `e2e/happy-path.spec.ts` | `src/marketing.ts` |
| Marketing copy and outbound links | `src/marketing.ts` | imported by components | none | `DESIGN.md` |
| Look and feel | `DESIGN.md` | read before any UI change | none | `src/styles/tokens.css` |
| Build and hosting | `vite.config.ts`, `public/_headers` | `npm run build` | `vitest.config.ts`, `playwright.config.ts` | `DEPLOY.md` |

## Open these files for a typical edit

- A stat or its formula: `src/calc.ts`, `src/calc.test.ts`.
- What the results screen shows or downloads: `src/components/results.ts`, `src/calc.ts`, `e2e/happy-path.spec.ts`.
- A colour, font or spacing: `DESIGN.md` first, then `src/styles/tokens.css`.
- A link or marketing line: `src/marketing.ts`.

Tests: `npm test` (Vitest unit tests); `npm run e2e` (Playwright, needs `npm run e2e:install` once). No CI in this repo.

## Scheduled jobs and outside services

No scheduled jobs, no backend; all CSV processing runs in the browser. Cloudflare Pages builds churn.thecranialdoc.com from master.
