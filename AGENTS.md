# AGENTS.md

## Cursor Cloud specific instructions

This repo is a static, dependency-free single-page web app (the DerbySoft AI Voice Agent ROI Simulator). There is no package manager, build step, tests, or lint config — all logic is inline HTML/CSS/JS.

### Layout / which file to edit
- `optimized-repo/index.html` — the actively developed, optimized standalone app (~22KB). Edit this for feature/UI work on the current branch. See `optimized-repo/README.md`.
- `docs/index.html` — GitHub Pages source variant.
- `index.html` (root) — large ChatGPT saved-page dump (~370KB); not the primary edit target.

### Run in development
Serve the folder over HTTP and open in a browser (per `optimized-repo/README.md`):

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080/optimized-repo/index.html` (or `/docs/index.html`, `/index.html`). Python 3 is preinstalled. There is nothing to install and nothing to build.

### Testing / lint / build
- No test suite, no linter, no build. "Verifying" a change means opening the served page and interacting with it (adjust the sliders/number inputs and confirm the stat cards, value summary, and bars recalculate live; `Reset inputs` restores defaults).
- All computation is in the inline `<script>` `calculate()` function in `optimized-repo/index.html`.
