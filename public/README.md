
# JoyScores — Charcoal · 5 Courts (Controller + Live)

This package is built from your approved Court 1 templates and scaled to Courts 1–5.

## What’s inside
- `index.html` — lightweight launcher with Controller + Live buttons per court
- `CourtN_Charcoal_Controller.html` — scoreboard controller (N = 1..5)
- `CourtN_Charcoal_Live.html` — broadcast-style live display that mirrors controller in one line (labels + sets + points)
- `common.css`, `charcoal.css` — external styles, unchanged from your base

## How the live sync works
- Each controller writes state to `localStorage` under a court-specific key:
  - Court 1 → `joyscores_live_court1`
  - Court 2 → `joyscores_live_court2`
  - …
- Each live page reads the matching key and updates every 500ms and on `storage` events.

## Deploy to GitHub Pages
1. Create a GitHub repo and add all files in this folder to the root.
2. Commit and push.
3. In **Settings → Pages**, set:
   - **Source:** Deploy from a branch
   - **Branch:** `main` (root)
4. Your site will be at `https://<user>.github.io/<repo>/`

