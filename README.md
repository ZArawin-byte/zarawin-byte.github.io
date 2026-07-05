# zarawin-byte.github.io

My personal website and project portfolio. Live at **https://zarawin-byte.github.io**.

Built with plain HTML, CSS, and JavaScript — no frameworks, no build step, no dependencies. Hosted free on GitHub Pages.

## Contents

- **`index.html`** — home page: short intro and links.
- **`resume.html`** — résumé (print to PDF from the browser).
- **`projects/`** — portfolio projects.

## Projects

### Air Quality Explorer
[`projects/air-quality-explorer/`](projects/air-quality-explorer/index.html) · [live demo](https://zarawin-byte.github.io/projects/air-quality-explorer/)

Search any city and see its current air quality plus a two-day forecast, visualized with an interactive chart.

- Fetches live data from the [Open-Meteo](https://open-meteo.com/) geocoding and air-quality APIs (free, no key).
- Color-coded US AQI scale, current pollutant readings (PM2.5, PM10, ozone, NO₂), and a hand-built SVG forecast chart with hover tooltips.
- Async/`fetch`, event-driven UI, and data visualization in vanilla JavaScript — no libraries.

## Running locally

Everything is static, so just open the file:

```bash
open index.html
```

Or serve the folder if you want clean paths:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```
