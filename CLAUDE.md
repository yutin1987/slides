# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository purpose

A collection of independent Reveal.js presentations. **One folder = one presentation.** Each presentation is self-contained and deployed to GitHub Pages under its own path.

## Layout convention

```
/<slide-name>/
  index.html        # Reveal.js entry point
  slides.md         # (optional) Markdown source if using external markdown
  assets/           # images, videos, custom CSS specific to this deck
/.github/workflows/ # GitHub Actions deploy pipeline
```

- Each top-level folder (except `.github`, `node_modules`, and dotfiles) is treated as a presentation.
- After deploy, a presentation at `/talk-2026/` is served at `https://<user>.github.io/<repo>/talk-2026/`.
- There is **no root index page** — presentations are accessed directly by their folder path. Do not add a generated landing page unless explicitly asked.

## Reveal.js conventions

- Pull Reveal.js from CDN inside each `index.html` (no shared `node_modules` build step needed). This keeps each deck independently viewable by opening `index.html` directly in a browser.
- Pin the Reveal.js version in the CDN URL so old decks don't break when newer versions ship breaking changes.
- Per-deck theming goes in `<slide-name>/assets/`. Do not introduce a shared theme/CSS at the repo root unless asked — independence is the point.

## Adding a new presentation

1. Create `/<slide-name>/` at the repo root (kebab-case folder name — it becomes the URL path).
2. Add `index.html` with the Reveal.js boilerplate.
3. The GitHub Actions workflow will pick it up automatically on next push to `main` — no workflow edits needed.

## Deployment

- **Trigger**: push to `main`.
- **Mechanism**: GitHub Actions copies the repo (excluding `.git`, `.github`, `node_modules`, `README.md`, `CLAUDE.md`) to GitHub Pages.
- **No build step** is required by default since Reveal.js is loaded from CDN. If a deck later needs bundling, add a per-deck build that outputs into its own folder; do not introduce a monorepo build at the root.

## What NOT to do

- Don't create a root `index.html` or auto-generated index of decks — decision was made to keep decks independent.
- Don't add a top-level `package.json` or shared build tooling unless a presentation actually needs it. CDN-loaded Reveal.js is the default.
- Don't move per-deck assets to a shared `/assets/` directory. Each deck owns its assets.
