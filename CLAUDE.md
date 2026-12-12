# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Docusaurus documentation site for the `cordova-plugin-purchase` plugin (v13+) — a unified JavaScript In-App Purchase API for Cordova, Capacitor, and Ionic apps (Apple App Store, Google Play, Braintree, and a built-in Test platform). Self-hosted at `purchase.cordova.fovea.cc`.

## Build

```bash
npm install        # install dependencies (Node 22+ required)
npm start          # local dev server with hot reload at localhost:3000
npm run build      # production build (output in build/)
docker build .     # production Docker image (node:22 + nginx)
```

Note: Local Node v25 is incompatible with Docusaurus. Use Node 22 (see `.nvmrc`) or build via Docker.

## Content

All documentation lives in `docs/`. Edit `.md` files directly — no preprocessor, no source/generated split.

| Directory | Content |
|-----------|---------|
| `docs/discover/` | Conceptual guides (IAP technology, plugin overview, receipt validation) |
| `docs/setup/` | Platform and framework setup (AppStore, Google Play, Capacitor, Braintree, StoreKit 2) |
| `docs/use-cases/` | Implementation guides by product type + advanced features |
| `docs/doc/` | Migration guide, troubleshooting, quick reference |
| `docs/code/` | Shared JS code snippets (imported into pages) |
| `static/img/` | Images |

`static/llms.txt` (served at `/llms.txt`) is the hand-maintained index of this site for LLM
agents ([llmstxt.org](https://llmstxt.org) format). When you add, rename or move a page under
`docs/`, update its line there in the same commit: the page URL and a one-sentence description.
To list the pages it doesn't cover:

```bash
git ls-files 'docs/**.md' | sed 's#^docs##; s#\.md$##; s#/index$#/#' \
  | while read -r u; do grep -q "purchase.cordova.fovea.cc${u})" static/llms.txt || echo "not in llms.txt: $u"; done
```

A URL ending in a slash is an index page (`/setup/` → `docs/setup/index.md`).

## Configuration

| File | Purpose |
|------|---------|
| `docusaurus.config.js` | Site config (URL, navbar, footer, plugins, versioning) |
| `sidebars.js` | Navigation sidebar (replaces old SUMMARY.md) |
| `src/css/custom.css` | Theme color overrides |
| `Dockerfile` | Multi-stage build: node:22 → nginx |
| `nginx.conf` | SPA fallback, gzip, cache, legacy `.gitbook/assets/` redirect |

## Commit workflow

Edit content in `docs/`, verify the Docker build passes, commit.

## Deployment

`./deploy.sh` runs an Ansible playbook to deploy to the production server.
Both `deploy.sh` and `deploy/` are **gitignored** — `deploy/` is its own
separate private repo, so deploy changes commit there, not in this repo.
Infra notes (server, quirks) live in that repo's `DEPLOY-NOTES.md`.

`static/llms.txt` links a few iaptic.com pages **without** the `.md` (Markdown export) suffix, and has
no line for the Capacitor agent-snippet page, because those routes weren't live when it was deployed
(FOV-2762, decision d, 2026-12-12). Once the `j3k0/billing` release that ships them is live (FOV-2421
and `documentation/capacitor/agent-snippet`), check that `https://www.iaptic.com/documentation/capacitor/agent-snippet.md`
returns Markdown rather than the soft-404 page (HTTP 200, "Page Not Found"), then restore the `.md`
suffixes, re-add the agent-snippet line, and put the snippet link back in `docs/setup/setup-capacitor.md`
("Using an AI coding agent"). Redeploy.

## Versioning

Configured for v13. When v14 ships: `npx docusaurus docs:version 13` to snapshot, then edit `docs/` for v14 content.

## Roadmap

`ROADMAP.md` tracks the documentation review initiative. Epic details live in `docs/epics/`. Both are gitignored.

## Lessons

Project-specific lessons learned are stored as short notes in `./lessons/` (create on first use).
