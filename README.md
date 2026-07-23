# DerbySoft AI Voice Agent ROI Simulator (Optimized)

Standalone, dependency-free HTML simulator for estimating labor savings, incremental revenue, ROI, and payback of an AI voice agent in travel commerce operations.

## What’s included

- Single-page app: [`index.html`](./index.html)
- No build step, no ChatGPT canvas shell, no external CDN requirement for core UI
- Inputs update metrics without rebuilding form controls on every keystroke

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8080
```

Then visit `http://localhost:8080`.

## GitHub Pages

Enable Pages on this repository (branch `main`, root `/`). The site will be available at:

`https://<owner>.github.io/<repo>/`

## Optimization notes vs original Pages dump

- Removed ChatGPT saved-page wrapper (~368KB → ~20KB)
- Removed non-functional Export / Compare CTAs
- Removed unused `csatLift` display field
- Mount form controls once; refresh only calculated outputs
- Theme: teal → cyan → ocean blue tech gradient
