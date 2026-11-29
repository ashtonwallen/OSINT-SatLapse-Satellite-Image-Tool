# SatLapse

Draw an area on the map and replay the satellite images available for it. SatLapse checks clouds inside your outline and compares the same season across years so you can see where land cover changed.

[Open SatLapse](https://satlapse.ashtonwilliamallen.com) · [Methodology](https://satlapse.ashtonwilliamallen.com/methodology/) · [Security](https://satlapse.ashtonwilliamallen.com/security/)

![Lake Oroville, California, shown in a ten-year satellite replay](docs/replay.gif)

## Imagery and projects

- Draw an area up to 100 km². Browse Sentinel-2 imagery from 2015 onward, Landsat from 1984 onward, and NAIP aerial photos for US locations.
- Play a timelapse, swipe between two dates, or switch to vegetation, water, and built-up views. Flagged changes include a confidence level.
- Add notes and pins to a saved project. Export it as a GIF, MP4, HTML, or PDF.
- For optional AI analysis, copy the project into a chat, use a local Ollama model, or bring your own provider key.

The web app runs in your browser without a server account or imagery API key. It stores project data in the browser, uses a strict content security policy, and collects no analytics.

## Run locally

Use Node.js 20.19 or later in the 20.x series, or Node.js 22.12 or later.

```sh
npm install
npm run dev
```

Open <http://localhost:5173>.

```sh
npm test
npm run build
```

The build writes a static site to `dist/`. The repository includes `vercel.json` for Vercel. Other static hosts can serve the same output. App settings are in `src/config/`.

## MCP server

The optional MCP server uses the same imagery and change analysis as the browser app. An MCP client can look up a place, download imagery for a project, read flagged changes, and save findings.

To add it to Claude Code, run this from the repository root.

```sh
claude mcp add --scope user satlapse -- npm run --silent --prefix "$(pwd)" mcp
```

In other clients, configure a stdio server with `npm run --silent --prefix <repo> mcp`. It saves projects to `~/.satlapse/mcp`. The browser app can open the resulting `.satlapse` files. The MCP server needs no API key.

## Data credits

Contains modified Copernicus Sentinel data. Landsat imagery is courtesy of USGS. NAIP imagery is from USDA. Map data is © OpenFreeMap, OpenMapTiles, and OpenStreetMap contributors. Place search uses Photon. Exports include the required credits.

[AGPL-3.0](LICENSE).
