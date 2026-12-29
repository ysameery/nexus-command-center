# NEXUS — Cyber Intelligence Command Center

<p align="center"><img src="assets/nexus-mark.svg" alt="NEXUS emblem" width="112"></p>
<h1 align="center">NEXUS</h1>
<p align="center"><strong>See the signal. Trace the anomaly. Understand the network.</strong></p>
<p align="center">A cinematic, interactive cyber-intelligence dashboard built for learning, visualization, and portfolio demonstration.</p>

<p align="center">
  <img alt="Status" src="https://img.shields.io/badge/status-active%20prototype-67e8f9?style=for-the-badge&labelColor=101827">
  <img alt="License" src="https://img.shields.io/badge/license-MIT-a78bfa?style=for-the-badge&labelColor=101827">
  <img alt="No backend" src="https://img.shields.io/badge/backend-none%20required-34d399?style=for-the-badge&labelColor=101827">
</p>

> **Important:** NEXUS is a fictional, client-side simulation. Its events, risk scores, nodes, and traffic are generated demo data—not live threat intelligence, a real security scanner, or evidence of attacks.

## Preview

<p align="center"><img src="assets/nexus-preview.svg" alt="NEXUS dashboard preview" width="100%"></p>

## What it does

NEXUS turns a network-monitoring concept into an explorable command-center interface. Inspect a synthetic network map, filter simulated security events, review incident details, pause or resume the event stream, and switch between operational views.

### Highlights

- **Live simulation:** a controllable event stream with generated timestamps and severity levels.
- **Network constellation:** an SVG node map with selectable hosts and animated connections.
- **Incident explorer:** inspect event type, source, destination, severity, and recommended triage notes.
- **Signal filters:** narrow the feed by severity and search by host or event text.
- **Operational metrics:** simulated event volume, monitored nodes, and risk indicators.
- **Responsive interface:** designed for desktop first and usable on smaller screens.
- **Zero setup backend:** runs locally in a browser; no API keys or accounts required.

## Run locally

No build step is needed.

```bash
git clone https://github.com/ysameery/nexus-command-center.git
cd nexus-command-center
python3 -m http.server 8000
```

Open http://localhost:8000. You can also open index.html directly, but a local server is recommended.

## Project structure

```text
nexus-command-center/
├── index.html
├── styles.css
├── app.js
├── assets/
│   ├── nexus-mark.svg
│   └── nexus-preview.svg
├── docs/
│   ├── ARCHITECTURE.md
│   └── DESIGN.md
├── LICENSE
└── README.md
```

## Controls

- Use severity chips to filter the event feed.
- Select a map node or feed row to open its inspector.
- Use **Pause stream** to freeze the simulation.
- Switch between **Overview**, **Network**, and **Incidents** to focus the workspace.
- Search for a node, demo address, or event keyword.

## Technology

Vanilla HTML, CSS, and JavaScript; SVG for network visualization; CSS variables for theming. The app intentionally avoids a framework so the interaction model is easy to read and modify.

## Safety and data handling

NEXUS generates all data in the browser. It does not scan networks, send traffic, query external intelligence feeds, collect credentials, or transmit user input. Sample IP-like values and hostnames are illustrative placeholders. Do not use the interface as a real security product or incident-response tool.

## Roadmap

- [ ] Import a user-provided CSV event dataset
- [ ] Add an event timeline scrubber
- [ ] Add keyboard shortcuts and richer accessibility announcements
- [ ] Add an optional adapter for trusted, authorized telemetry
- [ ] Add automated UI tests

## Contributing

Issues and pull requests are welcome. For substantial changes, open an issue first. Keep demo data clearly labeled and preserve the simulation-only safety boundary.

## License

MIT — see LICENSE.

<p align="center">Built as an interactive learning and visualization project by <a href="https://github.com/ysameery">@ysameery</a>.</p>
