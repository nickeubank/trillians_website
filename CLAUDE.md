# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Site Overview

Hugo personal profile site for Nick Eubank. Theme: **LoveIt** (git submodule at `themes/LoveIt`). Hosted on GitHub Pages from the `docs/` folder.

- Live URL (once published): https://nickeubank.github.io/trillians_website/
- GitHub repo: https://github.com/nickeubank/trillians_website

## Hugo Environment

Use the `trillians` conda environment:

```bash
# Build site (outputs to docs/)
conda run -n trillians hugo

# Local dev server with live reload
conda run -n trillians hugo server --buildDrafts

# Build everything including drafts
conda run -n trillians hugo --buildDrafts
```

**Always ask before building and pushing** — never do it automatically.

## Content Structure

- `content/about.md` — About Me page (single page)
- `content/research/_index.md` + individual `.md` files — Research section
- `content/teaching/_index.md` + individual `.md` files — Teaching section
- `static/images/avatar.png` — profile photo on homepage (add this file)

## Deployment

Build is manual: run `hugo`, then commit and push. GitHub Pages serves from `docs/`.

## Theme Notes

LoveIt was last maintained ~2021. It works with Hugo 0.157.0+extended (currently installed). If you see deprecation warnings in the future, consider the **FixIt** fork as a drop-in replacement.
