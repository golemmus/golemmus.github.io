# Go Lemmus Web Interface

Static distribution repository for the [Golemmus](https://golemmus.github.io/app/) Web UI.

- **Web UI**: served at `/app/` (root `/` currently redirects to `./app/`, preserving `#fragment` pairing parameters).
- **Provenance**: see `app/version.json` for the exact `golemmus` commit, tag, and wire `protocol_version` of the published build.
- **Source of truth**: built from `golemmus/web/` and synced via `make sync-web` in the parent workspace. Do not hand-edit files under `app/`.
