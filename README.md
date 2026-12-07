# Dramazz prototype

Open `index.html` in a modern browser. No build step or dependencies are required.

The site is a responsive, dark themed drama discovery prototype for Korean, Japanese, Chinese and Thai series, focused on India availability. Listings are explicitly sample/mock data; dates, episode schedules, ratings, platforms, subtitle languages and titles are illustrative and must not be treated as current release facts.

## Working interactions

- Search across titles, languages, genres and OTT platform names.
- Save a drama and its detail information to **My collection** for later. The collection persists in this browser.
- Filter by language and sort by featured, upcoming, airing or title.
- Open a drama detail view with episode schedule, India OTT examples, subtitle examples and similar titles.
- Use **Data desk** to edit sample OTT and subtitle details. Corrections persist in this browser's local storage.

## Extension point for live updates

`app.js` defines a source-data/override split. A future provider sync can replace source fields (including `provider`, `sourceId`, `fetchedAt` and schedule fields) while preserving the `corrections` override map. For production, store overrides and sync history on a server, validate platform availability by India region, and expose the correction UI behind authenticated admin access. No live data provider is connected in this prototype.
