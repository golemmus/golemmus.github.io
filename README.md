# Go Lemmus Web Interface

Static GitHub Pages host for the [Golemmus](https://golemmus.github.io/app/) Web UI.

- **Web UI**: served at `/app/` (root `/` redirects to `./app/`, preserving `#fragment` pairing parameters).
- **Automated release deploy**: pushing a `v*` tag to `yookoala/golemmus` runs `.github/workflows/deploy-web.yml`, which dispatches a `golemmus-release` event to this repository. `.github/workflows/pages.yml` then checks out that tag, runs `npm test && npm run build` in `web/`, generates `app/version.json`, and deploys directly to GitHub Pages (no compiled JS/CSS committed to git).
- **Manual deploy**: run **Actions → Build & Deploy Golemmus Web UI to GitHub Pages → Run workflow** (defaults to the latest `v*` tag, or pass any tag/branch/SHA).

## One-Time GitHub Setup
1. In `golemmus/golemmus.github.io` → **Settings → Pages → Build and deployment → Source**: select **GitHub Actions**.
2. Create a fine-grained Personal Access Token scoped **only** to `golemmus/golemmus.github.io` with **Contents: Read and write** permission, and save it as repository secret `PAGES_DISPATCH_TOKEN` in `yookoala/golemmus`.
