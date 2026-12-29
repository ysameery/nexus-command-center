# Architecture

NEXUS is a static, browser-only application. It has no backend, credentials, network scanner, or external telemetry dependency.

## Runtime components

- `index.html` defines dashboard regions, navigation, metrics, SVG map, event list, and inspector.
- `styles.css` provides design tokens, layout, responsive breakpoints, severity states, and reduced-motion support.
- `app.js` owns in-memory simulation state and interaction handlers.
- `assets/` contains original SVG identity and preview artwork.

## Data flow

1. `seed()` creates the initial collection of synthetic events.
2. `addEvent()` appends generated events while the stream is active.
3. `renderFeed()` applies severity and text filters.
4. `renderMap()` builds an illustrative topology from fixed node positions.
5. `showDetails()` projects a selected event or node into the inspector.

All event objects remain in browser memory. Reloading resets the demo. No telemetry is transmitted.

## Extension points

A future adapter could accept an explicitly imported CSV or a trusted, authorized telemetry feed. Any integration should be opt-in and document what leaves the browser. Keep simulated data visibly distinct from verified data.
