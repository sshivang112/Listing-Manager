# Products Manager — Vite + React + TypeScript (Tailwind)

This is a small Listings Manager project scaffold (Option A + 2: Tailwind + slightly polished UI) built for the exercise.

## Features
- Product listing with pagination
- Search (client-side debounce)
- Category filter
- Sorting (client-side via MSW)
- Product details page (separate route)
- Mocked API using MSW (so app runs offline and deterministic)
- Tailwind CSS for quick styling
- Vitest + React Testing Library for tests

## Quick start
1. Install dependencies:
   ```bash
   npm install
   ```
2. Run dev server:
   ```bash
   npm run dev
   ```
3. Run tests:
   ```bash
   npm run test
   ```

## Design notes & trade-offs
- MSW handles sorting/pagination on the mock server so the UI can be simple.
- Search is debounced (250ms) on the client to reduce requests.
- Accessibility: form controls have labels and aria attributes.
- With more time: add better keyboard focus states, improved responsive layout, server-side sorting and filtering, more tests, and E2E tests.

## Project structure
See `src/` for components, pages, hooks, api and mocks.

