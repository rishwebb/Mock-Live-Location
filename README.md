# Mock Live Location Simulator

<div align="center">

Production-quality frontend simulation app for map-based location playback, UI demos, and educational experiments.

<p>
  <img src="https://img.shields.io/badge/Vanilla-JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=111111" alt="Vanilla JavaScript" />
  <img src="https://img.shields.io/badge/Map-Leaflet-199900?style=for-the-badge&logo=leaflet&logoColor=white" alt="Leaflet" />
  <img src="https://img.shields.io/badge/Tiles-OpenStreetMap-4C7A2D?style=for-the-badge&logo=openstreetmap&logoColor=white" alt="OpenStreetMap" />
  <img src="https://img.shields.io/badge/Frontend-HTML%20%2B%20CSS%20%2B%20JS-0A0A0A?style=for-the-badge" alt="Frontend stack" />
  <img src="https://img.shields.io/badge/License-MIT-0366D6?style=for-the-badge" alt="MIT License" />
</p>

</div>

---

> [!IMPORTANT]
> This project is a simulation-only system for education and UI demonstration.
> It is **not** a surveillance tool, **not** a real people-tracking platform, and **must not** be presented as one.

## Why This Project Exists

Mock Live Location Simulator demonstrates how to build a realistic, animated, map-based location experience entirely in the browser.

It is designed for:

- frontend portfolio demonstrations
- UI/UX prototyping for map interactions
- animation and state-management practice
- educational geolocation experiments

## Highlights

- Three operating modes:
  - Real Location Mode (browser geolocation)
  - Manual Mock Mode (click/drag to place location)
  - Route Simulation Mode (time-based movement from start to end)
- Smooth animation engine using frame-based interpolation
- Speed profiles: Walking, Cycling, Driving
- Pause, Resume, Reset controls
- Live telemetry panel:
  - current mode
  - effective duration
  - elapsed and remaining time
  - coordinates
  - last updated timer
- Route visualization with editable start/end markers
- Shareable URL state encoding
- Responsive UI for mobile and desktop
- Permanent safety UI:
  - top warning banner
  - watermark overlay
  - educational footer note

## Mode System

### 1) Real Location Mode

- Uses `navigator.geolocation.watchPosition`
- Displays live marker and accuracy circle
- Handles permission denial and geolocation failures gracefully

### 2) Manual Mock Location Mode

- Click on the map to set simulated coordinates
- Drag marker for quick repositioning
- Saves mock coordinates into shareable state

### 3) Route Simulation Mode

- Pick start and end points from map clicks
- Configure duration (minutes/seconds)
- Select speed profile (Walking/Cycling/Driving)
- Route points are interpolated and smoothed
- Marker moves naturally along the generated path

## Experience Design

- dark atmospheric visual theme
- glassmorphism control surfaces
- pulsing markers and live indicator
- lightweight, dependency-minimal architecture
- optimized for instant local run and static hosting

## Quick Start

### Option A: Open Directly

1. Clone this repository
2. Open `index.html` in a browser

### Option B: Local Static Server (recommended)

```bash
python3 -m http.server 8080
```

Then open:

```text
http://localhost:8080
```

## Deploy To Cloudflare Pages

1. Push this repository to GitHub
2. In Cloudflare Pages, create a new project from this repo
3. Build settings:
   - Framework preset: `None`
   - Build command: *(leave empty)*
   - Build output directory: `/`
4. Deploy

Because this is a static app, deployment is straightforward and extremely fast.

## Share Links: How They Work

The app stores simulation state in the URL hash (for example mode, duration, speed, route points).

- Use the `Copy Share URL` button in the UI
- Share the generated link
- Opening the link restores the encoded simulation configuration

Note:

- Real browser geolocation permission is still per-device and per-user
- Shared links primarily restore mock and route simulation state

## Tech Stack

- HTML5
- CSS3
- Vanilla JavaScript (no framework)
- Leaflet.js
- OpenStreetMap tile layer

## Project Structure

```text
.
├── index.html
├── README.md
└── LICENSE
```

## Customization Ideas

- integrate route engines (OpenRouteService / Directions API)
- add dark/light theme switcher
- save named presets in local storage
- export simulation snapshots
- add multi-stop route simulation

## License

This project is licensed under the MIT License.
See the [LICENSE](LICENSE) file for full details.
