# Skill Shelf

A course finder: search 250 short courses by words, category and level, sort them, and move through them a page at a time. The search box waits for a pause before it asks, and the address bar keeps the search.

**Live app:** Pending deployment — update with the assigned Render URL.

**Built for:** Workora Full Stack Development, Task 7 (Live Query Filter System)

![Screenshot of the app](screenshot.png)

## What it does

- Search by words in the title, summary, teacher and topics; every word must match
- Category checkboxes (several at once) with live counts, a level filter and four sort orders
- Pages of 12 with numbered page buttons, and a link to any page that works
- The search box waits for a pause in typing (debounce) and cancels answers it no longer needs
- Loading, empty and error states, and cards that fit any screen
- Unit tests for the page helpers (npm test) and API checks (npm run check)

## Start it on your computer

1. Install Node.js 22 or newer.
2. In this folder, run `npm install`.
3. Run `npm run dev` and open http://localhost:3000.
4. Run `npm test` for the unit tests, and `npm run check` (with the server running) for the API.
5. `npm run slow` starts the server with slow answers, to see the loading state.

## API

| Method | Address | What it does |
|---|---|---|
| GET | /api/courses | One page of matching courses: `{ items, page, limit, total, totalPages, counts }`. Query: search, category (names joined by commas), level, sort, page, limit. 200 or 400 |
| GET | /api/categories | Every category with its number of courses |

Every error comes back as JSON: `{ "error": "what went wrong" }`.

## How I checked it

- `npm run check` runs check-api.mjs against the running server (add a URL to test the live app).
- The 8 original helper tests passed. The 17 original API checks passed against the implemented routes using a temporary HTTP test adapter (Express installation was blocked by DNS in the build environment).
- Simulated browser checks using the same route responses covered search, highlighting, clearing, pagination and a 375px layout. Native browser networking, URL reload and slow-response cancellation still need a real browser check.
- After installing Express, run the original checker locally and against your deployed URL.

## What this project taught me

Implementation notes: the query parser validates input before filtering. A deterministic sort with an ID tie-break prevents overlapping pages. Debouncing and request cancellation keep obsolete requests from changing the results. The read-only JSON catalogue needs no persistent disk.

Add your own learning reflection after reviewing the code and testing the application.
