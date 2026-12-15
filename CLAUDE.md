# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

OpenAds Ad Debugger: a Chrome extension (Manifest V3, TypeScript) whose side panel lists every GPT slot, explains the Prebid auction, checks TCF / GPP consent and measures page impact, with a copyable debug report. The same analysis also ships as a Node library and an offline CLI (`ad-debugger`) that reads a snapshot saved from the panel.

## Commands

```bash
npm ci
npm run typecheck
npm run lint                 # eslint + prettier --check (npm run format fixes formatting)
npm test                     # vitest + happy-dom, no browser
npx vitest run tests/analyze.test.ts -t "name"   # one test
npm run coverage             # what CI runs; thresholds in vitest.config.ts
npm run build                # esbuild → dist/extension (load unpacked in Chrome) and dist/cli.js
npm run demo                 # local demo page with a fake ad stack
node dist/cli.js demo broken # the CLI on synthetic data (exits 1 when it finds problems)
npm run e2e                  # opt-in: Playwright's Chromium drives the real panel (npx playwright install chromium once)
npm run e2e:toolbar          # Puppeteer clicks the real toolbar icon on the extension as shipped
npm run package              # zip for the Chrome Web Store
```

CI runs typecheck, lint, coverage, build and the CLI demo on Node 22 and 24, the `toolbar` e2e job, and a gitleaks scan over the full history.

## Architecture

Four layers, and only the outer two touch browser APIs:

- `src/core/` is pure: `types.ts` defines a `Snapshot` (what was read from a page) and a `Report`; `analyze.ts` turns one into the other (verdict, evidence tables, findings with codes such as `slot-div-missing`); `format.ts` renders Markdown; `demo.ts` holds the synthetic scenarios. `src/index.ts` exports this as the library and `src/cli.ts` wraps it.
- `src/collector/` is injected into the page's main world with `chrome.scripting`. It reads googletag, pbjs, the CMP and performance entries, and can record from page load. Page code is untrusted: every call into it is wrapped so a hostile page can never make the debugger throw, and the collector only reads and listens.
- `src/extension/` is the service worker and side panel. `background.ts` opens the panel for the clicked tab; `panel.ts` injects the collector, asks for snapshots and draws the report through `view.ts`. Page strings go in as text nodes only, never `innerHTML`.
- `demo/` is a fake ad stack (`fake-stack.ts`) that replays the scenarios from `src/core/demo.ts` for the demo page, unit tests and e2e runs. `scripts/serve-demo.mjs` serves it.

`static/` holds the manifest, panel HTML/CSS and icons, copied into `dist/extension` by `scripts/build.mjs`.

## Constraints

- Permissions stay at `activeTab`, `scripting` and `sidePanel`, with no host permissions. Access to a tab comes only from the toolbar click, which is why `background.ts` opens the panel inside the click handler without awaiting first (`sidePanel.open` needs the user gesture). `scripts/e2e.mjs` adds a `127.0.0.1` host permission to a throwaway copy in `dist/e2e-extension`; the shipped manifest never gets one.
- No remote code and no network calls from the extension: everything is bundled, the CSP is `script-src 'self'`, and nothing leaves the browser.
- Demo and test data are synthetic with fictional names. Never add real page snapshots, ad unit paths or partner names.
- Publishing to the Chrome Web Store needs the owner's approval.
