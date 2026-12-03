# Project guidance

This clone is the GeoLibre GIS platform (npm workspaces plus Python sidecars). Upstream command and architecture detail lives in `CLAUDE.md`; do not duplicate or override that file here.

These instructions apply to Cursor (Grok), Codex, Claude Code, Cline, and Gemini.

## Cursor and Grok

- Cursor with Grok is the working agent in Cursor. The thread name is `GeoLibre`. Role details: `../../AGENT_ROLES.md`.
- Cursor loads this file and `.cursor/rules/`. Grok CLI also loads `~/.grok/AGENTS.md`.
- Shared rules belong here. Do not overwrite upstream `CLAUDE.md`.

## Purpose

Lightweight, cloud-native GIS for visualizing and analyzing geospatial data in the browser, desktop (Tauri v2), mobile, and Jupyter. Stack: React, TypeScript, MapLibre GL JS, DuckDB-WASM Spatial, deck.gl.

## Commands

Prefer the repo-root npm scripts documented in `CLAUDE.md`. Typical checks:

- `npm run ci` — full local gate
- `npm run test:frontend` / `npm run test:backend` — targeted tests
- `npm run dev` — web dev server at http://localhost:5173

Use **npm** (lockfile is `package-lock.json`) and Node **22+**. One `npm install` at the repo root wires JS workspaces.

## Safety

- Public open-source project. Do not commit credentials, Mapbox/ArcGIS keys, or local data files.
- Do not expand filesystem trust or index private datasets into this tree.
- Keep changes small; this is a large monorepo. Touch only the workspace needed for the request.
- Binary spatial files, large GeoJSON, and generated `dist/` / `target/` artifacts stay out of Git and out of agent context.
