# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Home Inventory: a single-file app, `index.html` (inline CSS and vanilla JS), for cataloguing household items for insurance purposes. There is no framework, no build step, no package manager and no external dependency, and it must stay that way. `PLAN.md` holds the feature spec and test plan.

## Running and testing

- Run: open `index.html` directly (`file://`). No server is needed.
- Tests: open `index.html#test` and read the browser console. `runTests()` (section 10 of the script, also callable from the console) runs 15 pure-function checks and logs PASS/FAIL. There is no test runner or linter, and no way to run a single test. Add new cases to the `cases` array in `runTests()`.
- The Claude browser pane opens `file://` pages as static snapshots, but scripts still run, so `javascript_tool` can call `runTests()` there.

## Architecture

All code is in one `<script>`, split into numbered sections. Keep that order and the section banners.

- **State**: a single `state` object (`items`, `rooms`, `collapsed`, `images`, `query`, `openResult`). Every change follows the same path: mutate `state`, call `saveMeta()`, optionally `persistImage()`, then `render()`. `render()` redraws everything from `state` (alerts, summary, rooms, search results).
- **Split storage**: item metadata (no images) goes in `localStorage` under `homeInventory.v1`. Receipt photos go in IndexedDB (`homeInventory`/`images`, keyed by item id) and are loaded into `state.images` at startup. If IndexedDB is unavailable, images fall back to `localStorage` keys prefixed `homeInventory.img.`. Both write paths report failures through `reportStorageError()`, which shows the quota or backup alert.
- **Pure logic**: the date, warranty, total, breakdown, search and validation functions (`warrantyInfo`, `addMonths`, `daysBetween`, `totalValue`, `roomBreakdown`, `expiringItems`, `searchItems`, `validateItem`) take their inputs, including `today`, as parameters and touch no DOM or storage. Keep them pure so `runTests()` can cover them.
- **Dates**: always local time. Dates are stored as `YYYY-MM-DD` strings and parsed by `parseISO()` into local-midnight `Date`s. `addMonths()` clamps to month end. `daysBetween()` uses UTC math on the Y/M/D parts to avoid DST errors. Never use `new Date('YYYY-MM-DD')` or `toISOString()` for dates.
- **Warranty status** comes only from `warrantyInfo()`: days left below 0 is Expired, 0 to 60 is Expiring soon (ends today counts), above 60 is Active.
- **Rendering**: HTML strings built with template literals and assigned via `innerHTML`. **Every user-supplied value must go through `esc()`**, and image `src` values must pass `isImgData()` or come from `state.images`. Imported data is cleaned by `sanitizeItem()`.
- **Events**: one delegated `click` listener dispatches on `data-action` attributes through the `actions` map. To add a button, add `data-action="x"` and an `actions.x` handler. Form `submit`, `change` and `keydown` are also delegated on `document`.
- **Modals**: one modal at a time via `openModal()` and `closeModal()`. `#app` is made `inert` while a modal is open, and focus is trapped and restored. `confirmDialog()` returns a Promise.
- **Sample data**: `seedIfFirstRun()` seeds 8 items with dates computed relative to today, flagged `sample: true`. The `seeded` flag stops reseeding after "Clear sample data". Saving an edit sets `sample: false`.
- **Print**: `#printView` is hidden on screen. The `@media print` rules hide every other body child. It is rebuilt by `renderPrintView()` on the Print button and on `beforeprint`.
- **Backups**: the JSON backup embeds receipts as `receipt` data URLs. Import replaces all data after confirmation.
