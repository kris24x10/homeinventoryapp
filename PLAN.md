# Home Inventory: Plan

A single-file app (`index.html`, inline CSS and vanilla JS, no build step, no dependencies) that catalogues household items for insurance purposes.

## 1. Data model

| Field | Rules |
|---|---|
| id | Generated; only `A-Za-z0-9_-` characters |
| name | Required |
| room | Required; chosen from an editable list (defaults: Kitchen, Living Room, Bedroom, Bathroom, Garage, Office) |
| purchaseDate | Required; `YYYY-MM-DD`, parsed as local time |
| price | Required; a number, 0 or more; shown as currency (USD) |
| serial | Optional |
| warrantyMonths | Optional; 0 or blank means no warranty |
| receipt | Optional; JPEG data URL, stored separately from the item |
| notes | Optional |

**Derived values**
- Warranty end = purchase date + months, clamped to month end (Jan 31 + 1 month = Feb 28 or 29).
- Status from days left (`daysLeft`):
  - below 0: Expired
  - 0 to 60: Expiring soon
  - above 60: Active
  - no warranty: No warranty

## 2. Architecture (sections in the script)

1. Constants and state
2. Utilities (`esc`, money, ids)
3. Date and warranty helpers (pure functions)
4. Storage
5. Sample data
6. Rendering
7. Modals
8. Export, print and backup
9. Event handlers
10. Self-tests
11. Startup

**Key decisions**
- Item metadata goes in `localStorage` (about 5 MB limit).
- Receipt photos go in IndexedDB, falling back to `localStorage` if IndexedDB is blocked.
- Storage failures show a visible alert that points to the JSON backup.
- Calendar-day arithmetic uses UTC math on the Y/M/D parts, so DST can't cause off-by-one errors.
- All user text goes through `esc()` before it reaches the DOM. Only `data:image/*` URLs are allowed as image sources.
- Event handling is delegated through `data-action` attributes.

## 3. Features

1. Add, edit and delete items in a modal with inline validation, a confirm dialog before delete, and a focus trap with Esc to close.
2. Receipt photo: downscale to max 1200px at JPEG 0.8; show a thumbnail on the card; click for the lightbox.
3. Items grouped by room: collapsible headings with item count and room total; add and rename rooms in a room manager.
4. Warranty banner: aria-live; items expiring within 60 days, soonest first, with days left; click to jump to the item. Badges carry text labels: amber for expiring, grey for expired, green for active.
5. Totals: total value and item count, plus a per-room breakdown with CSS bars and percentages.
6. Search: debounced about 100 ms, across name, serial, room and notes. The results panel is beneath the box with a live result count and a "no matches" state. Selecting a result expands the detail view with the full-size receipt. `/` focuses the box and Esc clears it.
7. Export: CSV without images (guards against spreadsheet formula injection) and a print stylesheet report grouped by room with receipt images and totals.
8. Backup: JSON export and import, including images. Import validates each item and asks for confirmation before replacing data.
9. First run seeds 8 sample items, relative to today:
   - 2 expiring soon
   - 1 expired
   - 1 with no warranty
   - 3 with generated receipts

   "Clear sample data" removes them.

## 4. Design and accessibility

- CSS variables with light and dark themes via `prefers-color-scheme`.
- Grid and flexbox layout, responsive down to phone width.
- Semantic HTML and labelled inputs, with visible focus rings.
- aria-live on the banner and the search count.
- Status is never conveyed by colour alone.

## 5. Test plan

The built-in checks run at `index.html#test`, with 15 cases. Status below is as of the last run.

| Case | Expected | Status |
|---|---|---|
| No warranty (0 and blank) | none | Pass |
| Ends today | soon, 0 days | Pass |
| Ended yesterday | expired, -1 | Pass |
| Exactly 60 days | soon | Pass |
| 61 days | active | Pass |
| Jan 31 + 1 month (leap and non-leap) | Feb 28 / Feb 29 | Pass |
| Dec 31 + 2 months, Mar 31 − 1 month | month-end clamp | Pass |
| Impossible date (Feb 30) | rejected | Pass |
| Totals (0.1 + 0.2), percentages, empty inventory | correct | Pass |
| Search by serial | match | Pass |

**UI checks done:** search, no-matches state, expanding a result, Esc to clear, form validation, modal focus and inert background, escaping.

**Still to verify manually in a real browser**
- Photo upload and downscaling
- CSV download
- Print preview
- JSON round-trip
- Persistence across reloads
- Phone layout
- Quota-error message

## 6. Known limits

- Currency is fixed to USD (change `moneyFmt`).
- Rooms can be added and renamed but not deleted.
- Data is per browser profile and per `file://` location; use the JSON backup to move it.
