# Daily

One lesson, every day. A single-page reading companion that draws a short, actionable lesson from a different self-improvement book each day, powered by the Anthropic API.

**Live site:** https://hrishikeshpujari.github.io/daily/

## What it does

- Picks one book from a curated shelf and generates a fresh lesson for the day
- Caches the day's lesson locally so refreshing won't burn API calls
- Renders typographically as a quiet, paper-textured reading page (Fraunces / Newsreader)
- Light/dark mode follows your OS preference

## Using it

1. Open the live site.
2. Click **settings** in the top-right and paste an Anthropic API key (`sk-ant-...`). You can grab one from <https://console.anthropic.com/>.
3. Pick a model. Sonnet 4.6 is the default; Opus 4.7 for highest quality, Haiku 4.5 for fastest/cheapest.
4. Save. The lesson generates and stays cached for the rest of the day.

Your key is stored in `localStorage` in your own browser. It never leaves your machine except in direct requests to `api.anthropic.com`. Clear it anytime from the settings panel.

## Running locally

It's a single static HTML file — no build step. Either open `index.html` directly in a browser, or serve the folder:

```bash
python -m http.server 8000
# then visit http://localhost:8000
```

## Tech

- Vanilla HTML / CSS / JS, no framework
- Anthropic Messages API called directly from the browser
- `localStorage` for the API key, model choice, and the daily lesson cache

## Deploy

This repo is published via GitHub Pages from the `main` branch root. Pushing to `main` republishes the site.
