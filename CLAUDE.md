# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Personal portfolio site for Danish Behnal, served by GitHub Pages from the `main` branch at `https://danish-behnal.github.io/`. Pushing to `main` deploys. There is no build step, package manager, linter, or test suite.

Preview locally with any static server, e.g. `python3 -m http.server 8000`, then open `http://localhost:8000`.

## Architecture

The whole site is a single self-contained `index.html`:

- **Styles** live in one inline `<style>` block in `<head>`, driven by CSS custom properties on `:root` (`--bg`, `--text`, `--accent` orange `#ff5e1f`, `--cyan`, `--display` = Bricolage Grotesque, `--mono` = JetBrains Mono, `--maxw`). It's a dark-only theme; reuse these tokens rather than hard-coding colors. Fonts load from Google Fonts.
- **Content sections** are anchored by id and linked from the nav: hero `<header>`, `#now`, `#work`, `#research`, `#projects`, `#stack`, `#contact`. Elements with class `reveal` fade in through an `IntersectionObserver` that adds `.in`.
- **Script** is one inline `<script>` at the end of `<body>` that runs:
  - a live Europe/Berlin clock in `#clock` (nav),
  - an ambient "object-tracking HUD" animation on the fixed `<canvas id="trk">`. Boxes cycle idle → acquiring → locked. It honors `prefers-reduced-motion` and pauses when the tab is hidden,
  - the scroll-reveal observer.

### Legacy / unused files

- `css/style.css` is **not linked** from `index.html`. It's left over from an older light-theme design. Edit the inline `<style>` instead.
- `js/` is empty.
- Only `images/DP_2.jpg` (the portrait) is referenced. The other logos and images in `images/` are currently unused.

### Assets

- CV PDFs are in `Docs/` (`Danish_Behnal_English.pdf`, `Danish_Behnal_German.pdf`). The hero links to them by absolute GitHub Pages URL, so they only resolve once pushed. Keep these filenames stable or update the links.
- `<!-- PLACEHOLDER: ... -->` comments in `index.html` are the owner's notes about content still to replace or improve.
