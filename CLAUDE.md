# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Static single-page portfolio website for a full-stack developer. No build tools, frameworks, or package managers — the entire site is a single `index.html` file.

## Running Locally

Open `index.html` directly in a browser, or serve it with any static file server:

```bash
python -m http.server 8000
```

## Architecture

**Single file:** `index.html` contains all HTML structure, inline `<style>` CSS, Tailwind CDN classes, and inline `<script>` JavaScript.

**Tailwind CSS** is loaded via CDN with a minimal config extending the font family (lines 16–24 of `index.html`).

**Page sections** (anchored):
- `#home` — Hero with staggered fade-in animations
- `#skills` — Skills grid
- `#projects` — Project cards with GitHub links
- `#contact` — Email and GitHub links

**JavaScript interactions** (all inline at the bottom of `index.html`):
- Mobile hamburger menu toggle
- Navbar shadow on scroll
- Active nav link highlighting via scroll position
- Intersection Observer for `.fade-in-up` scroll animations
